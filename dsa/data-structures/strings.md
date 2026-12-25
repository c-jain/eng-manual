---
Status: 🌳 Evergreen
Created: 2026-12-25
Last Updated: 2026-12-25
---

# Strings

## Table of Contents

1. [What A String Is](#what-a-string-is)
2. [Why "String"](#why-string)
3. [Immutability](#immutability)
4. [Bytes vs Runes And UTF-8](#bytes-vs-runes-and-utf-8)
5. [Substring Aliasing](#substring-aliasing)
6. [The Concatenation Tax And strings.Builder](#the-concatenation-tax-and-stringsbuilder)
7. [The strings Package: Essentials](#the-strings-package-essentials)
8. [Complexity Reference](#complexity-reference)
9. [Go Template Code](#go-template-code)
10. [LeetCode Problems](#leetcode-problems)
11. [References](#references)

## What A String Is

A Go `string` is a **two-word header**: a pointer to some read-only bytes, and a length. That is the entire runtime representation.

```go
// Conceptual layout (see reflect.StringHeader, deprecated in favor of
// unsafe.String / unsafe.StringData in Go 1.20+, but the shape is unchanged).
type stringHeader struct {
    data *byte  // 8 bytes on a 64-bit system
    len  int    // 8 bytes
}
```

`unsafe.Sizeof(s)` returns 16 on a 64-bit machine regardless of how long `s` is. The 16 bytes describe the header; the actual characters live wherever the compiler put them.

The header pattern is what lets Go pass strings around cheaply. A function receiving a `string` copies the 16-byte header, not the bytes. The backing array is shared. This is why passing a 10 MB `string` to a function costs the same as passing a 3-character one.

### Two Consequences Of This Layout

Two properties follow from this layout, and they shape most decisions you make about strings in Go:

1. **The bytes are read-only from the language's point of view.** `s[i]` returns a `byte` copy; `s[i] = 'x'` is a compile error. Enforcing immutability at the type level is the simplest rule that keeps this safe regardless of whether the backing bytes sit in read-only memory or on the heap.
2. **Substrings share the backing array.** `s[2:5]` builds a new header pointing into the same bytes. No copy, O(1). Beautiful for performance, dangerous for garbage collection - see [Substring Aliasing](#substring-aliasing).

## Why "String"

The word comes from the pre-computing sense of "a string of beads" or "a string of pearls" - beads threaded on a line, in order, one after the next. Early programming (FORTRAN, COBOL era) borrowed the metaphor for "a linear sequence of characters." The name is descriptive, not technical: it tells you the shape (linear, ordered) but says nothing about how it is stored.

Different languages picked different implementations under the same name:

- **C**: a pointer to a null-terminated byte sequence. Length is implicit (walk until `\0`).
- **C++**: `std::string` is a mutable, length-prefixed byte container that owns its bytes.
- **Java**: an immutable object wrapping a `char[]` of UTF-16 code units.
- **JavaScript**: an immutable primitive of UTF-16 code units, engine-dependent internally.
- **Go**: an immutable two-word header (pointer + length) over UTF-8 bytes.
- **Rust**: `String` is a heap-owned mutable UTF-8 buffer; `&str` is an immutable borrowed slice into UTF-8 bytes.

The common thread across all of them is "linear sequence of characters." What differs is mutability, encoding, and ownership - which is exactly where interview bugs come from when you switch languages.

## Immutability

Immutability is not a philosophical choice; it exists because the backing bytes of a string literal land in the read-only data section of the binary (`.rodata` on Linux ELF), where a write would trigger a page fault. The same `string` type is also used for runtime-built strings on the heap, and the language enforces the strictest rule uniformly: no mutation, regardless of where the bytes actually live.

### What Immutability Buys You

- **Safe aliasing**: two `string` variables can share the same backing array without any coordination. This is what makes substring O(1) safe.
- **Hashability**: a `string` is a valid map key. If strings were mutable, changing a key after insertion would corrupt the map's invariants (its bucket would no longer match its hash). Same reason `[]byte` cannot be a map key.
- **Concurrent reads without locking**: any number of goroutines can read the same `string` simultaneously. There is nothing to race on.
- **Constant-time length**: the length is stored in the header, not computed. `len(s)` is O(1) always.

### What Immutability Costs You

Every "modification" is a fresh allocation and copy. Toggle one character in a 1 MB string, you allocate 1 MB and copy it. This is the whole reason `strings.Builder` and `[]byte` round-trips exist as escape hatches.

## Bytes vs Runes And UTF-8

A computer stores only bytes, so text needs a rule for turning characters into bytes. **UTF-8** is that rule: `A` becomes one byte (`0x41`), and `é` becomes two (`0xC3 0xA9`).

A Go string stores the resulting bytes, not the characters. When you write `s := "é"`, your editor saves `é` in the `.go` file as those two bytes, and the compiler copies them into the string. So `len(s)` is 2. This works because Go requires every source file to be UTF-8; a file that is not fails to compile. The rule covers the file only: an escape such as `"\xff"` is plain text in the file but puts an invalid byte in the string.

Go does not check that a string's bytes are valid UTF-8. Literals normally are, but bytes from a file, a network call, or a `[]byte` conversion can be anything:

```go
good := "é"                  // bytes C3 A9: valid UTF-8
bad := string([]byte{0xff})  // byte FF: never appears in valid UTF-8

fmt.Println(utf8.ValidString(good)) // true
fmt.Println(utf8.ValidString(bad))  // false, yet bad compiled and ran fine
```

In short, a string is a read-only sequence of bytes, and UTF-8 is the usual way to interpret them. If the bytes come from outside your program, check them with `utf8.ValidString`.

Two Go types come into play, and confusing them is the single most common string bug in Go interview code:

- **`byte`**: an alias for `uint8`. One octet. `s[i]` returns a `byte`.
- **`rune`**: an alias for `int32`. One Unicode code point. Produced by decoding UTF-8, e.g. via `for i, r := range s`.

### Why Two Types Exist

UTF-8 encodes each Unicode code point in 1 to 4 bytes. ASCII code points (0-127) use one byte; Latin-1 accented characters, Greek, Cyrillic use two; most CJK characters use three; emoji and rare scripts use four. So:

- A **byte** is a storage unit. `len(s)` is the byte count. `s[i]` is a byte.
- A **rune** is a semantic unit. Iterating with `range` decodes bytes into runes, advancing the byte offset by 1 to 4 each step.

For pure ASCII input the two views coincide, which is why `s[i]-'a'` works in a huge number of DSA problems. The moment non-ASCII appears, `s[i]` gives you a fragment of a multi-byte sequence, which is a nonsense value on its own.

### The Two Iteration Forms

```go
// Byte iteration: O(1) per step, i is a byte index.
for i := 0; i < len(s); i++ {
    b := s[i]
    _ = b
}

// Rune iteration: decodes 1-4 bytes per step, i is a byte offset
// (NOT a rune index), r is the decoded rune.
for i, r := range s {
    _ = i
    _ = r
}
```

A common trap: in `for i, r := range s`, `i` is **not** the rune number. It is the byte offset where the rune starts. If `s = "café"`, the loop yields `(0,'c'), (1,'a'), (2,'f'), (3,'é')` - and `é` occupies bytes 3 and 4, so the loop ends after `i=3`, with `len(s) == 5`.

### How `range` Finds Rune Boundaries

The first byte of a rune says how long the rune is. To remember it: for multi-byte runes, count the leading 1s.

| First Byte | Bytes In The Rune |
|------------|-------------------|
| `0xxxxxxx` | 1 (ASCII) |
| `110xxxxx` | 2 |
| `1110xxxx` | 3 |
| `11110xxx` | 4 |

Every later byte looks like `10xxxxxx`, so it cannot be mistaken for the start of a rune. For `é`, stored as `C3 A9`:

```
C3 = 11000011   starts with 110: a 2-byte rune
A9 = 10101001   starts with 10: a continuation byte
```

Joining the `x` bits (`00011` and `101001`) gives `0xE9`, the code point of `é`.

Invalid input does not cause a panic. For a byte such as a lone `0xFF`, `range` yields `U+FFFD` (the replacement character), advances 1 byte and carries on.

`utf8.DecodeRuneInString` does the same decoding by hand and returns the width:

```go
s := "aé"
for i := 0; i < len(s); {
    r, size := utf8.DecodeRuneInString(s[i:])
    fmt.Println(i, string(r), size) // 0 a 1, then 1 é 2
    i += size
}
```

### Rune Count Is O(n)

`utf8.RuneCountInString(s)` walks the whole string decoding as it goes. There is no cached rune count in the header. If you find yourself calling it in a loop, you are almost certainly writing an O(n²) algorithm by accident.

### Interview Implication

If the problem constrains input to lowercase English letters (a common LeetCode constraint), use byte indexing and a `[26]int` frequency array. If the problem says "Unicode" or "any string," switch to `for i, r := range s` and a `map[rune]int`. Read the constraints before you write the loop.

## Substring Aliasing

`s[a:b]` creates a new string header pointing into `s`'s backing bytes, with length `b-a`. No copy. O(1).

```
One backing array, stored once:

index     0   1   2   3   4   5   6   7   8   9  10
        +---+---+---+---+---+---+---+---+---+---+---+
        | h | e | l | l | o |   | w | o | r | l | d |
        +---+---+---+---+---+---+---+---+---+---+---+
          ^                       ^
          |                       |
          s                       t

s := "hello world"   ptr -> index 0, len = 11
t := s[6:11]         ptr -> index 6, len = 5   ("world")
```

### The Garbage Collection Trap

Because `t` holds a live pointer into the same backing array, the entire 11-byte array stays alive as long as `t` is reachable - even though `t` only uses 5 of those bytes. Substitute realistic sizes: keep a 10-byte substring of a 100 MB log line, and the whole 100 MB stays alive.

This bites in three situations:

1. Reading a large file into a string, then extracting a small identifier and returning it - the whole file lingers.
2. Parsing a big JSON blob and holding onto string fields.
3. Splitting a large log line and keeping one field.

The fix in Go 1.18+ is `strings.Clone(t)`, which allocates a fresh backing array and copies. Cheap when `t` is small, and it releases the reference to the large parent.

```go
huge := readGiantFile()          // 100 MB backing array
short := huge[42:47]              // 5-byte view, still holds 100 MB alive
short = strings.Clone(short)      // fresh 5-byte allocation, huge is now GC-eligible
```

## The Concatenation Tax And strings.Builder

`s = s + t` is not an in-place edit. It cannot be, because strings are immutable. Every `+` allocates a fresh backing array of size `len(s) + len(t)`, copies both operands in, and returns a new header. The old backing array of `s`, if nothing else references it, becomes garbage.

### The Loop Trap

```go
// O(n^2) total. Each += allocates and copies the cumulative buffer.
var s string
for i := 0; i < n; i++ {
    s += "x"
}
```

Iteration 1 copies 1 byte. Iteration 2 copies 2. Iteration k copies k. Sum from 1 to n is n(n+1)/2 = O(n²) copy work, plus n allocations. On n = 10^5 this is roughly 5 × 10^9 byte copies - seconds of wall-clock time for what should be milliseconds.

### The Fix: strings.Builder

`strings.Builder` wraps a growable `[]byte` internally. `WriteByte`, `WriteString`, `WriteRune` append into it in amortized O(1). Call `String()` once at the end.

```go
var b strings.Builder
b.Grow(n)                          // optional but recommended: pre-allocate
for i := 0; i < n; i++ {
    b.WriteByte('x')
}
out := b.String()                  // total: O(n) time, O(n) space, one allocation if Grow is right-sized
```

### The Zero-Copy Trick

A Builder collects bytes in a `[]byte` buffer. Turning a `[]byte` into a string normally copies it, because the slice can still be changed and a string must not change. `String()` skips that copy: the returned string points at the Builder's own buffer.

This is safe because a Builder can only add bytes at the end. It has no method that overwrites bytes already written.

```go
var b strings.Builder
b.Grow(8)            // buffer with room for 8 bytes
b.WriteString("abc") // buffer: a b c
s := b.String()      // s points at the same buffer, len 3
b.WriteString("de")  // buffer: a b c d e
fmt.Println(s)           // abc (s only sees the first 3 bytes)
fmt.Println(b.String())  // abcde
```

If the buffer runs out of room, the Builder copies into a bigger one. `s` still points at the old buffer, which stays unchanged.

`s + t` has nothing to skip: the two strings sit in separate places, so joining them always means copying both into new memory.

### When To Not Reach For Builder

For a fixed small number of concatenations (2 to 4), `+` is fine and often clearer. The cost matters only in loops, or when the number of pieces to combine is known only at runtime. Idiomatic Go uses `+` for two-string joins, `strings.Join` when you already have a slice, and `Builder` when you create the pieces one at a time in a loop.

## The strings Package: Essentials

The `strings` package holds the search, split, join, and case-fold primitives you reach for constantly. The costs are worth memorizing because they show up in complexity analysis:

| Function | What It Does | Cost |
|----------|--------------|------|
| `strings.Contains(s, sub)` | true if `sub` occurs in `s` | O(n + m) using an internal Rabin-Karp variant; not naive O(nm) |
| `strings.Index(s, sub)` | first byte index of `sub`, or -1 | O(n + m) |
| `strings.HasPrefix(s, p)` | true if `s` starts with `p` | O(len(p)) |
| `strings.HasSuffix(s, suf)` | true if `s` ends with `suf` | O(len(suf)) |
| `strings.Split(s, sep)` | slice of substrings between separators | O(n), but returns aliased substrings (GC trap applies) |
| `strings.SplitN(s, sep, n)` | like `Split` but caps the result at `n` pieces; the last piece holds the unsplit remainder | O(n) in input length; `n < 0` behaves like `Split`, `n == 0` returns nil, `n == 1` returns `[s]` |
| `strings.Join(parts, sep)` | concatenate with separator between | O(total-output-length), uses Builder internally |
| `strings.Replace(s, old, new, k)` | replace first k occurrences | O(n * k) in the worst case |
| `strings.ReplaceAll(s, old, new)` | `Replace` with k = -1 | O(n) |
| `strings.ToLower(s) / ToUpper(s)` | case fold, Unicode-aware | O(n) for ASCII; may allocate if case mapping changes byte length |
| `strings.TrimSpace(s)` | drop leading and trailing whitespace | O(n), returns aliased substring |
| `strings.Fields(s)` | split on runs of whitespace | O(n), returns aliased substrings |

Two things worth internalizing:

- **`Contains` and `Index` are not naive.** The stdlib uses a tuned algorithm (Rabin-Karp with a rolling hash for the search step). You do not need to hand-roll KMP for interview problems that only need "is this substring present."
- **Most functions that return substrings share the backing array.** `strings.Split` on a 100 MB string returns substrings that all keep the 100 MB alive. If you plan to hold those pieces long-term, `strings.Clone` each one.

## Complexity Reference

| Operation | Time | Space | Notes |
|-----------|------|-------|-------|
| `len(s)` | O(1) | O(1) | Stored in header |
| `s[i]` (byte access) | O(1) | O(1) | Read-only |
| `s[a:b]` (substring) | O(1) | O(1) | Shares backing array |
| `for i := 0; i < len(s); i++ { _ = s[i] }` | O(n) | O(1) | Byte iteration |
| `for i, r := range s` | O(n) | O(1) | Rune iteration; decodes 1-4 bytes per step |
| `utf8.RuneCountInString(s)` | O(n) | O(1) | Walks and decodes |
| `s + t` | O(n + m) | O(n + m) | Allocates and copies both |
| `s += "x"` in a loop of n iterations | O(n²) | O(n²) allocation churn | The classic trap |
| `strings.Builder` appends of total length n | O(n) amortized | O(n) | Doubles internally |
| `strings.Contains(s, sub)` | O(n + m) | O(1) | Rabin-Karp variant |
| `strings.Index(s, sub)` | O(n + m) | O(1) | Same as Contains |
| `strings.Split(s, sep)` | O(n) | O(k) for k pieces | Substrings share backing array |
| `strings.Join(parts, sep)` | O(total output) | O(total output) | Uses Builder |
| `strings.ToLower(s) / ToUpper(s)` | O(n) | O(n) if a fold changes byte length; else O(1) if pure-ASCII fast path | Unicode-aware |
| `string(b)` where b is `[]byte` | O(n) | O(n) | Fresh allocation |
| `[]byte(s)` | O(n) | O(n) | Fresh allocation |
| `[]rune(s)` | O(n) | O(n) | Decodes all runes |
| `strings.Clone(s)` | O(n) | O(n) | Purpose: break aliasing to a larger parent |

## Go Template Code

The four operations that cover roughly 95% of string interview problems.

### 1. Build With strings.Builder

```go
// Accumulate into a Builder, convert once at the end.
func joinDigits(ds []int) string {
    var b strings.Builder
    b.Grow(len(ds))                 // pre-allocate when you know the size
    for _, d := range ds {
        b.WriteByte(byte('0' + d))
    }
    return b.String()
}
```

### 2. Mutate Via Byte-Slice Round Trip

```go
// The idiom for "modify a string in place": convert to []byte, mutate,
// convert back. Costs O(n) space; there is no cheaper way in Go.
func toUpperASCII(s string) string {
    b := []byte(s)
    for i := 0; i < len(b); i++ {
        if b[i] >= 'a' && b[i] <= 'z' {
            b[i] -= 32              // 'a' - 'A' == 32
        }
    }
    return string(b)
}
```

### 3. Rune Iteration For Unicode-Safe Scans

```go
// Find the byte offset of the first non-ASCII rune, or -1 if all ASCII.
// utf8.RuneSelf == 0x80 is the boundary: any rune below is single-byte ASCII.
func firstNonASCIIOffset(s string) int {
    for i, r := range s {
        if r >= utf8.RuneSelf {
            return i
        }
    }
    return -1
}
```

### 4. Frequency Array For Fixed Alphabets

```go
// When the input is constrained to lowercase English, a 26-slot array is
// faster than a map: no hashing, no allocation, comparable directly.
func lowercaseFreq(s string) [26]int {
    var f [26]int
    for i := 0; i < len(s); i++ {
        f[s[i]-'a']++
    }
    return f
}
```

## LeetCode Problems

Six problems chosen to exercise the Go-specific mechanics above, not string patterns (those live in `patterns/two-pointers.md`, `patterns/sliding-window.md`, and `algorithms/string-algorithms.md`).

### 1. Reverse String - [#344 (Easy)](https://leetcode.com/problems/reverse-string/)

Reverse a string in place. The signature is `func reverseString(s []byte)` - note the `[]byte`, not `string`.

<details>
<summary>Brute Force</summary>

Allocate a fresh slice of the same length, copy in reverse, and either return it or copy back. O(n) time, O(n) space.

The in-place two-pointer swap improves this to O(1) extra space, which is the whole point of the problem's `[]byte` signature.
</details>

<details>
<summary>Hint 1</summary>

The signature is `[]byte`, not `string`. Ask yourself why. Strings are immutable in Go; `[]byte` is not. The problem is written this way so an in-place solution is legal at all.
</details>

<details>
<summary>Hint 2</summary>

Swap the ends and walk inward. Two indices, one from each end, meeting in the middle. Nothing more to it once the input is mutable.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(n) | Space: O(1)
func reverseString(s []byte) {
    l, r := 0, len(s)-1
    for l < r {
        s[l], s[r] = s[r], s[l]
        l++
        r--
    }
}
```

The reason this problem exists is to force the reader to confront Go's immutability rule. If the signature were `string`, the O(1)-space solution would be impossible in Go - you would have to allocate a fresh `[]byte`, reverse into it, and return `string(b)`, which is O(n) space. The `[]byte` signature is the escape hatch, and it maps to how you would handle the operation in real code: convert to `[]byte`, mutate, convert back at the boundary.
</details>

### 2. Length of Last Word - [#58 (Easy)](https://leetcode.com/problems/length-of-last-word/)

Given a string of words separated by spaces, return the length of the last word. Trailing spaces are possible.

<details>
<summary>Brute Force</summary>

`strings.TrimRight(s, " ")` then `strings.Split` on spaces and take the last element's length. O(n) time and O(n) space for the split slice.

The optimized version walks the string once from the right, skipping trailing spaces then counting until the next space or the start of the string. Same time, O(1) space.
</details>

<details>
<summary>Hint 1</summary>

You do not need to touch the earlier words. The answer only depends on the tail of the string. What is the shortest walk that finds it?
</details>

<details>
<summary>Hint 2</summary>

Two phases from the right: first skip any trailing spaces, then count non-space bytes until you hit a space or the start of the string.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(n) worst case, but often much less. Space: O(1).
func lengthOfLastWord(s string) int {
    i := len(s) - 1
    for i >= 0 && s[i] == ' ' {
        i--                         // skip trailing spaces
    }
    end := i
    for i >= 0 && s[i] != ' ' {
        i--                         // walk to the space before the last word
    }
    return end - i
}
```

The trick is that `i` ends up pointing at the space **before** the last word (or -1 if the last word starts at index 0). So `end - i` gives the correct length without an off-by-one.

This problem showcases why byte iteration is fine for ASCII-only inputs (which LeetCode guarantees here in the constraints). If the input could contain Unicode with non-ASCII whitespace, you would need `unicode.IsSpace` and rune iteration instead.
</details>

### 3. Longest Common Prefix - [#14 (Easy)](https://leetcode.com/problems/longest-common-prefix/)

Given a slice of strings, return their longest common prefix. Return `""` if there is no common prefix.

<details>
<summary>Brute Force</summary>

Sort the slice lexicographically, then compare only the first and last elements - because if any two strings disagree at index i, the disagreement will show up between the smallest and largest under lex order. O(n log n · k) time where n is the count and k is average length.

The vertical-scan version drops sorting entirely and just walks all strings in parallel, byte by byte. O(total-bytes-scanned) which is bounded by O(n · k) but exits early on any mismatch.
</details>

<details>
<summary>Hint 1</summary>

Think column by column, not string by string. At column i, every string must have the same byte, or the prefix ends at column i.
</details>

<details>
<summary>Hint 2</summary>

Use the first string as the reference. For each of its bytes, check the same position in every other string. First mismatch (or hitting the end of a shorter string) ends the prefix.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(min-length * n) in the best case (early mismatch),
//       O(prefix-length * n) in typical cases.
// Space: O(1) extra; the returned string aliases strs[0].
func longestCommonPrefix(strs []string) string {
    if len(strs) == 0 {
        return ""
    }
    for i := 0; i < len(strs[0]); i++ {
        c := strs[0][i]
        for j := 1; j < len(strs); j++ {
            if i >= len(strs[j]) || strs[j][i] != c {
                return strs[0][:i]      // O(1) substring - aliases strs[0]
            }
        }
    }
    return strs[0]
}
```

Two Go-specific points worth naming:

- `strs[0][:i]` is O(1) and shares `strs[0]`'s backing array. Fine here since the caller already holds `strs[0]` alive.
- The `i >= len(strs[j])` check comes **before** the byte comparison. Reverse them and you index out of bounds on any string shorter than the current prefix.
</details>

### 4. String to Integer (atoi) - [#8 (Medium)](https://leetcode.com/problems/string-to-integer-atoi/)

Convert a leading integer in a string to `int32`. Skip leading spaces, handle an optional sign, read digits, clamp to `[math.MinInt32, math.MaxInt32]` on overflow.

<details>
<summary>Brute Force</summary>

Build the digit substring, call `strconv.ParseInt`, catch the overflow error, clamp. Works, but it dodges the point of the problem, which is manual boundary handling. And it costs an extra allocation for the substring.

The manual state-machine version does one pass with O(1) extra space and demonstrates the overflow check that actually gets asked about in interviews.
</details>

<details>
<summary>Hint 1</summary>

Four phases: skip spaces, read optional sign, read digits, stop at the first non-digit. Each phase advances an index; no backtracking.
</details>

<details>
<summary>Hint 2</summary>

For overflow, do not multiply first and check after - the multiplication itself may overflow. Check whether the next digit **would** cause overflow, using the identity `result > (MaxInt32 - digit) / 10` before doing `result = result*10 + digit`. That rearranges the overflow check into a comparison that cannot itself overflow.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(n) | Space: O(1)
func myAtoi(s string) int {
    i, n := 0, len(s)

    // Phase 1: skip leading spaces.
    for i < n && s[i] == ' ' {
        i++
    }

    // Phase 2: optional sign.
    sign := 1
    if i < n && (s[i] == '+' || s[i] == '-') {
        if s[i] == '-' {
            sign = -1
        }
        i++
    }

    // Phase 3: read digits, checking overflow before each accumulation.
    result := 0
    for i < n && s[i] >= '0' && s[i] <= '9' {
        digit := int(s[i] - '0')
        if result > (math.MaxInt32-digit)/10 {
            if sign == 1 {
                return math.MaxInt32
            }
            return math.MinInt32
        }
        result = result*10 + digit
        i++
    }
    return sign * result
}
```

The overflow check is the whole reason this is a medium and not an easy. The identity is: `result * 10 + digit > MaxInt32` iff `result > (MaxInt32 - digit) / 10`. Both sides fit in an `int` on any 64-bit system, so the check itself is safe.

On Go, `int` is 64-bit on all mainstream platforms, so `result * 10 + digit` would not actually overflow the arithmetic - but the problem defines the output as `int32`, so we must clamp semantically even though the machine could hold more. Doing the check with the identity above generalizes to languages where `int` is 32 bits (Java, C).
</details>

### 5. Add Binary - [#67 (Easy)](https://leetcode.com/problems/add-binary/)

Given two binary strings, return their sum as a binary string. Numbers can be arbitrarily long, so integer conversion is off-limits.

<details>
<summary>Brute Force</summary>

Add digit by digit from the right with a carry, building the result by prepending: `res = digit + res`. Each prepend copies the whole string, so this is O(L²) time for a result of length L.

Allocating the output once and filling it from the right removes the repeated copying.
</details>

<details>
<summary>Hint 1</summary>

School addition, right to left, with a carry. The digits are ASCII bytes `'0'` and `'1'`; subtract `'0'` to get 0 or 1. The bit sum is 0, 1, 2, or 3, so carry is `sum / 2` and the digit written is `sum % 2`.
</details>

<details>
<summary>Hint 2</summary>

The result can be at most one digit longer than the longer input. If you allocate that size up front, you can write each digit straight into its final position.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(max(n, m)) | Space: O(max(n, m))
func addBinary(a string, b string) string {
    n := len(a)
    m := len(b)
    out := make([]byte, max(n, m)+1) // +1 for a final carry
    carry := 0
    for i := 0; i < len(out); i++ {
        sum := carry
        if n-1-i >= 0 && a[n-1-i] == '1' {
            sum++
        }
        if m-1-i >= 0 && b[m-1-i] == '1' {
            sum++
        }
        out[len(out)-1-i] = byte('0' + sum%2)
        carry = sum / 2
    }
    if len(out) > 1 && out[0] == '0' {
        return string(out[1:])
    }
    return string(out)
}
```

The output has one extra slot for a final carry, as in `"1" + "111"`. If no carry reaches it, it stays `'0'` and the last `if` drops it. The `len(out) > 1` check keeps `"0" + "0"` returning `"0"`.

Filling from the right means no reverse step is needed.
</details>

### 6. Zigzag Conversion - [#6 (Medium)](https://leetcode.com/problems/zigzag-conversion/)

Write the input string in a zigzag pattern across `numRows` rows, then read it off row by row. For example, `"PAYPALISHIRING"` with `numRows = 3` becomes:

```
P   A   H   N
A P L S I I G
Y   I   R
```

Read row by row: `"PAHNAPLSIIGYIR"`.

<details>
<summary>Brute Force</summary>

Allocate a 2D grid of size `numRows × len(s)`, walk the input placing characters at the right (row, col) coordinates, then scan the grid row by row skipping empty cells. O(numRows × len(s)) time and space, most of which is wasted on empty cells.

The optimized version keeps one `strings.Builder` per row and only appends characters that actually land there. Same time (you must touch each character once), but O(len(s)) space instead of O(numRows × len(s)).
</details>

<details>
<summary>Hint 1</summary>

You do not need the 2D grid. All you need is one buffer per row. As you walk the input, decide which row each character belongs to and append it there.
</details>

<details>
<summary>Hint 2</summary>

The row index moves in a triangle wave: down from 0 to `numRows-1`, then up from `numRows-1` to 0, then down again. Track a `step` that is `+1` at row 0 and `-1` at row `numRows-1`. Everywhere else, keep the current step.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(n) | Space: O(n) for the row buffers plus the output.
func convert(s string, numRows int) string {
    if numRows == 1 || numRows > len(s) {
        return s
    }
    rows := make([]strings.Builder, numRows)
    step, row := 1, 0
    for i := 0; i < len(s); i++ {
        rows[row].WriteByte(s[i])
        row += step
        if row == 0 || row == numRows-1 {
            step = -step
        }
    }
    var out strings.Builder
    out.Grow(len(s))
    for i := 0; i < numRows; i++ {
        out.WriteString(rows[i].String())
    }
    return out.String()
}
```

Two things to notice:

- Each row gets its own `strings.Builder`, and the rows are joined at the end. Use this when the output splits the input into a fixed number of streams.
- `step` flips right after moving onto the first or last row, so the next move turns back. `numRows == 1` must return early: that single row is both ends, and the next move would go out of range.

When `numRows >= len(s)` the pattern never turns upward, so reading row by row gives back `s`.
</details>

## References

- [Go Blog: Strings, bytes, runes and characters in Go](https://go.dev/blog/strings) - Rob Pike's canonical article on how these fit together
- [Go spec: String types](https://go.dev/ref/spec#String_types) - the language definition of what a string is
- [Go source: strings.Builder](https://pkg.go.dev/strings#Builder) - read the docs; the unsafe.String trick in `String()` is worth understanding
- [unsafe.String and unsafe.StringData](https://pkg.go.dev/unsafe#String) - the modern replacement for `reflect.StringHeader`, and how zero-copy conversions actually work
- [Go 1.18 release notes: strings.Clone](https://pkg.go.dev/strings#Clone) - why this function exists and when to reach for it
- [UTF-8 spec (RFC 3629)](https://datatracker.ietf.org/doc/html/rfc3629) - the encoding Go strings assume
- [Go spec: range over strings](https://go.dev/ref/spec#For_range) - how invalid UTF-8 is handled during iteration
- `dsa/data-structures/arrays.md` - the storage model comparison; slices are the mutable cousin of strings
- `dsa/data-structures/hash-maps.md` - why strings are valid map keys and `[]byte` is not
- `dsa/patterns/two-pointers.md` - the swap-and-walk primitive used in `reverseString`
- `dsa/patterns/sliding-window.md` - the pattern for substring problems that this DS file deliberately does not cover
- `dsa/algorithms/string-algorithms.md` - KMP, Z, Rabin-Karp, Manacher: the algorithmic layer above these mechanics