# Slices, Maps & Strings interview questions

Slice headers, append aliasing, map internals, runes and strings.Builder. Junior · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-collections/)** · [All Go topics](../README.md#all-topics)

### 1. What is the difference between an array and a slice in Go, and what does a slice header contain?

An **array is a fixed-size value whose length is part of its type**, so assigning or passing it copies every element; a **slice is a small header** (pointer to an array, `len` and `cap`) that views part of an array it shares with others.

[Full answer →](https://irbisa.com/topic/go-collections/what-is-the-difference-between-an-array-and-a-slice-in-go/)

### 2. What is the difference between a nil slice and an empty slice, and what can you do with a nil slice?

The zero value of a slice is **`nil`: a header with a nil pointer, `len` 0 and `cap` 0**. An empty slice such as `[]int{}` also has `len` 0 but a non-nil pointer. Almost all code treats the two the same.

[Full answer →](https://irbisa.com/topic/go-collections/what-is-the-difference-between-a-nil-slice-and-an-empty-slice/)

### 3. What is the difference between `make([]T, n)` and `make([]T, 0, n)`, and what goes wrong when you `append` to the first one?

`make([]T, n)` creates a slice that **already holds n zero values** (`len` n); `make([]T, 0, n)` is empty with room for n (`len` 0, `cap` n). `append` always writes after `len`, so appending to the first one leaves n zero values in front of your data.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70206)

### 4. How do you make an independent copy of a slice, and why does `copy` into `make([]T, 0, n)` copy nothing?

`b := a` copies only the header, so both still share one array; a real copy needs new memory: **`slices.Clone(a)`** (Go 1.21+), or `make` with the right length plus `copy`. `copy` counts `len`, not `cap`, so it copies nothing into `make([]T, 0, n)`.

[Full answer →](https://irbisa.com/topic/go-collections/how-do-you-make-an-independent-copy-of-a-slice/)

### 5. What does this loop print, and how do you change the elements of a slice inside a `range` loop?

```go
type Item struct {
	Name  string
	Count int
}

items := []Item{{"a", 1}, {"b", 2}}
for _, it := range items {
	it.Count++
}
fmt.Println(items)
```

It prints `[{a 1} {b 2}]`: the range variable `it` is **a copy of each element**, so `it.Count++` changes the copy and the slice stays as it was.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70018)

### 6. Why does `len("Дмитрий")` return 14, and how do you count, index and iterate the characters of a Go string?

A Go string is **an immutable sequence of bytes, usually UTF-8**, so `len` counts bytes and `s[0]` is one `byte`. `Дмитрий` is 7 letters, each Cyrillic letter takes 2 bytes, so 14.

[Full answer →](https://irbisa.com/topic/go-collections/why-does-len-return-14/)

### 7. How do you check whether a key exists in a map, and what happens when you write to a map you never initialised?

Reading a map **never fails: a missing key returns the zero value**, so presence is asked separately with the comma-ok form `v, ok := m[k]`, where `ok` is `true` only if the key is really there; writing to a nil map panics, reading from it is fine.

[Full answer →](https://irbisa.com/topic/go-collections/how-do-you-check-whether-a-key-exists-in-a-map/)

### 8. Why is the iteration order of a Go map random, and how do you get a stable order?

The spec does not define map order, and **the runtime deliberately starts each `range` at a random position**, so no code can come to rely on one. For stable output, sort the keys and range over them.

[Full answer →](https://irbisa.com/topic/go-collections/why-is-the-iteration-order-of-a-go-map-random/)

### 9. How do you sort a slice of structs by one field, and by two fields?

Use **`slices.SortFunc(s, cmp)`** with a function that returns a negative number, zero or a positive number, usually built from `cmp.Compare`; `cmp.Or` adds a second key that is used only when the first one is equal.

[Full answer →](https://irbisa.com/topic/go-collections/how-do-you-sort-a-slice-of-structs-by-one-field-and-by-two-fields/)

### 10. Is a slice passed to a function by value or by reference? What does this program print?

```go
func add(s []int) {
	s[0] = 100
	s = append(s, 4)
	s[1] = 200
}

func main() {
	a := make([]int, 3, 10)
	add(a)
	fmt.Println(a, len(a), a[:4])
}
```

Go passes everything by value, and **a slice's value is its header**: the function gets its own copy of pointer, `len` and `cap`, pointing at the caller's array. It prints `[100 200 0] 3 [100 200 0 4]`.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70205)

### 11. How does `append` grow a slice, and when does it allocate a new array?

If the new elements fit in `cap`, **`append` writes into the existing array and allocates nothing**; otherwise it allocates a bigger array, copies the elements over and returns a header pointing at it. Small slices double; from 256 elements the growth eases off towards 1.25×.

[Full answer →](https://irbisa.com/topic/go-collections/how-does-append-grow-a-slice/)

### 12. Two slices are appended from the same base slice. What does this code print, and why?

```go
base := make([]int, 2, 3) // [0 0], one free slot
x := append(base, 1)
y := append(base, 2)
fmt.Println(x, y)

z := append(x, 3) // x is already full
z[0] = 7
fmt.Println(x[0], z[0])
```

It prints `[0 0 2] [0 0 2]` and then `0 7`. **Both appends wrote into the one free slot of `base`'s array**, so `y` overwrote what `x` had put there; `z` was appended to a full slice, so it got a new array.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70207)

### 13. What does the three-index slice expression `s[low:high:max]` do, and when do you need it?

It slices like `s[low:high]` but also **sets the capacity to `max - low`**, so the result cannot reach the elements past `max`. With `max == high` the first `append` has to allocate a fresh array instead of overwriting the caller's data.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70022)

### 14. Why is building a string with `s += part` in a loop slow, and when do you use `strings.Builder`, `strings.Join` or `bytes.Buffer`?

Strings are immutable, so **every `s += part` allocates a new string and copies everything built so far** into it: n appends copy O(n²) bytes. `strings.Builder` appends into one growing buffer and returns the result without a final copy.

[Full answer →](https://irbisa.com/topic/go-collections/why-is-building-a-string-with-s-part-in-a-loop-slow/)

### 15. Is it safe to delete from or add to a map while ranging over it?

**Deleting is safe and well defined**: an entry removed before the loop reaches it is simply not produced. **Adding is legal but unpredictable**: a key inserted during the loop may or may not be visited in that same loop.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70211)

### 16. Why does `m["a"].Count++` not compile when `m` is a `map[string]Item`, and how do you update a struct stored in a map?

Map elements are **not addressable** (the map may move entries when it grows), so you cannot assign to a field of a map value or take its address (`cannot assign to struct field m["a"].Count in map`). Copy the struct out, change it and store it back, or keep pointers in the map.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70210)

### 17. How is a Go map implemented, and what changed when Go 1.24 switched to Swiss tables?

A map is **a hash table**: the key's hash, with a random per-map seed, decides where to look, so get, put and delete are O(1) on average. Since Go 1.24 the runtime uses Swiss tables (groups of 8 slots with a control byte per slot) instead of buckets with overflow chains.

[Full answer →](https://irbisa.com/topic/go-collections/how-is-a-go-map-implemented/)

### 18. Is a Go map safe for concurrent use? What happens on concurrent writes, and how do you protect a shared map?

No. Concurrent reads are fine, but a write alongside any other access is a data race, and the runtime may stop the process with **`fatal error: concurrent map writes`**, which is a fatal error, not a panic, so `recover()` cannot catch it.

[Full answer →](https://irbisa.com/topic/go-collections/is-a-go-map-safe-for-concurrent-use/)

### 19. What do the `slices` and `maps` packages replace, and which `slices` functions change the slice you pass in?

Since Go 1.21 they cover **the loops everyone used to write by hand** (`slices.Contains`, `Index`, `Sort`, `BinarySearch`, `Compact`, `maps.Clone`). `Sort` and `Reverse` work in place; `Delete`, `Insert`, `Compact` and `Replace` return a new header you must assign.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70024)

### 20. Find the bug: after `removeExpired`, some expired sessions are still in the slice.

```go
type Session struct {
	ID        string
	ExpiresAt time.Time
}

// removeExpired drops every session that has expired.
func removeExpired(sessions []Session, now time.Time) []Session {
	for i := 0; i < len(sessions); i++ {
		if sessions[i].ExpiresAt.Before(now) {
			sessions = append(sessions[:i], sessions[i+1:]...)
		}
	}
	return sessions
}
```

The loop advances `i` after removing an element, but `append(sessions[:i], sessions[i+1:]...)` has just shifted the next session into index `i`, so it is never checked: of two adjacent expired sessions, the second one survives.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70026)

### 21. Does `s = s[:5]` free the rest of a large slice? How can a small subslice keep a big array in memory?

No. Reslicing only changes the header; **the backing array stays allocated while any slice points into it**, so keeping `body[:64]` of a 4 MB request body keeps all 4 MB alive.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70208)

### 22. Removing an element with `s = append(s[:i], s[i+1:]...)` works, so how can it leak memory, and what does `slices.Delete` do differently?

The `append` **shifts the tail left inside the same array** and returns a header one shorter, but the old last slot still holds its value. In a slice of pointers that stale copy keeps the object reachable for as long as the array lives.

[Full answer →](https://irbisa.com/topic/go-collections/removing-an-element-with-s-append-s-i-s-i-1-works-so-how-can-it-leak-memory/)

### 23. Can several goroutines use the same slice or `[]byte` buffer, and how do you do it safely?

Reading a slice nobody writes is safe; **a write while another goroutine reads or writes the same element is a data race**, and `append` races too, because it updates the header and may write into a shared array. Give each goroutine its own part, or hand over ownership.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70025)

### 24. Find the bug: `Rename` returns without error, but `List` still shows the old name for some users.

```go
type Registry struct {
	users []User        // keeps insertion order for List
	byID  map[int]*User // fast lookup by ID
}

func (r *Registry) Add(u User) {
	r.users = append(r.users, u)
	r.byID[u.ID] = &r.users[len(r.users)-1]
}

func (r *Registry) Rename(id int, name string) {
	r.byID[id].Name = name
}

func (r *Registry) List() []User { return r.users }
```

`Add` stores a pointer into the slice's current backing array, but when `append` runs out of capacity it copies `users` into a new array; older pointers still aim at the old copy, so `Rename` writes into memory that `List` never reads.

[Full answer →](https://irbisa.com/topic/go-collections/#q-70027)
