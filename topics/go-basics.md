# Go Basics interview questions

Syntax, zero values, constants and iota, control flow, defer and closures. Junior · 25 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-basics/)** · [All Go topics](../README.md#all-topics)

### 1. What is Go, why was it created, and what are its main strengths and weaknesses?

Go is a statically typed, compiled language with garbage collection, created at Google in 2007 by Robert Griesemer, Rob Pike and Ken Thompson to build large networked servers with fast builds and simple, readable code.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-go-why-was-it-created/)

### 2. Which familiar features does Go leave out on purpose (ternary operator, `while`, inheritance, exceptions, overloading) and what does it use instead?

Go leaves out features that add a second way to write the same thing or hide control flow, and each has one plain replacement. That is also the honest answer to "is Go object-oriented": it has types with methods and interfaces, but no classes and no inheritance.

[Full answer →](https://irbisa.com/topic/go-basics/#q-69805)

### 3. What is a package in Go, how do you import one, and what makes a name exported?

A package is all the `.go` files in one directory that share the same `package` clause. You import it by its path (the module path from `go.mod` plus the directory) and only names that start with an **uppercase letter** are visible outside it.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-a-package-in-go-how-do-you-import-one/)

### 4. What is the difference between `go run`, `go build` and `go install`?

All three compile the same way and differ only in where the binary goes: `go run` builds it in a temporary directory, runs it and throws it away; `go build` writes it to the current directory (or to `-o`); `go install` puts it in `$GOBIN`, by default `~/go/bin`.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-the-difference-between-go-run-go-build-and-go-install/)

### 5. What are the ways to declare a variable in Go, and where can you use `:=`?

`var` declares a variable anywhere, with a type, an initial value or both; the short form `:=` declares and infers the type in one step but works **only inside a function body**. At package level every declaration starts with a keyword: `var`, `const`, `type` or `func`.

[Full answer →](https://irbisa.com/topic/go-basics/what-are-the-ways-to-declare-a-variable-in-go/)

### 6. What is a zero value in Go, and what is it for numbers, strings, pointers, slices, maps, channels and structs?

A zero value is what a variable holds when it is declared without an initialiser: `0` for numbers, `false` for `bool`, `""` for strings, `nil` for pointers, slices, maps, channels, functions and interfaces. Structs and arrays get the zero value of every field or element.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-a-zero-value-in-go/)

### 7. What are constants and `iota` in Go, and how do you write an enum?

A constant is a value fixed at compile time (a number, string, boolean or rune) declared with `const`. `iota` is a counter inside a `const` block that starts at 0 and grows by one per line, so a Go enum is a named type plus a block of `iota` constants.

[Full answer →](https://irbisa.com/topic/go-basics/what-are-constants-and-iota-in-go/)

### 8. What size is `int` in Go, and what happens on integer overflow and on division by zero?

`int` and `uint` are 64 bits on 64-bit platforms and 32 bits on 32-bit ones. Integer overflow silently wraps around at run time, integer division by zero panics, and floating-point division by zero gives `+Inf`, `-Inf` or `NaN`.

[Full answer →](https://irbisa.com/topic/go-basics/what-size-is-int-in-go/)

### 9. How does type conversion work in Go, and why is there no implicit conversion between numeric types?

Every conversion is written out as `T(x)`: Go never converts between numeric types for you, not even `int` to `int64`, because silent conversions are a classic source of overflow and precision bugs. Mixing types is a compile error such as `mismatched types int64 and int`.

[Full answer →](https://irbisa.com/topic/go-basics/how-does-type-conversion-work-in-go/)

### 10. What forms does the `for` loop take in Go, and what can `range` iterate over?

`for` is Go's only loop keyword, in three shapes: the three-clause `for i := 0; i < n; i++`, the condition-only `for cond {}` that plays the role of `while`, and the bare `for {}` that runs until `break` or `return`. `for ... range` iterates over values.

[Full answer →](https://irbisa.com/topic/go-basics/what-forms-does-the-for-loop-take-in-go/)

### 11. What does this loop print, and how do you make the `break` stop the loop?

```go
jobs := []string{"a", "stop", "b"}
for _, j := range jobs {
	switch j {
	case "stop":
		fmt.Println("stopping")
		break
	default:
		fmt.Println("run", j)
	}
}
```

It prints `run a`, `stopping`, `run b`. `break` leaves the innermost `for`, `switch` or `select`, so here it only leaves the `switch`, and the loop moves on to `"b"`.

[Full answer →](https://irbisa.com/topic/go-basics/#q-70009)

### 12. How do multiple return values work in Go, and what is the blank identifier `_` used for?

A function can return several values, and by convention the last one is an `error`. The blank identifier `_` is a write-only placeholder: it takes a value you are forced to receive but do not need.

[Full answer →](https://irbisa.com/topic/go-basics/how-do-multiple-return-values-work-in-go/)

### 13. What is a variadic function, and how do you pass a slice to one?

A variadic function takes any number of arguments of one type through its last parameter, as in `func sum(xs ...int) int`; inside the function `xs` is a plain `[]int`. To pass an existing slice, spread it: `sum(nums...)`.

[Full answer →](https://irbisa.com/topic/go-basics/#q-70011)

### 14. How are arguments passed to functions in Go, and when should you pass a pointer instead of a value?

Go always passes by value: the function gets a copy of each argument. To let a function change the caller's variable, or to avoid copying a large struct, pass a pointer; the pointer itself is copied, but both copies point at the same data.

[Full answer →](https://irbisa.com/topic/go-basics/how-are-arguments-passed-to-functions-in-go/)

### 15. What is the difference between `make` and `new`?

`new(T)` works for any type: it allocates a zeroed `T` and returns a `*T`. `make` works only for slices, maps and channels: it initialises their internal structure and returns the value itself, not a pointer.

[Full answer →](https://irbisa.com/topic/go-basics/#q-69804)

### 16. How does `defer` work: when do deferred calls run, in what order, and when are their arguments evaluated?

`defer` schedules a call to run when the surrounding function returns, whether by `return` or while a panic unwinds. Deferred calls run in last-in, first-out order, and their arguments are evaluated immediately, at the `defer` statement.

[Full answer →](https://irbisa.com/topic/go-basics/how-does-defer-work/)

### 17. What is the difference between `fmt.Println`, `fmt.Printf` and `fmt.Sprintf`, and what do `%v`, `%+v`, `%#v`, `%T` and `%q` print?

`fmt.Println` prints its arguments separated by spaces and adds a newline; `fmt.Printf` formats them with a template of verbs; `fmt.Sprintf` formats the same way but returns the string instead of printing it. `Fprintf` writes to any `io.Writer`, and `Errorf` builds an error.

[Full answer →](https://irbisa.com/topic/go-basics/#q-70006)

### 18. This helper tries several URLs and logs every failed one, yet returns `nil` when all of them fail. Why, and why is there no compiler warning?

```go
func fetch(urls []string) error {
	var err error
	for _, u := range urls {
		if resp, err := http.Get(u); err != nil {
			log.Printf("attempt %s: %v", u, err)
		} else {
			resp.Body.Close()
			return nil
		}
	}
	return err
}
```

The `:=` in the `if` header declares a **new** `resp` and a **new** `err` scoped to that `if`, so the outer `err` is never assigned and the function returns its zero value, `nil`. The compiler is satisfied because every variable is used.

[Full answer →](https://irbisa.com/topic/go-basics/#q-70013)

### 19. Find the bug: `lastN` returns the right items for small `n`, but panics with `index out of range` when `n` equals `len(xs)`.

```go
func lastN(xs []int, n uint) []int {
	var out []int
	for i := uint(len(xs)) - 1; i >= uint(len(xs))-n; i-- {
		out = append(out, xs[i])
	}
	return out
}
```

`i` is a `uint`, so `i >= uint(len(xs))-n` is always true when `n == len(xs)` (the right side is `0`); after `i` reaches `0`, `i--` wraps around to 18446744073709551615 and `xs[i]` panics.

[Full answer →](https://irbisa.com/topic/go-basics/#q-69808)

### 20. What does `f()` return, and what would it return if the result were not named?

```go
func f() (n int) {
	defer func() {
		n *= 2
	}()
	n = 1
	return n + 2
}
```

It returns `6`: `return n + 2` assigns 3 to the named result `n`, then the deferred closure doubles it before the caller gets `n`. With an unnamed result it would return `3`, because the value is copied out before the defer runs and the defer only changes a local variable.

[Full answer →](https://irbisa.com/topic/go-basics/#q-70014)

### 21. Find the bug: `hashAll` passes its tests but fails in production on large directories with `too many open files`.

```go
func hashAll(paths []string) (map[string]string, error) {
	sums := make(map[string]string, len(paths))
	for _, p := range paths {
		f, err := os.Open(p)
		if err != nil {
			return nil, err
		}
		defer f.Close()
		h := sha256.New()
		if _, err := io.Copy(h, f); err != nil {
			return nil, err
		}
		sums[p] = hex.EncodeToString(h.Sum(nil))
	}
	return sums, nil
}
```

`defer f.Close()` runs when `hashAll` returns, not at the end of each iteration, so every file stays open until the whole loop finishes; with enough paths the process runs out of file descriptors and `os.Open` fails.

[Full answer →](https://irbisa.com/topic/go-basics/#q-69809)

### 22. What is a closure in Go, and how did Go 1.22 change what closures capture inside a `for` loop?

A closure is a function literal that uses variables of the enclosing function; it captures the variables themselves, not their values. Before Go 1.22 all iterations of a `for` loop shared one loop variable, so closures saw the value it had when the loop ended; since 1.22 each iteration gets its own.

[Full answer →](https://irbisa.com/topic/go-basics/what-is-a-closure-in-go/)

### 23. When does `init()` run relative to imports and package-level variables, and why is putting real work in it discouraged?

`init()` runs once per package, after all imported packages and the package's own variables are initialised and before `main`. Real work does not belong there: it cannot return an error, runs on every import (tests included) and hides global state.

[Full answer →](https://irbisa.com/topic/go-basics/when-does-init-run-relative-to-imports-and-package-level-variables/)

### 24. What is the difference between a type definition `type UserID string` and a type alias `type UserID = string`?

`type UserID string` is a **type definition**: a new, distinct type with `string` as its underlying type and no methods of its own. `type UserID = string` is an **alias**: a second name for `string`, interchangeable with it everywhere.

[Full answer →](https://irbisa.com/topic/go-basics/#q-69806)

### 25. What has changed in Go over the last few releases, and which of those changes affect everyday code?

For everyday code the big ones are per-iteration loop variables and `range` over integers (1.22), iterators (1.23), generic aliases and Swiss-table maps (1.24), container-aware `GOMAXPROCS` (1.25), `new(expr)` plus the Green Tea GC by default (1.26), and generic methods (1.27).

[Full answer →](https://irbisa.com/topic/go-basics/#q-69807)
