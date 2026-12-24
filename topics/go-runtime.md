# Runtime, Scheduler & GC interview questions

G-M-P, preemption, escape analysis, GOGC, GOMEMLIMIT, pprof. Senior · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-runtime/)** · [All Go topics](../README.md#all-topics)

### 1. Who frees memory in Go, and can a Go program still leak?

The garbage collector frees memory: Go has no `free` and no manual deallocation (the builtin `delete` only removes a map key), and the compiler decides whether a value lives on the stack or the heap. A Go program still leaks whenever it keeps something reachable that it no longer needs.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71117)

### 2. How does the Go scheduler work: what are G, M and P, and why does `P` exist?

The runtime runs many goroutines (**G**) on a few OS threads (**M**). A thread may run Go code only while it holds a **P**, one of `GOMAXPROCS` scheduling slots, each with its own run queue, so `P` caps parallelism and keeps scheduling mostly lock-free.

[Full answer →](https://irbisa.com/topic/go-runtime/how-does-the-go-scheduler-work/)

### 3. With `GOMAXPROCS(1)` this program hung forever on Go 1.13 and prints `done` today. Is the Go scheduler cooperative or preemptive, and what changed?

```go
func main() {
	runtime.GOMAXPROCS(1)

	go func() {
		for {
			// no function calls, no allocations
		}
	}()

	time.Sleep(10 * time.Millisecond)
	fmt.Println("done")
}
```

It has been preemptive since Go 1.14. Before that a goroutine could be stopped only at a function call, so this loop kept the only `P` forever and `main` never woke up; now the runtime interrupts the loop with a signal and `main` prints `done`.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71307)

### 4. What does `sysmon` do in the Go runtime, and why does it run without a `P`?

`sysmon` is a runtime thread that loops without a `P` and watches the scheduler from outside: it takes `P`s away from threads stuck in system calls, preempts goroutines that ran too long, and keeps the network poller and the GC moving.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71118)

### 5. This recursion has no base case. What does the program print, how large did the goroutine's stack get, and why does `recover` not catch it?

```go
func depth(n int) int {
	return depth(n+1) + 1
}

func main() {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("recovered:", r)
		}
	}()
	fmt.Println(depth(0))
}
```

It prints `runtime: goroutine stack exceeds 1000000000-byte limit` and `fatal error: stack overflow`, then exits with status 2. The stack kept doubling up to 512 MiB; the next doubling, 1 GiB, would pass the 1 GB limit, and a fatal error is not a panic, so deferred functions never run.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71119)

### 6. What does `GOMAXPROCS` control, and how does a container CPU limit interact with it before and after Go 1.25?

`GOMAXPROCS` is the number of `P`s: how many threads may run Go code at the same time. Up to Go 1.24 it defaulted to the machine's CPU count and ignored the container's CPU limit; since Go 1.25 the default respects the cgroup limit on Linux.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71302)

### 7. How do you find the function that burns CPU in a Go service with `pprof`: enabling it, taking a profile, reading `top` and the flame graph, and what does it cost?

Import `net/http/pprof` on a private port, take `go tool pprof -http=:8081 'http://127.0.0.1:6060/debug/pprof/profile?seconds=30'` under real load, and read `top` and the flame graph by cumulative time.

[Full answer →](https://irbisa.com/topic/go-runtime/how-do-you-find-the-function-that-burns-cpu-in-a-go-service-with-pprof/)

### 8. What is escape analysis? Which of these functions put a value on the heap, and how do you check?

```go
type Point struct{ X, Y int }

var global *Point

func local() int {
	p := &Point{1, 2}
	return p.X
}

func returned() *Point {
	p := Point{1, 2}
	return &p
}

func stored()       { global = &Point{3, 4} }
func printed(n int) { fmt.Println(n) }
```

Escape analysis is the compiler deciding, for each value, whether it can outlive the function that creates it: if not, it stays on the stack and costs nothing to free; if it can, it goes to the heap. Here only `local` stays on the stack.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71308)

### 9. How does Go's garbage collector work: tri-colour marking, the write barrier, and when does the world stop?

Go uses a **concurrent, non-moving, tri-colour mark-and-sweep** collector: it marks reachable objects while your goroutines keep running, stops the world only twice per cycle, usually for well under a millisecond, and sweeps lazily as memory is reused.

[Full answer →](https://irbisa.com/topic/go-runtime/how-does-gos-garbage-collector-work/)

### 10. What does `GOGC` control, why does a service with a 100 MB live heap use about 200 MB, and what happens when you raise it?

`GOGC` sets how far the heap may grow past the live data before the next cycle: the goal is roughly `live heap + (live heap + stacks + globals) × GOGC/100`. With the default 100, 100 MB of live data means the next cycle starts near 200 MB.

[Full answer →](https://irbisa.com/topic/go-runtime/what-does-gogc-control-why-does-a-service-with-a-100-mb-live-heap-use-about-200/)

### 11. What do `GODEBUG=gctrace=1` and `schedtrace=1000` print, and how do you read a `gctrace` line?

`gctrace=1` prints one line per GC cycle to stderr (pause and mark times, heap sizes and GC's share of CPU); `schedtrace=1000` prints the scheduler's state every second. Together they tell a GC problem from a scheduling problem with no profiler at all.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71312)

### 12. Find the bug: the service keeps only a 256-byte preview per upload, yet the live heap grows by megabytes with every file.

```go
var mu sync.Mutex
var previews = map[string][]byte{} // first bytes, shown in the file list

func saveUpload(id string, r io.Reader) error {
	data, err := io.ReadAll(r) // uploads are 1–20 MB
	if err != nil {
		return err
	}
	if err := store(id, data); err != nil {
		return err
	}
	mu.Lock()
	previews[id] = data[:min(len(data), 256)]
	mu.Unlock()
	return nil
}
```

`data[:256]` is only a new header over the multi-megabyte array `io.ReadAll` returned, so each 256-byte preview keeps the whole upload reachable: the map grows by the size of every file, not by 256 bytes.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71125)

### 13. What happens to the OS thread when a goroutine blocks on a channel, on a socket read, and on a file read or a `cgo` call?

Only the last two hold a thread. A goroutine waiting on a channel or a socket is parked and its thread runs other goroutines; a blocking system call or `cgo` call keeps its thread for the whole wait, and the runtime hands that thread's `P` to another thread.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71306)

### 14. How does the Go compiler decide what to inline, and why can inlining change whether a value escapes to the heap?

The compiler inlines a function whose body costs at most 80 nodes of its syntax tree. The gain is not only a saved call: the inlined body is analysed again inside the caller, so a pointer that escapes from a small constructor can stay on the caller's stack.

[Full answer →](https://irbisa.com/topic/go-runtime/how-does-the-go-compiler-decide-what-to-inline/)

### 15. How does the Go memory allocator work (size classes, `mcache`, `mcentral`, `mheap`), and how does it limit fragmentation without moving objects?

Go's allocator, modelled on TCMalloc, rounds each small object up to one of about 68 **size classes** and serves it from a per-`P` cache without a lock. Only when that cache runs dry does it touch shared structures, and objects over 32 KB come straight from the page heap.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71122)

### 16. A service spends a third of its CPU in `runtime.mallocgc` and the GC workers. How do you cut allocations on the hot path, and how do you prove each fix?

GC cost follows the **allocation rate**, not the heap size, so the fix is fewer allocations: find the top sites with `-alloc_space`, change them, and prove each change with `allocs/op` before and after.

[Full answer →](https://irbisa.com/topic/go-runtime/a-service-spends-a-third-of-its-cpu-in-runtime-mallocgc-and-the-gc-workers/)

### 17. Find the bug: under load, some API responses contain another request's JSON.

```go
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}

func encode(v any) ([]byte, error) {
	buf := bufPool.Get().(*bytes.Buffer)
	buf.Reset()
	defer bufPool.Put(buf)

	if err := json.NewEncoder(buf).Encode(v); err != nil {
		return nil, err
	}
	return buf.Bytes(), nil
}
```

`buf.Bytes()` returns a view of the pooled buffer's own memory, and the deferred `Put` gives that buffer to the next caller while this one still holds the view. Another request's `Reset` and `Encode` overwrite the bytes, so a response carries someone else's JSON.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71126)

### 18. The heap profile is flat at 300 MB, yet the container's RSS stays at 1.4 GB and `runtime.GC()` does not move it. Where is the memory?

**RSS is not the heap.** It also counts goroutine stacks, runtime metadata and free heap pages the allocator kept instead of returning to the OS, while the heap profile shows only sampled live objects as of the last GC.

[Full answer →](https://irbisa.com/topic/go-runtime/the-heap-profile-is-flat-at-300-mb-yet-the-containers-rss-stays-at-1-4-gb/)

### 19. How do you find a memory leak in a Go service, and when do you read `inuse_space` rather than `alloc_space` in a heap profile?

Confirm the live heap keeps growing across GC cycles, then diff two **`inuse_space`** heap profiles taken minutes apart: what grew is the leak. **`alloc_space`** counts everything allocated since start; it explains GC CPU, not leaks.

[Full answer →](https://irbisa.com/topic/go-runtime/how-do-you-find-a-memory-leak-in-a-go-service/)

### 20. A 2 GiB pod with a ~700 MB live heap is OOM-killed during traffic spikes, and an old runbook suggests a 1 GiB ballast. What do you set instead, and what does it count?

Set **`GOMEMLIMIT`** a little below the container limit (about 1.8 GiB for a 2 GiB pod) and keep `GOGC=100`. It is a soft ceiling: as Go's total memory approaches it, the runtime collects more often instead of letting the heap grow into the OOM killer.

[Full answer →](https://irbisa.com/topic/go-runtime/a-2-gib-pod-with-a-700-mb-live-heap-is-oom-killed-during-traffic-spikes/)

### 21. Under load, throughput collapses and `gctrace` shows back-to-back cycles with assist time larger than background marking. What is GC mark assist, and how do you fix it?

**Mark assist** makes a goroutine that allocates while marking is in progress do a share of the marking before its allocation returns. When the allocation rate outruns the background workers, request handlers spend their time marking instead of serving: throughput falls and latency explodes.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71314)

### 22. An architect rejects Go for a 40 GB in-memory cache because "the GC has to walk 40 GB with the world stopped". What is actually stopped, and what does grow with the heap?

Nothing walks the heap with the world stopped: marking is concurrent, and the two pauses per cycle do a small fixed amount of work, usually well under a millisecond. What grows with the heap is the **marking work**, which is GC CPU, and the **headroom** `GOGC` asks for.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71313)

### 23. What changed in the garbage collector in Go 1.26 with Green Tea, and what should a team check when upgrading?

Go 1.26 made **Green Tea** the default marking algorithm: instead of chasing small objects one by one across the heap, it queues whole spans (8 KB pages) and scans the marked objects on each page together. The knobs are unchanged; GC CPU typically drops 10–40% on allocation-heavy programs.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71123)

### 24. p99 is 800 ms but the CPU profile explains almost none of it. Which profiles show what requests were waiting for, and when do you need `go tool trace`?

A CPU profile samples only goroutines that are **running**, so waiting never shows up in it. Waiting is in the **block** and **mutex** profiles, both off by default, and in the goroutine profile; time spent ready but not scheduled appears only in an execution trace.

[Full answer →](https://irbisa.com/topic/go-runtime/#q-71311)

### 25. What does a `cgo` call cost the scheduler, and why must C never keep a Go pointer, let alone a `uintptr`, after the call returns?

A `cgo` call holds its OS thread for its whole duration and costs tens of nanoseconds, against about one for a Go call. The GC cannot see what C keeps, so Go memory C holds on to can be freed or reused, and a value on a goroutine stack moves when the stack grows.

[Full answer →](https://irbisa.com/topic/go-runtime/what-does-a-cgo-call-cost-the-scheduler/)
