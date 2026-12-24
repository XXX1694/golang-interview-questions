# Go Interview Questions and Answers

[Русская версия](README.ru.md)

551 Go (Golang) backend interview questions across 26 topics, from junior to senior, each with a short answer. Every question links to its full answer and code on **[irbisa.com](https://irbisa.com/go/)**, where you can also practice them with spaced repetition, timed mock interviews and a 5-minute diagnostic that finds your weak topics.

**By level:** [Junior Go](https://irbisa.com/go/junior/) · [Middle Go](https://irbisa.com/go/middle/) · [Senior Go](https://irbisa.com/go/senior/)

## Contents

- [Most asked questions](#most-asked-questions)
- [All topics](#all-topics)
- [Practice](#practice)

## Most asked questions

The Go questions that come up most often in real interviews.

### 1. What is Go, why was it created, and what are its main strengths and weaknesses?

Go is a statically typed, compiled language with garbage collection, created at Google in 2007 by Robert Griesemer, Rob Pike and Ken Thompson to build large networked servers with fast builds and simple, readable code.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-go-why-was-it-created/) · [Go Basics](topics/go-basics.md)

### 2. What is a package in Go, how do you import one, and what makes a name exported?

A package is all the `.go` files in one directory that share the same `package` clause. You import it by its path (the module path from `go.mod` plus the directory) and only names that start with an **uppercase letter** are visible outside it.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-a-package-in-go-how-do-you-import-one/) · [Go Basics](topics/go-basics.md)

### 3. How are arguments passed to functions in Go, and when should you pass a pointer instead of a value?

Go always passes by value: the function gets a copy of each argument. To let a function change the caller's variable, or to avoid copying a large struct, pass a pointer; the pointer itself is copied, but both copies point at the same data.

[Full answer →](https://irbisa.com/topic/go-basics/how-are-arguments-passed-to-functions-in-go/) · [Go Basics](topics/go-basics.md)

### 4. How does `defer` work: when do deferred calls run, in what order, and when are their arguments evaluated?

`defer` schedules a call to run when the surrounding function returns, whether by `return` or while a panic unwinds. Deferred calls run in last-in, first-out order, and their arguments are evaluated immediately, at the `defer` statement.

[Full answer →](https://irbisa.com/topic/go-basics/how-does-defer-work/) · [Go Basics](topics/go-basics.md)

### 5. How does Go do OOP without classes: what does it use for encapsulation, inheritance and polymorphism?

Go has no classes and no inheritance. Methods attach to any named type, encapsulation works per package through capitalised names, reuse comes from composition and embedding, and polymorphism comes from interfaces.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/how-does-go-do-oop-without-classes/) · [Structs, Methods & Interfaces](topics/go-structs-interfaces.md)

### 6. What is an interface in Go, and how does implicit satisfaction differ from `implements` in Java?

An interface is a set of method signatures, and any type that has those methods satisfies it automatically; there is no `implements` declaration. The type and the interface need not know about each other, so you can write an interface for a type you do not own.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/what-is-an-interface-in-go/) · [Structs, Methods & Interfaces](topics/go-structs-interfaces.md)

### 7. What is the difference between a type assertion `v.(T)` and a type switch, and what happens when an assertion fails with and without `ok`?

A type assertion checks for one type: `s := v.(string)` panics if the value inside is not a `string`, while `s, ok := v.(string)` gives the zero value and `false`. A type switch tests several types in one statement and binds the value with the matching type in each case.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/what-is-the-difference-between-a-type-assertion-v-t-and-a-type-switch/) · [Structs, Methods & Interfaces](topics/go-structs-interfaces.md)

### 8. What is the difference between an array and a slice in Go, and what does a slice header contain?

An **array is a fixed-size value whose length is part of its type**, so assigning or passing it copies every element; a **slice is a small header** (pointer to an array, `len` and `cap`) that views part of an array it shares with others.

[Full answer →](https://irbisa.com/topic/go-collections/what-is-the-difference-between-an-array-and-a-slice-in-go/) · [Slices, Maps & Strings](topics/go-collections.md)

### 9. How does error handling work in Go: what is the `error` type, and why does Go return errors instead of throwing exceptions?

A function that can fail returns an `error` as its last result, and the caller checks `if err != nil` right there; `error` is a built-in interface with a single method, `Error() string`.

[Full answer →](https://irbisa.com/topic/go-errors/how-does-error-handling-work-in-go/) · [Errors & Panics](topics/go-errors.md)

### 10. How do `panic` and `recover` work, and where must `recover` be called for it to catch a panic?

`panic` stops normal execution and unwinds the current goroutine, running its deferred calls on the way. `recover` stops the unwinding, but only when called directly by a deferred function of the panicking goroutine; anywhere else it returns `nil`.

[Full answer →](https://irbisa.com/topic/go-errors/how-do-panic-and-recover-work/) · [Errors & Panics](topics/go-errors.md)

### 11. When is it acceptable to `panic` instead of returning an error, and what is the `Must` convention?

Panic for programmer errors (states that mean the program itself is wrong) and return an `error` for everything that can fail at run time. A `MustX` helper is the sanctioned exception: a panicking twin of `X` for inputs fixed in the source.

[Full answer →](https://irbisa.com/topic/go-errors/when-is-it-acceptable-to-panic-instead-of-returning-an-error/) · [Errors & Panics](topics/go-errors.md)

### 12. Tell me about your backend experience with Go and the systems you run today.

Describe the **services you own now** (what they do, their traffic, whether you are on call for them), then how you came to Go, then why this team is your next step.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/tell-me-about-your-backend-experience-with-go-and-the-systems-you-run-today/) · [Behavioral Interview](topics/go-behavioral-interview.md)

### 13. Why are you looking to move on, and what draws you to our backend team?

Offer one **reason that points forward** and tie it to two specific things you learned about this company's systems or engineering culture.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/why-are-you-looking-to-move-on/) · [Behavioral Interview](topics/go-behavioral-interview.md)

### 14. Which backend system you built makes you proudest, and which design decisions in it were yours?

Pick a system where **correctness or scale was the hard part**, state the business problem, then walk through your design choices and the outcome in numbers.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/which-backend-system-you-built-makes-you-proudest/) · [Behavioral Interview](topics/go-behavioral-interview.md)

### 15. What are your compensation expectations for this backend role?

Give a **range grounded in market data** for Go engineers at your level, make the basis explicit (pre-tax or take-home, and the period), and leave room for the rest of the package.

[Full answer →](https://irbisa.com/topic/go-behavioral-interview/what-are-your-compensation-expectations-for-this-backend-role/) · [Behavioral Interview](topics/go-behavioral-interview.md)

### 16. What is a goroutine, and how does it differ from an OS thread?

A goroutine is a function running concurrently under the Go runtime's own scheduler: it starts with a small stack that grows on demand, and the runtime multiplexes many goroutines onto a few OS threads, so starting one is cheap and needs no system call.

[Full answer →](https://irbisa.com/topic/go-concurrency/what-is-a-goroutine/) · [Goroutines & Channels](topics/go-concurrency.md)

### 17. What is the difference between buffered and unbuffered channels, and when does a send or a receive block on each?

An unbuffered channel (`make(chan T)`) is a handoff: a send blocks until another goroutine receives, and a receive until someone sends. A buffered one (`make(chan T, n)`) blocks a send only when its `n` slots are full and a receive only when it is empty.

[Full answer →](https://irbisa.com/topic/go-concurrency/what-is-the-difference-between-buffered-and-unbuffered-channels/) · [Goroutines & Channels](topics/go-concurrency.md)

### 18. How does `select` work: what happens when several cases are ready, what is `default` for, and how do you add a timeout?

`select` waits until one of its channel operations can proceed and runs that case, choosing at random if several are ready; `default` makes it non-blocking, and a timeout is just one more `case <-time.After(d)` or `case <-ctx.Done()`.

[Full answer →](https://irbisa.com/topic/go-concurrency/how-does-select-work/) · [Goroutines & Channels](topics/go-concurrency.md)

### 19. Which synchronisation primitives does the `sync` package give you, and what is each one for?

`sync` has locks (`Mutex`, `RWMutex`), coordination tools (`WaitGroup`, `Once`, `Cond`) and two special containers (`Map`, `Pool`); `sync/atomic` adds lock-free operations on single values. Channels are the other tool, for handing data from one goroutine to another.

[Full answer →](https://irbisa.com/topic/go-sync-memory/which-synchronisation-primitives-does-the-sync-package-give-you/) · [sync, Atomics & the Memory Model](topics/go-sync-memory.md)

### 20. What is the difference between a data race and a race condition, and why can `-race` stay green while a mutex-guarded balance goes negative?

A **data race** is two goroutines touching the same memory at the same time, at least one writing, with no synchronisation; a **race condition** is a logic bug where the result depends on timing. `-race` finds only the first, so code where every access is locked can still be wrong.

[Full answer →](https://irbisa.com/topic/go-sync-memory/what-is-the-difference-between-a-data-race-and-a-race-condition/) · [sync, Atomics & the Memory Model](topics/go-sync-memory.md)

### 21. What is `context.Context` in Go, what is it used for, and which constructors does the `context` package provide?

A `context.Context` carries a cancellation signal, an optional deadline and request-scoped values across API boundaries and goroutines, so the whole call tree of one request can be stopped together.

[Full answer →](https://irbisa.com/topic/go-context/what-is-context-context-in-go-what-is-it-used-for/) · [Context & Cancellation](topics/go-context.md)

### 22. What is the difference between `context.Background()` and `context.TODO()`?

At runtime there is none: both return an empty context that is never cancelled, has no deadline and holds no values. The difference is intent. `Background()` is a deliberate root, `TODO()` marks a spot where a real context should arrive later.

[Full answer →](https://irbisa.com/topic/go-context/what-is-the-difference-between-context-background-and-context-todo/) · [Context & Cancellation](topics/go-context.md)

### 23. What do generics give you over `any` (`interface{}`), and when is `any` still the right choice?

Generics let one piece of code work over many types while the compiler still checks them: a `Stack[int]` accepts only `int`, needs no type assertions and stores values inline, while a `[]any` accepts anything and checks nothing until run time.

[Full answer →](https://irbisa.com/topic/go-generics/what-do-generics-give-you-over-any-interface/) · [Generics & Type Parameters](topics/go-generics.md)

### 24. How does the Go scheduler work: what are G, M and P, and why does `P` exist?

The runtime runs many goroutines (**G**) on a few OS threads (**M**). A thread may run Go code only while it holds a **P**, one of `GOMAXPROCS` scheduling slots, each with its own run queue, so `P` caps parallelism and keeps scheduling mostly lock-free.

[Full answer →](https://irbisa.com/topic/go-runtime/how-does-the-go-scheduler-work/) · [Runtime, Scheduler & GC](topics/go-runtime.md)

### 25. How do you find the function that burns CPU in a Go service with `pprof`: enabling it, taking a profile, reading `top` and the flame graph, and what does it cost?

Import `net/http/pprof` on a private port, take `go tool pprof -http=:8081 'http://127.0.0.1:6060/debug/pprof/profile?seconds=30'` under real load, and read `top` and the flame graph by cumulative time.

[Full answer →](https://irbisa.com/topic/go-runtime/how-do-you-find-the-function-that-burns-cpu-in-a-go-service-with-pprof/) · [Runtime, Scheduler & GC](topics/go-runtime.md)

### 26. How does Go's garbage collector work: tri-colour marking, the write barrier, and when does the world stop?

Go uses a **concurrent, non-moving, tri-colour mark-and-sweep** collector: it marks reachable objects while your goroutines keep running, stops the world only twice per cycle, usually for well under a millisecond, and sweeps lazily as memory is reused.

[Full answer →](https://irbisa.com/topic/go-runtime/how-does-gos-garbage-collector-work/) · [Runtime, Scheduler & GC](topics/go-runtime.md)

### 27. What is the difference between `go run`, `go build` and `go install`?

All three compile the same way and differ only in where the binary goes: `go run` builds it in a temporary directory, runs it and throws it away; `go build` writes it to the current directory (or to `-o`); `go install` puts it in `$GOBIN`, by default `~/go/bin`.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-the-difference-between-go-run-go-build-and-go-install/) · [Go Basics](topics/go-basics.md)

### 28. What are the ways to declare a variable in Go, and where can you use `:=`?

`var` declares a variable anywhere, with a type, an initial value or both; the short form `:=` declares and infers the type in one step but works **only inside a function body**. At package level every declaration starts with a keyword: `var`, `const`, `type` or `func`.

[Full answer →](https://irbisa.com/topic/go-basics/what-are-the-ways-to-declare-a-variable-in-go/) · [Go Basics](topics/go-basics.md)

### 29. What is a zero value in Go, and what is it for numbers, strings, pointers, slices, maps, channels and structs?

A zero value is what a variable holds when it is declared without an initialiser: `0` for numbers, `false` for `bool`, `""` for strings, `nil` for pointers, slices, maps, channels, functions and interfaces. Structs and arrays get the zero value of every field or element.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-a-zero-value-in-go/) · [Go Basics](topics/go-basics.md)

### 30. What are constants and `iota` in Go, and how do you write an enum?

A constant is a value fixed at compile time (a number, string, boolean or rune) declared with `const`. `iota` is a counter inside a `const` block that starts at 0 and grows by one per line, so a Go enum is a named type plus a block of `iota` constants.

[Full answer →](https://irbisa.com/topic/go-basics/what-are-constants-and-iota-in-go/) · [Go Basics](topics/go-basics.md)

## All topics

| Topic | Level | Questions |
|---|---|---:|
| [Go Basics](topics/go-basics.md) | Junior | 25 |
| [Structs, Methods & Interfaces](topics/go-structs-interfaces.md) | Junior | 24 |
| [Slices, Maps & Strings](topics/go-collections.md) | Junior | 24 |
| [Errors & Panics](topics/go-errors.md) | Junior | 21 |
| [Git & Team Workflow](topics/go-git-workflow.md) | Junior | 18 |
| [Behavioral Interview](topics/go-behavioral-interview.md) | Junior | 17 |
| [Goroutines & Channels](topics/go-concurrency.md) | Middle | 25 |
| [sync, Atomics & the Memory Model](topics/go-sync-memory.md) | Middle | 22 |
| [Context & Cancellation](topics/go-context.md) | Middle | 21 |
| [Generics & Type Parameters](topics/go-generics.md) | Middle | 19 |
| [Standard Library in Practice](topics/go-stdlib.md) | Middle | 23 |
| [Testing & Benchmarks](topics/go-testing.md) | Middle | 25 |
| [HTTP Services & REST APIs](topics/go-http-services.md) | Middle | 23 |
| [Databases & SQL in Go](topics/go-databases.md) | Middle | 25 |
| [Modules, Build & Tooling](topics/go-modules-tooling.md) | Middle | 23 |
| [Go in Production](topics/go-production.md) | Middle | 17 |
| [Architecture & Patterns in Go](topics/go-architecture.md) | Middle | 17 |
| [Message Brokers: Kafka & RabbitMQ](topics/go-message-brokers.md) | Middle | 19 |
| [Redis & Caching](topics/go-redis.md) | Middle | 17 |
| [Networking & Security for Backend](topics/go-networking-security.md) | Middle | 19 |
| [Live Coding Round in Go](topics/go-coding-round.md) | Middle | 18 |
| [Docker & Containers](topics/go-docker.md) | Middle | 18 |
| [Runtime, Scheduler & GC](topics/go-runtime.md) | Senior | 25 |
| [gRPC & Microservices](topics/go-microservices.md) | Senior | 20 |
| [Observability & Production Ops](topics/go-observability.md) | Senior | 24 |
| [Backend System Design](topics/go-system-design.md) | Senior | 22 |

## Practice

Reading answers is not the same as giving one. On [irbisa.com](https://irbisa.com/go/) you answer first, then check yourself against the answer; the questions you miss come back until they stick.

---

Questions and answers are written and kept up to date at [irbisa.com](https://irbisa.com/). This list is generated from the same source.
