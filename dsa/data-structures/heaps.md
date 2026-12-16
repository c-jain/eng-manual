---
Status: 🌳 Evergreen
Created: 2026-12-16
Last Updated: 2026-12-16
---

# Heaps

## Table of Contents

1. [What It Is and Why It Exists](#what-it-is-and-why-it-exists)
2. [Why "Heap"](#why-heap)
3. [Structural Property: Complete Binary Tree](#structural-property-complete-binary-tree)
4. [Ordering Property: Min-Heap vs Max-Heap](#ordering-property-min-heap-vs-max-heap)
5. [Array Representation](#array-representation)
6. [Sift-Up and Sift-Down](#sift-up-and-sift-down)
7. [Building a Heap](#building-a-heap)
8. [Heap Sort](#heap-sort)
9. [Heaps in Go: container/heap](#heaps-in-go-containerheap)
10. [Custom Heap Implementation](#custom-heap-implementation)
11. [When to Reach for a Heap](#when-to-reach-for-a-heap)
12. [Where JavaScript Differs](#where-javascript-differs)
13. [LeetCode Problems](#leetcode-problems)
14. [References](#references)

## What It Is and Why It Exists

A heap is a tree-based data structure that gives you **O(1) access to the smallest (or largest) element** of a dynamic set, with **O(log n) insertion and extraction**. That is the entire contract. Nothing else about the internal order is guaranteed.

The reason it exists is a specific gap between two extremes:

- A **sorted array** answers "what is the minimum?" in O(1), but every insert costs O(n) shifting.
- An **unsorted array** inserts in O(1), but finding the minimum costs O(n).
- A **balanced BST** does both in O(log n), but every operation touches log n cache lines, involves pointer chasing, and carries the cost of maintaining full ordering you do not need.

A heap fills the gap by maintaining just enough ordering to answer one question fast: **who is on top?** It gives up the ability to search for arbitrary elements, iterate in sorted order cheaply, or find the predecessor of a given key. In exchange, its operations are simple, cache-friendly (array-backed), and provably O(log n).

### The Problems It Introduces

- **No efficient search.** Finding whether value `x` exists in a heap is O(n). There is no ordering between siblings and no BST invariant to guide a search.
- **No cheap iteration in sorted order.** To visit elements from smallest to largest, you must extract repeatedly - O(n log n) total. If you need ordered iteration often, a balanced BST or a sorted structure is a better fit.

## Why "Heap"

From the everyday English word: **a heap is a pile**. Things are stacked on top of each other, but only the topmost item is exposed. You can drop something on the pile without caring where it lands, and you can grab whatever is on top without disturbing the rest. That is exactly the abstract behaviour: `push` any value in any order, `pop` always removes the current extremum.

The term was coined by J. W. J. Williams in his 1964 CACM paper "Algorithm 232: Heapsort", which introduced both the data structure and the sorting algorithm built on it.

The unrelated memory-allocation "heap" (the region used for dynamic allocation) borrows the same metaphor but has nothing to do with the data structure. When context is ambiguous, people say "binary heap" for the data structure and "heap memory" for the allocator region.

## Structural Property: Complete Binary Tree

A binary heap is always a **complete binary tree**: every level is fully filled except possibly the last, and the last level is filled from left to right without gaps.

```
Complete (valid heap shape):        Not complete (invalid heap shape):

          10                                    10
         /  \                                  /  \
        20   30                               20   30
       / \   /                               / \    \
      40 50 60                              40 50    70
                                            (gap in level 3)
```

This shape is not decoration. It is what makes the array representation possible: because there are no gaps, the tree maps cleanly onto a contiguous array with no wasted slots. It also bounds the tree height at exactly `⌊log₂ n⌋`, so sift operations are guaranteed O(log n).

## Ordering Property: Min-Heap vs Max-Heap

A **min-heap** satisfies: for every node, `parent.value ≤ child.value`. The minimum sits at the root.

A **max-heap** flips it: `parent.value ≥ child.value`. The maximum sits at the root.

That is all. **Siblings have no ordering relationship.** The heap property is strictly vertical - parent-to-child - never horizontal. This is why a heap cannot be traversed in sorted order without extraction.

```
Min-heap                    Max-heap

     1                          9
    / \                        / \
   3   2                      7   8
  / \ / \                    / \ / \
 7 5 4  9                   3 5 2  1

Every parent ≤ children.    Every parent ≥ children.
Siblings unordered.         Siblings unordered.
```

Notice in the min-heap: `3 > 2` on the same level. That is fine. The invariant does not care.

**In practice, you pick min-heap or max-heap based on what "extract" needs to return.** Need to repeatedly pop the smallest? Min-heap. Repeatedly pop the largest? Max-heap. Some problems need both (`Find Median from Data Stream`), and you use one of each.

## Array Representation

Because the tree is complete, the nodes map onto array indices in level-order (breadth-first) without leaving gaps:

```
Tree:              Array (index → value):

     10            [10, 20, 30, 40, 50, 60, 70]
    /  \             0   1   2   3   4   5   6
   20   30
  / \   / \
 40 50 60 70
```

For a node at index `i` (0-based):

| Relation      | Formula      |
|---------------|--------------|
| Left child    | `2*i + 1`    |
| Right child   | `2*i + 2`    |
| Parent        | `(i - 1) / 2` (integer division) |

Verify against the diagram: parent of index 3 is `(3-1)/2 = 1`, which is 20. Correct. Left child of index 1 is `2*1 + 1 = 3`, which is 40. Correct.

**Why the array wins over pointer-based trees:**

- **No pointer overhead.** A pointer-based tree node carries two 8-byte child pointers per element on a 64-bit system. The array pays zero.
- **Cache locality.** Level-order storage means a parent and its two children are usually within the same or an adjacent cache line. Sift operations touch a chain from a leaf to the root, hitting sequential array regions.
- **No allocation churn.** Insertions just extend the slice. Extractions just shrink it. No `new` per node.

The whole reason heaps use arrays is that the completeness invariant guarantees the array will have no holes. Break completeness and this trick breaks with it.

## Sift-Up and Sift-Down

These are the two primitive operations that restore the heap property after a disruption. Everything the heap exposes is built on them: `peek` is a plain index-0 read (O(1), O(1) space); `push` appends at the tail then sifts up (O(log n) time, O(1) space); `pop` moves the tail to the root, shrinks, and sifts down (O(log n) time, O(1) space).

### Sift-Up (Bubble-Up)

Used when a new element is inserted at the end and may be smaller than its parent (in a min-heap):

```
Insert 2 into min-heap [1, 5, 3, 7, 8]:

Step 1: append 2 at index 5. Parent is index (5-1)/2 = 2, value 3.
  Array: [1, 5, 3, 7, 8, 2]
                        ^ new

Step 2: 2 < 3, swap.
  Array: [1, 5, 2, 7, 8, 3]

Step 3: New position is index 2. Parent is index 0, value 1.
  1 < 2, invariant holds. Stop.
```

Cost: at most `log n` swaps (height of tree).

### Sift-Down (Bubble-Down)

Used when the root is removed and replaced with the last element, which may be larger than its children:

```
Extract-min from [1, 5, 2, 7, 8, 3]:

Step 1: save root (1). Move last element (3) to root, shrink.
  Array: [3, 5, 2, 7, 8]

Step 2: Children of index 0 are indices 1 (=5) and 2 (=2).
  Smaller child is 2. 3 > 2, swap.
  Array: [2, 5, 3, 7, 8]

Step 3: New position is index 2. Children are 5 (out of bounds) and 6 (out of bounds).
  Leaf reached. Stop.
```

Cost: at most `log n` swaps.

**The key detail** for sift-down in a min-heap: always compare with the **smaller** child. Swapping with the larger child would put a value smaller than its new sibling in the parent position, breaking the invariant on the other side.

## Building a Heap

Given an unsorted array of `n` elements, you want to make it a valid heap in place.

### Naive: n × insert

Insert each element one by one. Each insert is O(log n), so total is O(n log n).

### Bottom-Up Heapify: O(n)

There is a much better way. **Sift down every non-leaf node, starting from the last non-leaf and working backwards to index 0.**

The last non-leaf is at index `n/2 - 1`. Here is why: in a 0-indexed array of size `n`, the last index is `n-1`. Its parent is `((n-1)-1)/2 = (n-2)/2 = n/2 - 1` (using integer division for both odd and even `n`). Any index greater than that has no children in the array - it is a leaf.

```
Input: [4, 10, 3, 5, 1]  (n = 5)

Last non-leaf: index n/2 - 1 = 1 (value 10).

Step 1 (i=1): sift down 10.
  Children: index 3 (=5), index 4 (=1). Smaller = 1.
  10 > 1, swap.
  Array: [4, 1, 3, 5, 10]

Step 2 (i=0): sift down 4.
  Children: index 1 (=1), index 2 (=3). Smaller = 1.
  4 > 1, swap.
  Array: [1, 4, 3, 5, 10]
  Now at index 1. Children: index 3 (=5), index 4 (=10). Smaller = 5.
  4 < 5, invariant holds. Stop.

Result: [1, 4, 3, 5, 10] - a valid min-heap.
```

**Why is this O(n) and not O(n log n)?**

The intuition is that most nodes are near the bottom of the tree, where the sift-down distance is small. Only one node (the root) can sift down the full height `log n`. Half the nodes are leaves and sift down zero distance.

Formally, at height `h` (with leaves at height 0), there are at most `⌈n / 2^(h+1)⌉` nodes, each doing at most `h` work. Summing:

```
Total work = Σ (n / 2^(h+1)) × h  for h = 0 to log n
           = n × Σ h / 2^(h+1)
           ≤ n × 2                    (the series Σ h/2^h converges to 2)
           = O(n)
```

So an in-place `Build-Heap` takes linear time. This matters: it is why heap sort's build phase is O(n) rather than O(n log n), and it is the reason `heap.Init` in Go's standard library is O(n).

Linear heapify also gives you the cheapest way to **merge two heaps** of sizes `n` and `m`: concatenate the backing arrays and run build-heap once on the result. Total cost O(n + m), beating `m` separate inserts at O(m log(n + m)). Specialized heap variants (binomial, Fibonacci) do better for repeated merges, but for binary heaps this concat-and-heapify trick is the standard move.

## Heap Sort

Idea: build a max-heap, then repeatedly extract the max to the **end** of the array. After `n` extractions, the array is sorted ascending in place.

```
Input:  [4, 10, 3, 5, 1]

Build max-heap:  [10, 5, 3, 4, 1]

Extract max (10), swap with last, shrink, sift down:
  [5, 4, 3, 1 | 10]

Extract max (5), swap with last, shrink, sift down:
  [4, 1, 3 | 5, 10]

Extract max (4), swap with last, shrink, sift down:
  [3, 1 | 4, 5, 10]

Extract max (3), swap with last, shrink, sift down:
  [1 | 3, 4, 5, 10]

Sorted: [1, 3, 4, 5, 10]
```

**Properties:**

- Time: O(n log n) worst case, average, and best. No degradation on adversarial input (unlike quicksort).
- Space: O(1) auxiliary - done in place.
- **Not stable.** Equal keys can swap during sift operations.
- Poor cache performance vs merge sort or quicksort. Sift-down jumps between distant indices (parent to children).

Heap sort is rarely the default in practice for these reasons, but its worst-case O(n log n) with O(1) space makes it useful in **introsort** (the hybrid used by most standard libraries, including Go's `sort.Sort`): quicksort is used first, and heap sort takes over if recursion goes too deep, preventing worst-case O(n²) behaviour.

> [!NOTE]
> Heap sort mechanics are covered in more depth in `dsa/algorithms/sorting.md`. This file focuses on the heap data structure itself.

## Heaps in Go: container/heap

Go's standard library exposes heap operations through `container/heap`. It does not give you a ready-made priority queue - instead, you implement the `heap.Interface` and the package provides the sift logic on top.

```go
type Interface interface {
    sort.Interface        // Len, Less, Swap
    Push(x any)           // append to underlying storage
    Pop() any             // remove from the end and return it
}
```

Two things to notice:

1. **`Push` and `Pop` on the interface are NOT the heap operations.** They only manipulate the tail of your slice. The heap package's `heap.Push` and `heap.Pop` are the real operations - they call your `Push`/`Pop` and then run sift-up or sift-down.
2. **`Less` decides the heap type.** `h[i] < h[j]` makes a min-heap; flip to `>` for max-heap.

### Minimum Viable Min-Heap of Ints

```go
package main

import (
    "container/heap"
    "fmt"
)

type IntHeap []int

func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] } // min-heap
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }

func (h *IntHeap) Push(x any) {
    *h = append(*h, x.(int))
}

func (h *IntHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

func main() {
    h := &IntHeap{}
    heap.Push(h, 5)
    heap.Push(h, 1)
    heap.Push(h, 3)
    fmt.Println(heap.Pop(h)) // 1
    fmt.Println(heap.Pop(h)) // 3
    fmt.Println(heap.Pop(h)) // 5
}
```

**Why the pointer receiver on `Push` and `Pop`?** Because they resize the slice header (`*h = ...`). `Len`, `Less`, and `Swap` do not resize, so a value receiver is fine for them, but pointer receivers work too and many prefer the consistency.

**The `any` (aliased `interface{}`) parameter is a design cost from Go's pre-generics era.** Every push and pop involves an interface boxing/unboxing plus a type assertion. For a tight inner loop, this is measurable. Generic priority queues built by hand can be faster, but `container/heap` is the idiomatic choice for interview code and general use.

### Max-Heap

Flip `Less`:

```go
func (h IntMaxHeap) Less(i, j int) bool { return h[i] > h[j] }
```

Or, for a min-heap you already have, push negated values and negate again on pop. Both work; the flipped `Less` is cleaner and does not risk overflow when values approach `math.MinInt`.

### Initializing from an Existing Slice

To convert a slice to a heap in O(n) rather than n × O(log n):

```go
h := IntHeap{5, 3, 8, 1, 9, 2, 7}
heap.Init(&h) // O(n) bottom-up heapify
```

Use this whenever you start from a known collection. `heap.Init` calls sift-down from index `n/2 - 1` down to 0 - the same algorithm derived above.

### Updating and Removing at an Index

`container/heap` also gives you:

- `heap.Fix(h, i)` - re-heapify after you mutated the value at index `i`. O(log n). Used when you change a priority in place.
- `heap.Remove(h, i)` - remove the element at index `i`. O(log n). Rarely needed at interview scale.

Both require knowing the index. Since a heap has no search, you typically maintain an external map from value to index if you need this pattern.

## Custom Heap Implementation

Writing a heap by hand is a common interview exercise and worth being fluent in without leaning on `container/heap`. Here is a complete min-heap from scratch:

```go
type IntMinHeap struct {
    data []int
}

func (h *IntMinHeap) Len() int   { return len(h.data) }
func (h *IntMinHeap) Peek() int  { return h.data[0] }

func (h *IntMinHeap) siftUp(i int) {
    for i > 0 {
        parent := (i - 1) / 2
        if h.data[parent] <= h.data[i] {
            return
        }
        h.data[parent], h.data[i] = h.data[i], h.data[parent]
        i = parent
    }
}

func (h *IntMinHeap) siftDown(i int) {
    n := len(h.data)
    for {
        left, right := 2*i+1, 2*i+2
        smallest := i
        if left < n && h.data[left] < h.data[smallest] {
            smallest = left
        }
        if right < n && h.data[right] < h.data[smallest] {
            smallest = right
        }
        if smallest == i {
            return
        }
        h.data[i], h.data[smallest] = h.data[smallest], h.data[i]
        i = smallest
    }
}

func (h *IntMinHeap) Push(v int) {
    h.data = append(h.data, v)
    h.siftUp(len(h.data) - 1)
}

func (h *IntMinHeap) Pop() int {
    top := h.data[0]
    n := len(h.data)
    h.data[0] = h.data[n-1]
    h.data = h.data[:n-1]
    if len(h.data) > 0 {
        h.siftDown(0)
    }
    return top
}

// O(n) bottom-up build.
func NewIntMinHeap(nums []int) *IntMinHeap {
    h := &IntMinHeap{data: append([]int(nil), nums...)}
    for i := len(h.data)/2 - 1; i >= 0; i-- {
        h.siftDown(i)
    }
    return h
}
```

Two production-lens notes a senior reviewer would flag:

- **The `siftDown` `for` loop is unbounded but terminates by shrinking the range every iteration.** Left and right indices grow as `i` moves down; the loop exits when the current index is already the smallest. Interviewers sometimes prefer a bounded `for left < n` style - both are correct; the guard is on `left < n` inside the loop.
- **`NewIntMinHeap` copies the input.** `append([]int(nil), nums...)` is the idiomatic way to defensive-copy a slice. Skipping this and using `nums` directly would leave the caller's slice mutated, which is a subtle bug.

## When to Reach for a Heap

The signal is: **"repeatedly find or extract the min/max of a dynamic set."**

Reach for a heap when:

- You need the top-K smallest or largest across a stream (use a size-K opposite heap).
- You need a running median (two heaps).
- You are running a scheduling or event simulation and events must fire in time order.
- You are implementing Dijkstra's or Prim's algorithm - the "next node to process" is always the one with minimum tentative distance.
- You need a priority queue with dynamic priorities and rare arbitrary updates.

Reach for something else when:

- You need full sorted order - use a balanced BST or a sorted structure.
- You need fast search for arbitrary elements - use a hash map or BST.
- You just need one-shot sorting - use `sort.Slice` (introsort). Heap sort is only useful when you also need the priority-queue behaviour.
- You need thread-safe concurrent access - `container/heap` is not concurrent-safe; wrap it in a mutex or use a channel-based design.

## Where JavaScript Differs

JavaScript has no built-in priority queue or heap in the standard library - a well-known gap, and nothing analogous to Go's `container/heap`. You either implement one by hand (same algorithm as the Go custom heap above), or reach for a library like `@datastructures-js/priority-queue`. LeetCode's JavaScript environment includes this library.

## LeetCode Problems

### 1. Last Stone Weight - [#1046 (Easy)](https://leetcode.com/problems/last-stone-weight/)

You are given an array of stone weights. In each turn, pick the two heaviest stones, smash them together: if equal, both are destroyed; if not, the difference goes back into the pile. Return the weight of the last stone remaining (or 0 if none).

<details>
<summary>Brute Force</summary>

Sort the array on every turn, pop the two tail values, reinsert the difference, repeat.

Time: O(n² log n) worst case - up to n-1 turns, each doing a full sort. Space: O(1) if sorting in place.

The waste: a full sort recomputes every rank between turns though only the top two change, and the sorted suffix is thrown away each pass.
</details>

<details>
<summary>Hint 1</summary>

Every turn asks for the two largest values, which then re-enter the collection modified. A max-heap answers "give me the largest" in O(log n) and lets you push the difference back cheaply.
</details>

<details>
<summary>Hint 2</summary>

Seed a max-heap with all weights (`heap.Init` on the slice gives O(n) build). While at least two stones remain, pop the top two. If they differ, push the difference. When only zero or one stone remains, return it.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(n log n) | Space: O(n)
import "container/heap"

type IntMaxHeap []int

func (h IntMaxHeap) Len() int           { return len(h) }
func (h IntMaxHeap) Less(i, j int) bool { return h[i] > h[j] }
func (h IntMaxHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntMaxHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *IntMaxHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

func lastStoneWeight(stones []int) int {
    h := IntMaxHeap(stones)
    heap.Init(&h) // O(n) bottom-up heapify, not n × O(log n)
    for h.Len() > 1 {
        y := heap.Pop(&h).(int)
        x := heap.Pop(&h).(int)
        if y != x {
            heap.Push(&h, y-x)
        }
    }
    if h.Len() == 0 {
        return 0
    }
    return h[0]
}
```
</details>

### 2. Seat Reservation Manager - [#1845 (Medium)](https://leetcode.com/problems/seat-reservation-manager/)

Design a system that manages `n` seats numbered `1` through `n`, all initially available. Support two operations: `reserve()` returns the smallest-numbered available seat, and `unreserve(seatNumber)` returns a seat to the pool.

<details>
<summary>Brute Force</summary>

Keep a boolean array `taken` of size n. `reserve` linearly scans for the first `false`, flips it, returns the index. `unreserve` flips the slot back.

Time: `reserve` O(n), `unreserve` O(1). Over m calls dominated by reservations: O(m·n). Space: O(n).

The waste: every `reserve` re-scans slots it already knows are taken. No structure remembers "the current minimum free seat".
</details>

<details>
<summary>Hint 1</summary>

Both operations must be fast, and each `reserve` wants the minimum of a changing set. What data structure lets you extract the minimum, and reinsert an arbitrary value, both in logarithmic time?
</details>

<details>
<summary>Hint 2</summary>

Store the available seat numbers in a min-heap. `reserve` pops the root. `unreserve` pushes the returned number. No scan, no sort, no bookkeeping beyond the heap itself.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// reserve / unreserve: O(log n) | Space: O(n)
import "container/heap"

type IntHeap []int

func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *IntHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

type SeatManager struct {
    h *IntHeap
}

func Constructor(n int) SeatManager {
    h := &IntHeap{}
    for i := 1; i <= n; i++ {
        *h = append(*h, i)
    }
    heap.Init(h) // O(n) bottom-up heapify
    return SeatManager{h: h}
}

func (sm *SeatManager) Reserve() int {
    return heap.Pop(sm.h).(int)
}

func (sm *SeatManager) Unreserve(seatNumber int) {
    heap.Push(sm.h, seatNumber)
}
```

Note the construction cost: `heap.Init` is O(n), not O(n log n). For this input the array is already in heap order so it changes nothing, but the habit matters: whenever you seed a heap from a known collection, use `Init`, not a loop of `Push`.
</details>

### 3. Task Scheduler - [#621 (Medium)](https://leetcode.com/problems/task-scheduler/)

Given an array of tasks (uppercase letters) and a cooldown `n`, find the minimum number of intervals the CPU takes to finish all tasks. Two identical tasks must be at least `n` intervals apart; idle intervals are allowed.

<details>
<summary>Brute Force</summary>

Simulate interval by interval. At each step, scan the 26 counts, pick the task with the highest remaining count whose last-scheduled time is at least `n` intervals ago, run it (or idle if none qualifies), advance time.

Time: O(T · 26) where T is the final answer, which can be up to O(tasks² ) in the worst case. Space: O(26).

It works but duplicates effort: the "pick the next eligible task" scan does not reuse priority information across intervals, and the time cursor advances one slot at a time instead of skipping full cooling cycles.
</details>

<details>
<summary>Hint 1</summary>

The scarcest resource is the most frequent task - it dictates the schedule. In each "cycle" of `n+1` slots, you want to run the currently most frequent tasks so they cool down soonest.
</details>

<details>
<summary>Hint 2</summary>

Count task frequencies. Push all non-zero counts into a max-heap. Simulate cycles: pop up to `n+1` tasks from the heap, decrement each, push back if any count remains. If the heap is empty after the cycle, add only the number of tasks you actually ran (no trailing idle time). Otherwise add `n+1`. Continue until the heap is empty.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(T log 26) = O(T) since alphabet is bounded | Space: O(1)
import "container/heap"

type FreqMaxHeap []int

func (h FreqMaxHeap) Len() int           { return len(h) }
func (h FreqMaxHeap) Less(i, j int) bool { return h[i] > h[j] }
func (h FreqMaxHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *FreqMaxHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *FreqMaxHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

func leastInterval(tasks []byte, n int) int {
    freq := [26]int{}
    for _, t := range tasks {
        freq[t-'A']++
    }
    h := &FreqMaxHeap{}
    for _, f := range freq {
        if f > 0 {
            heap.Push(h, f)
        }
    }
    time := 0
    for h.Len() > 0 {
        var picked []int
        for i := 0; i <= n; i++ {
            if h.Len() > 0 {
                picked = append(picked, heap.Pop(h).(int))
            }
        }
        for _, f := range picked {
            if f-1 > 0 {
                heap.Push(h, f-1)
            }
        }
        if h.Len() == 0 {
            time += len(picked)
        } else {
            time += n + 1
        }
    }
    return time
}
```
</details>

### 4. Reorganize String - [#767 (Medium)](https://leetcode.com/problems/reorganize-string/)

Given a string, rearrange it so no two adjacent characters are the same. Return any valid arrangement, or an empty string if impossible.

<details>
<summary>Brute Force</summary>

Try every permutation of the string; for each, check that no two adjacent characters match. Return the first valid one, or empty.

Time: O(n! · n). Space: O(n) for the permutation stack.

Hopeless beyond tiny inputs. Even pruning by placing characters one position at a time and backtracking on conflict is exponential in the worst case, because the branching factor is the number of distinct remaining characters.
</details>

<details>
<summary>Hint 1</summary>

The character with the most remaining copies is the hardest to place, so place it as early as you are allowed to. Build the string one position at a time, always reaching for the most frequent remaining character.
</details>

<details>
<summary>Hint 2</summary>

Keep remaining counts in a max-heap. Pop the top. If it differs from the last placed character, place it. If it matches, set it aside, place the second most frequent instead, then return both to the heap. If there is no second character to fall back on, no valid arrangement exists.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(n log k) = O(n), k <= 26 distinct chars | Space: O(n) output, O(k) heap
import "container/heap"

type charFreq struct {
    ch    byte
    count int
}

type CharMaxHeap []charFreq

func (h CharMaxHeap) Len() int           { return len(h) }
func (h CharMaxHeap) Less(i, j int) bool { return h[i].count > h[j].count }
func (h CharMaxHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *CharMaxHeap) Push(x any)        { *h = append(*h, x.(charFreq)) }
func (h *CharMaxHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

func reorganizeString(s string) string {
    var freq [26]int
    for i := 0; i < len(s); i++ {
        freq[s[i]-'a']++
    }
    h := make(CharMaxHeap, 0, 26)
    for i, f := range freq {
        if f > 0 {
            h = append(h, charFreq{ch: byte('a' + i), count: f})
        }
    }
    heap.Init(&h) // O(k) build

    out := make([]byte, 0, len(s))
    for h.Len() > 0 {
        cur := heap.Pop(&h).(charFreq)
        if len(out) > 0 && out[len(out)-1] == cur.ch {
            if h.Len() == 0 {
                return "" // only the blocked char is left: impossible
            }
            next := heap.Pop(&h).(charFreq)
            out = append(out, next.ch)
            if next.count--; next.count > 0 {
                heap.Push(&h, next)
            }
            heap.Push(&h, cur) // untouched, back in the pool
        } else {
            out = append(out, cur.ch)
            if cur.count--; cur.count > 0 {
                heap.Push(&h, cur)
            }
        }
    }
    return string(out)
}
```

Each loop iteration writes exactly one character and does O(log k) heap work. The adjacency check is explicit, so the result is valid no matter how the heap breaks ties between equal counts. A shorter variant pops two characters per iteration and writes both, but it only stays correct when ties happen to keep the just-written character off the top, which is an accident of the heap implementation rather than a guarantee.

No `(n+1)/2` pre-check is needed: an impossible input always ends with only the blocked character left in the heap, which hits the `return ""` branch.
</details>

### 5. Furthest Building You Can Reach - [#1642 (Medium)](https://leetcode.com/problems/furthest-building-you-can-reach/)

Given building heights, `bricks`, and `ladders`, start at index 0 and move rightward. If the next building is not taller, move for free. If it is taller, you must spend either a ladder (any single climb) or `diff` bricks. Return the furthest index reachable.

<details>
<summary>Brute Force</summary>

Try every assignment: at each positive climb, choose either a ladder or bricks, recurse, and track the furthest reachable index across all choices.

Time: O(2^n) where n is the number of positive climbs. Space: O(n) recursion depth.

The waste: many assignments reach the same `(index, bricks_left, ladders_left)` state and are recomputed. Memoising on that state is O(n · bricks · ladders), still too much when bricks can be large. The greedy insight - "ladders should cover the largest climbs" - collapses it to one pass.
</details>

<details>
<summary>Hint 1</summary>

Ladders are best spent on the largest climbs. Bricks are best spent on the smallest. At any point, if you have used more than `ladders` climbs, the smallest of them should be converted to bricks.
</details>

<details>
<summary>Hint 2</summary>

Walk left to right. For each positive height difference, push it onto a min-heap. If the heap size exceeds `ladders`, pop the smallest jump and pay for it with bricks. If bricks go negative, return the current index - you cannot continue.
</details>

<details>
<summary>Solution (Go)</summary>

```go
// Time: O(n log n) | Space: O(n)
import "container/heap"

type IntHeap []int

func (h IntHeap) Len() int           { return len(h) }
func (h IntHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h IntHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *IntHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *IntHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[:n-1]
    return x
}

func furthestBuilding(heights []int, bricks int, ladders int) int {
    h := &IntHeap{}
    for i := 0; i < len(heights)-1; i++ {
        diff := heights[i+1] - heights[i]
        if diff <= 0 {
            continue
        }
        heap.Push(h, diff)
        if h.Len() > ladders {
            bricks -= heap.Pop(h).(int)
            if bricks < 0 {
                return i
            }
        }
    }
    return len(heights) - 1
}
```
</details>

## References

- Williams, J. W. J. (1964). "Algorithm 232: Heapsort". *Communications of the ACM*, 7(6): 347-348.
- Cormen, Leiserson, Rivest, Stein - *Introduction to Algorithms* (CLRS), Ch. 6 (Heapsort) and §6.5 (Priority Queues)
- Sedgewick & Wayne - *Algorithms* (4th ed.), §2.4 (Priority Queues)
- [Go package documentation: container/heap](https://pkg.go.dev/container/heap)
- [Go source: container/heap implementation](https://cs.opensource.google/go/go/+/refs/tags/go1.22.0:src/container/heap/heap.go)
- [Wikipedia: Binary heap](https://en.wikipedia.org/wiki/Binary_heap)
- [NeetCode: Heap / Priority Queue roadmap](https://neetcode.io/roadmap)