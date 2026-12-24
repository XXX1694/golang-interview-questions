# Live Coding Round in Go interview questions

Big O, hashing, two pointers, sliding window, stacks, binary search, heaps and graphs in Go, plus concurrent tasks such as a bounded worker pool. Middle · 18 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-coding-round/)** · [All Go topics](../README.md#all-topics)

### 1. What is Big-O notation, and what do lookup, insert and delete cost on a Go slice, a map and a sorted slice?

Big-O describes how an algorithm's time or memory grows with the input size n, ignoring constant factors: O(1) stays flat, O(n) doubles when n doubles, O(n²) quadruples. In a live round you state both the time and the extra memory of your solution.

[Full answer →](https://irbisa.com/topic/go-coding-round/what-is-big-o-notation/)

### 2. Write a function that returns the intersection of two unsorted slices of any length. What does it cost, and what do you ask about duplicates first?

Count the elements of one slice in a map, then walk the other and keep every element whose count is still above zero, decrementing it: O(n + m) time and O(min(n, m)) extra memory, instead of O(n·m) for two nested loops.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74902)

### 3. Check that a string of brackets like `([]{})` is balanced. Which structure do you use, and which inputs break a solution that only counts brackets?

Use a stack: push every opening bracket, and on a closing one pop and check that it is the matching kind. The string is balanced when no pop fails and the stack is empty at the end: O(n) time, O(n) memory in the worst case.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74903)

### 4. Check whether a string is a palindrome ignoring case, spaces and punctuation, so `А роза упала на лапу Азора` passes. Why does comparing `s[i]` with `s[len(s)-1-i]` fail?

Move two pointers inward from both ends, skip anything that is not a letter or digit, and compare the rest with `unicode.ToLower`. Indexing `s[i]` reads bytes, and each Cyrillic letter is two bytes, so a byte-by-byte mirror compares the first byte of one letter with the second byte of another.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74904)

### 5. Check in one pass whether a slice is monotonic, entirely non-decreasing or entirely non-increasing. Which inputs do quick solutions get wrong?

Keep two flags, `up` and `down`, both `true` at the start: a pair with `a[i-1] > a[i]` clears `up`, a pair with `a[i-1] < a[i]` clears `down`, and the slice is monotonic if either flag survives. One pass, O(n) time, O(1) memory, nothing sorted.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74905)

### 6. Reverse a singly linked list in place. Write it iteratively, and say what the recursive version costs in Go.

Walk the list once with `prev` and `cur`: save `cur.Next`, point `cur.Next` back at `prev`, then move both one node on. When `cur` is `nil`, `prev` is the new head. O(n) time and O(1) extra memory.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74906)

### 7. Deduplicating 200,000 addresses with this function takes about 15 seconds. What is its time complexity, and how do you bring it down to O(n)?

```go
// uniqueEmails returns each address once, case-insensitively, in input order.
func uniqueEmails(emails []string) []string {
	var out []string
	for _, e := range emails {
		e = strings.ToLower(strings.TrimSpace(e))
		if !slices.Contains(out, e) {
			out = append(out, e)
		}
	}
	return out
}
```

It is O(n²): `slices.Contains` scans everything kept so far, so with mostly distinct addresses the k-th one is compared with up to k-1 others, about n²/2 comparisons in total. A `map[string]struct{}` of seen addresses answers "seen?" in O(1) on average, and the whole function becomes O(n).

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74907)

### 8. Group a list of words into anagrams, so that `eat`, `tea` and `ate` end up together. What do you use as the map key in Go, and what does it cost?

Give every word a key that all its anagrams share, and append the word to `groups[key]`. The key is either the word's letters sorted, O(k log k) for a word of length k, or a `[26]int` of letter counts, O(k), which works because Go arrays are comparable and can be map keys.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74908)

### 9. Find the length of the longest substring without repeating characters in O(n). How does the window move, and what changes for non-ASCII text?

Keep a window with no repeats and a map from each character to where it was last seen. When the current character was last seen inside the window, move `start` just past that position; the answer is the widest window seen. Both edges only move forward: O(n).

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74909)

### 10. Merge overlapping intervals such as booking slots `[1,3] [2,6] [8,10] [9,12]`. Why do you sort first, and what does it cost?

Sort by start, then walk once: if the next interval starts before the last merged one ends, extend that end to the larger of the two; otherwise start a new interval. After sorting, intervals that can overlap are neighbours, so one pass is enough: O(n log n) overall, set by the sort.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74910)

### 11. Find the bug: this binary search for the first timestamp at or after `t` hangs forever on some inputs.

```go
// firstAtOrAfter returns the index of the first element >= t,
// or len(ts) if there is none. ts is sorted.
func firstAtOrAfter(ts []int64, t int64) int {
	lo, hi := 0, len(ts)-1
	for lo <= hi {
		mid := lo + (hi-lo)/2
		if ts[mid] < t {
			lo = mid + 1
		} else {
			hi = mid // mid may be the answer, so keep it
		}
	}
	return lo
}
```

The loop mixes two conventions: `hi := len(ts)-1` with `lo <= hi` is a closed range, which needs `hi = mid - 1`, but `hi = mid` belongs to a half-open one. Once `lo == hi` and `ts[mid] >= t`, `hi = mid` changes nothing, and the loop spins forever.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74911)

### 12. Find the bug: `topK` on `container/heap` returns `k` words, but rarely the most frequent ones, and a different set on every run.

```go
type entry struct {
	word  string
	count int
}

// topK uses minHeap, a []entry implementing heap.Interface (least frequent at the root).
func topK(counts map[string]int, k int) []entry {
	h := &minHeap{}
	for w, c := range counts {
		h.Push(entry{w, c})
		if h.Len() > k {
			h.Pop() // drop the least frequent
		}
	}
	return *h
}
```

`h.Push` and `h.Pop` are the type's own methods, which only append and remove the last element; heap order is kept by the package functions `heap.Push(h, x)` and `heap.Pop(h)`. So every `Pop` drops the entry just pushed, and `topK` returns the first `k` words in random map order.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74912)

### 13. Implement an LRU cache with O(1) `Get` and `Put`. Which two structures do you combine in Go, and why is a map alone not enough?

A map from key to a node of a doubly linked list that keeps entries from most to least recently used. `Get` finds the node through the map and moves it to the front; `Put` inserts at the front and, over capacity, removes the back node and deletes its key from the map. Every step is O(1).

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74913)

### 14. Count the islands in a grid of `0`s and `1`s. BFS or DFS, and why can a recursive DFS crash on a 3000×3000 map in Go?

Scan every cell; each time you meet land that is not yet visited, count one island and flood-fill it, marking every connected land cell as visited, with BFS or DFS. Every cell is handled a constant number of times: O(rows × cols) time and memory.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74914)

### 15. Two channels each deliver numbers in ascending order. Merge them into one ascending channel. Why does a `select` over both not work, and what changes for k channels?

Hold the current head of each input: read one value from each, send the smaller, and refill only the side it came from. When one input closes, the rest of the other flows through, and the output is closed once both are drained. O(n + m) time, and only two values are held at any moment.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74915)

### 16. Given services and the services each one depends on, return an order to start them in, or report the cycle that makes it impossible.

This is a topological sort. A depth-first search that appends a service only after all its dependencies yields a valid start order directly; tracking which services are on the current path catches a cycle the moment the search steps back onto one, and that path is the cycle to report. O(V + E).

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74916)

### 17. Write a concurrent crawler: follow links from one URL up to depth 2, fetch each URL once, with at most 10 fetches in flight. How does it know it has finished?

Fetch each page in its own goroutine: a mutex-guarded `visited` set claims a URL before it is scheduled, a buffered channel caps fetches in flight, and a `sync.WaitGroup` counts unfinished pages. A page adds its links to the count before its own `Done`, so `Wait` returns only when no work is left.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74917)

### 18. Write a client-side balancer over unreliable backends: spread calls round-robin, and on a failure retry the next backend until one succeeds or the context ends.

Keep the backends in a slice and an `atomic.Uint64` counter: each call takes its starting index with `Add(1)`, tries backends from there around the ring and returns the first success. It stops after one full round or once `ctx` is done, and returns every failure joined with `errors.Join`.

[Full answer →](https://irbisa.com/topic/go-coding-round/#q-74918)
