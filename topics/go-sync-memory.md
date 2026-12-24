# sync, Atomics & the Memory Model interview questions

Mutexes, sync.Once, atomics, happens-before, the race detector. Middle · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-sync-memory/)** · [All Go topics](../README.md#all-topics)

### 1. Which synchronisation primitives does the `sync` package give you, and what is each one for?

`sync` has locks (`Mutex`, `RWMutex`), coordination tools (`WaitGroup`, `Once`, `Cond`) and two special containers (`Map`, `Pool`); `sync/atomic` adds lock-free operations on single values. Channels are the other tool, for handing data from one goroutine to another.

[Full answer →](https://irbisa.com/topic/go-sync-memory/which-synchronisation-primitives-does-the-sync-package-give-you/)

### 2. What is wrong with this `WaitGroup` code, and how does `wg.Go` from Go 1.25 rule the bug out?

```go
func fetchAll(ids []int) []Row {
    var wg sync.WaitGroup
    rows := make([]Row, len(ids))
    for i, id := range ids {
        go func() {
            wg.Add(1)
            defer wg.Done()
            rows[i] = load(id)
        }()
    }
    wg.Wait()
    return rows
}
```

**`wg.Add(1)` runs inside the goroutine, so it can run after `wg.Wait()` has already seen a zero counter.** `fetchAll` then returns `rows` while the goroutines are still writing it: missing results, and a data race that `-race` reports.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70501)

### 3. Why is `defer mu.Unlock()` the default right after `mu.Lock()`, and when should you unlock explicitly instead?

**`defer mu.Unlock()` covers every exit**: the early `return`, the one someone adds next month, a panic in the middle. An explicit `Unlock` covers only the paths that existed when you wrote it.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70502)

### 4. What is the difference between a deadlock, a livelock and starvation?

In a **deadlock** goroutines wait for each other and nothing moves; in a **livelock** they keep running but keep undoing each other's progress; in **starvation** the system moves, but one goroutine rarely or never gets the resource.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70318)

### 5. `Incr` calls `Get` while holding the same mutex. What happens at runtime, and why does Go have no reentrant mutex?

```go
type Cache struct {
    mu sync.Mutex
    m  map[string]int
}
func (c *Cache) Get(k string) int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.m[k]
}

func (c *Cache) Incr(k string) int {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.m[k]++
    return c.Get(k)
}
```

**The goroutine deadlocks on itself: `sync.Mutex` is not reentrant, so the `Lock` inside `Get` waits for an `Unlock` that can only run after it.** If nothing else runs, the runtime stops with `fatal error: all goroutines are asleep - deadlock!`; in a server every caller just hangs.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70319)

### 6. Find the bug: after one client stops reading, the whole chat hub freezes; new `Subscribe` calls hang, and so does every other `Publish`.

```go
type Hub struct {
    mu   sync.Mutex
    subs map[int]chan string
}

func (h *Hub) Subscribe(id int) <-chan string {
    h.mu.Lock()
    defer h.mu.Unlock()
    ch := make(chan string)
    h.subs[id] = ch
    return ch
}

func (h *Hub) Publish(msg string) {
    h.mu.Lock()
    defer h.mu.Unlock()
    for _, ch := range h.subs {
        ch <- msg
    }
}
```

**`Publish` holds `mu` while it does a blocking send on an unbuffered channel, so one subscriber that never reads keeps the mutex forever.**

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70322)

### 7. How do you build a thread-safe lazy singleton in Go, and what does `sync.Once` guarantee that an `if instance == nil` check does not?

**Use `sync.Once`, or since Go 1.21 `sync.OnceValue`: the init function runs exactly once for all callers, and every caller returns only after it has finished.** A plain nil check gives neither guarantee.

[Full answer →](https://irbisa.com/topic/go-sync-memory/how-do-you-build-a-thread-safe-lazy-singleton-in-go/)

### 8. What is the difference between a data race and a race condition, and why can `-race` stay green while a mutex-guarded balance goes negative?

A **data race** is two goroutines touching the same memory at the same time, at least one writing, with no synchronisation; a **race condition** is a logic bug where the result depends on timing. `-race` finds only the first, so code where every access is locked can still be wrong.

[Full answer →](https://irbisa.com/topic/go-sync-memory/what-is-the-difference-between-a-data-race-and-a-race-condition/)

### 9. Why is an unsynchronised `bool` stop flag a bug, even if "at worst a goroutine reads a stale value" and a single byte cannot tear?

A **data race** does not just hand you a stale value: the compiler and the CPU may produce results that no sequence of stale reads can explain.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70506)

### 10. What does `sync/atomic` give you, and when would you use an atomic instead of a `Mutex`?

An atomic makes one read, write or read-modify-write of a single value indivisible and visible to other goroutines, without a lock. Use it for a counter, a flag or swapping one pointer; switch to a `Mutex` as soon as two values, or a check and an update, must change together.

[Full answer →](https://irbisa.com/topic/go-sync-memory/what-does-sync-atomic-give-you/)

### 11. This gauge should keep the highest value seen. Every access is atomic and `-race` is clean, yet the reported maximum is sometimes too low. Why, and what is the fix?

```go
type Gauge struct{ max atomic.Int64 }

func (g *Gauge) Observe(n int64) {
    if g.max.Load() < n {
        g.max.Store(n)
    }
}
```

**Each operation is atomic; the pair is not.** A read-modify-write has to be one step, which means `CompareAndSwap` in a retry loop.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70508)

### 12. What is the difference between `sync.Mutex` and `sync.RWMutex`, and why can switching to `RWMutex` make a read-heavy map slower?

`Mutex` lets one goroutine in at a time; `RWMutex` lets many readers in together and gives writers exclusive access. But every `RLock` and `RUnlock` is an atomic update of one shared reader counter, so for a short read the readers still fight over one cache line and nothing is gained.

[Full answer →](https://irbisa.com/topic/go-sync-memory/what-is-the-difference-between-sync-mutex-and-sync-rwmutex/)

### 13. How does `sync.Mutex` work inside, and what are its normal and starvation modes?

A `Mutex` is two fields: a `state` word (locked, woken and starving bits plus a waiter count) and a semaphore. `Lock` first tries one compare-and-swap from 0 to locked; only if that fails does it spin briefly and then park the goroutine on the semaphore queue.

[Full answer →](https://irbisa.com/topic/go-sync-memory/how-does-sync-mutex-work-inside/)

### 14. What is `sync.Map`, and when is it better or worse than a plain `map` behind a `Mutex`?

`sync.Map` is a concurrent map tuned for the two cases its documentation names: keys written once and read many times, like a cache that only grows, and goroutines working on disjoint sets of keys. For everything else the docs recommend a plain `map` with your own lock.

[Full answer →](https://irbisa.com/topic/go-sync-memory/what-is-sync-map-and-when-is-it-better-or-worse-than-a-plain-map-behind-a-mutex/)

### 15. How does the race detector work, and what can it not find?

`-race` instruments every memory access at compile time and, at run time, tracks which accesses are ordered by locks, channels and atomics. Two accesses to the same address, at least one a write, with no ordering between them are reported as `WARNING: DATA RACE` with both stacks.

[Full answer →](https://irbisa.com/topic/go-sync-memory/how-does-the-race-detector-work/)

### 16. How does `sync.Cond` work, and why do most Go codebases use a channel instead?

A `Cond` lets goroutines sleep until locked state changes: `Wait` atomically unlocks `L` and parks, `Signal` wakes one waiter, `Broadcast` wakes all, and `Wait` re-locks before it returns. A channel does the same job and also works inside `select`, which a `Cond` cannot.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70512)

### 17. Find the bug: a health checker that ranges over `Snapshot()` sometimes crashes with `concurrent map iteration and map write`.

```go
type Registry struct {
    mu    sync.RWMutex
    peers map[string]Peer
}

func (r *Registry) Add(p Peer) {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.peers[p.ID] = p
}

func (r *Registry) Snapshot() map[string]Peer {
    r.mu.RLock()
    defer r.mu.RUnlock()
    return r.peers
}
```

**`Snapshot` returns the registry's own map, not a copy, so the read lock protects only the `return` statement.** The caller ranges over the map with no lock held while `Add` writes to it, and the runtime aborts with `concurrent map iteration and map write`.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70323)

### 18. How does `sync.Pool` reduce allocations, and when does it hurt instead of helping?

`Pool` keeps per-processor free lists of objects you return with `Put`, so the next `Get` reuses one instead of allocating; that cuts GC pressure from short-lived objects such as encode buffers. It is not a cache: the GC drops its contents within two cycles, and it can keep oversized objects alive.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70511)

### 19. What does happens-before mean in the Go memory model, and which operations create it?

Happens-before is the ordering the memory model guarantees: if write w happens before read r, r sees w or a later write. Inside one goroutine program order provides it; between goroutines only channels, locks, `Once`, `WaitGroup` and atomics do.

[Full answer →](https://irbisa.com/topic/go-sync-memory/what-does-happens-before-mean-in-the-go-memory-model/)

### 20. Why is double-checked locking on a plain pointer broken in Go, and how do you hot-swap a config that every request reads?

**The outer `cfg == nil` check is an unsynchronised read of a pointer another goroutine writes, which is a data race that can expose a half-built struct. Publish the config through `atomic.Pointer[Config]`: build a fresh value, `Store` it, readers `Load`.**

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70514)

### 21. Calls to `transfer(a, b)` and `transfer(b, a)` hang forever while the rest of the server keeps working. What is the bug, and how do you make it impossible?

**A lock-order inversion: `transfer(x, y)` locks x then y while `transfer(y, x)` locks y then x, so each waits for the lock the other holds.** The fix is one fixed order that every acquisition path obeys.

[Full answer →](https://irbisa.com/topic/go-sync-memory/calls-to-transfer-a-b-and-transfer-b-a-hang-forever-while-the-rest/)

### 22. Per-shard counters in a `[]struct{ n atomic.Int64 }` get slower per operation as cores are added, though no two goroutines touch the same element. Why?

**False sharing: neighbouring counters sit inside one cache line, and CPU caches stay coherent per line, not per variable.** A write to one element invalidates the whole line in every other core's cache, its neighbours included.

[Full answer →](https://irbisa.com/topic/go-sync-memory/#q-70516)
