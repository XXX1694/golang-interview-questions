# Errors & Panics interview questions

error values, wrapping with %w, errors.Is/As, panic and recover. Junior · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-errors/)** · [All Go topics](../README.md#all-topics)

### 1. How does error handling work in Go: what is the `error` type, and why does Go return errors instead of throwing exceptions?

A function that can fail returns an `error` as its last result, and the caller checks `if err != nil` right there; `error` is a built-in interface with a single method, `Error() string`.

[Full answer →](https://irbisa.com/topic/go-errors/how-does-error-handling-work-in-go/)

### 2. What is a sentinel error, how do you declare and compare one, and why is `errors.New("x") == errors.New("x")` false?

A sentinel is a package-level error variable such as `io.EOF` or `sql.ErrNoRows` that callers compare against. Two `errors.New` calls are never equal because each returns a new pointer, and errors compare by identity, not by text.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70301)

### 3. What are the conventions for the text of a Go error, and how do you add context to an error before passing it up?

An error string is a **fragment, not a sentence**: lowercase, no full stop, no `failed to`. Context is added with `fmt.Errorf("operation: %w", err)`, so the top of the stack reads as one line.

[Full answer →](https://irbisa.com/topic/go-errors/what-are-the-conventions-for-the-text-of-a-go-error/)

### 4. How do you create a custom error type, and when is a type better than `errors.New` or `fmt.Errorf`?

Any type with an `Error() string` method is an error. Define a struct when the caller needs data from the failure (a field name, a status code, a retry delay) and not just a yes/no match.

[Full answer →](https://irbisa.com/topic/go-errors/how-do-you-create-a-custom-error-type/)

### 5. How do `panic` and `recover` work, and where must `recover` be called for it to catch a panic?

`panic` stops normal execution and unwinds the current goroutine, running its deferred calls on the way. `recover` stops the unwinding, but only when called directly by a deferred function of the panicking goroutine; anywhere else it returns `nil`.

[Full answer →](https://irbisa.com/topic/go-errors/how-do-panic-and-recover-work/)

### 6. What is the difference between `panic`, `os.Exit` and `log.Fatal`, and what happens to deferred calls in each case?

`panic` unwinds the goroutine's stack and runs its deferred calls, so `recover` can stop it; `os.Exit` ends the process on the spot and runs no defers; `log.Fatal` is a log line followed by `os.Exit(1)`.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70303)

### 7. When is it acceptable to `panic` instead of returning an error, and what is the `Must` convention?

Panic for programmer errors (states that mean the program itself is wrong) and return an `error` for everything that can fail at run time. A `MustX` helper is the sanctioned exception: a panicking twin of `X` for inputs fixed in the source.

[Full answer →](https://irbisa.com/topic/go-errors/when-is-it-acceptable-to-panic-instead-of-returning-an-error/)

### 8. What is the difference between `fmt.Errorf` with `%w` and with `%v`, and when would you deliberately use `%v`?

`%w` wraps: the new error keeps the original value and gets an `Unwrap` method, so `errors.Is` and `errors.As` still find the cause. `%v` only copies the text, and the chain ends there.

[Full answer →](https://irbisa.com/topic/go-errors/what-is-the-difference-between-fmt-errorf-with-w-and-with-v/)

### 9. What does this program print, and where does `errors.Is` stop walking the chain?

```go
var ErrNotFound = errors.New("not found")

func main() {
	err := fmt.Errorf("get order 7: %w", ErrNotFound)
	fmt.Println(err == ErrNotFound)
	fmt.Println(errors.Is(err, ErrNotFound))

	cut := fmt.Errorf("handler: %v", err)
	fmt.Println(errors.Is(cut, ErrNotFound))

	_, openErr := os.Open("/no/such/file")
	wrapped := fmt.Errorf("load config: %w", openErr)
	fmt.Println(os.IsNotExist(wrapped), errors.Is(wrapped, fs.ErrNotExist))
}
```

It prints `false`, `true`, `false`, then `false true`. `==` sees only the outer wrapper, `errors.Is` follows `Unwrap` link by link, and the walk ends at the first error that has no `Unwrap` (here, the one built with `%v`).

[Full answer →](https://irbisa.com/topic/go-errors/#q-70306)

### 10. How do you get a typed error such as `*ValidationError` out of a wrapped chain, and why does a type assertion stop working once context is added?

Use `errors.As(err, &target)`: it walks the same chain as `errors.Is` and assigns the first error of the target's type. A type assertion `err.(*ValidationError)` looks only at the outermost value, which after `%w` is the wrapper.

[Full answer →](https://irbisa.com/topic/go-errors/how-do-you-get-a-typed-error-such-as-validationerror-out-of-a-wrapped-chain/)

### 11. How do you make your own error type work with `errors.Is` and `errors.As`: what do the `Unwrap` and `Is` methods do?

Give the type an `Unwrap() error` method that returns its cause, and `errors.Is` and `errors.As` will walk through it. Add an `Is(target error) bool` method when a value of your type should match a sentinel it is not equal to.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70309)

### 12. How do you combine several errors into one, and does `errors.Is` still find each of them?

Use `errors.Join` (Go 1.20+) or several `%w` verbs in one `fmt.Errorf`. The result exposes `Unwrap() []error`, and `errors.Is` and `errors.As` search every branch, so each joined error stays matchable.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70310)

### 13. This function compiles and passes its tests. What is wrong with its error handling?

```go
func SaveReport(path string, r Report) error {
	f, err := os.Create(path)
	if err != nil {
		log.Printf("create report: %v", err)
		return err
	}
	defer f.Close()

	data, _ := json.Marshal(r)
	if _, err := f.Write(data); err != nil {
		return errors.New("Failed to write report: " + err.Error())
	}
	return nil
}
```

Four things: it logs an error and also returns it, it discards the `json.Marshal` error, it throws away the write error's cause by concatenating its text, and it ignores the error from `Close` on a file it has written to.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70119)

### 14. Find the bug: `Transfer` moves the money, yet every call returns an error and clients retry it.

```go
func (s *Store) Transfer(ctx context.Context, from, to int64, amount int) error {
	tx, err := s.db.BeginTx(ctx, nil)
	if err != nil {
		return fmt.Errorf("transfer: begin: %w", err)
	}
	defer tx.Rollback()

	if err := debit(ctx, tx, from, amount); err != nil {
		return fmt.Errorf("transfer: debit %d: %w", from, err)
	}
	if err := credit(ctx, tx, to, amount); err != nil {
		return fmt.Errorf("transfer: credit %d: %w", to, err)
	}
	return fmt.Errorf("transfer: commit: %w", tx.Commit())
}
```

`fmt.Errorf` returns a non-nil error even when the value passed to `%w` is nil, so a successful commit comes back as `transfer: commit: %!w(<nil>)`. The money has moved, the caller sees a failure and retries, and the transfer runs twice.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70123)

### 15. What happens when a goroutine panics, can another goroutine recover it, and how do you protect goroutines you start?

An unrecovered panic in any goroutine crashes the whole process, and only a `recover` in that same goroutine's deferred calls can stop it; a recovery middleware or a `recover` in the parent never sees it.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70313)

### 16. Find the bug: when a job panics, the worker survives, but the job is counted as successful.

```go
// runJob runs one job; a panic inside it must come back as an error.
func runJob(job Job) error {
	var err error
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("job %s panicked: %v", job.ID, r)
		}
	}()
	err = job.Run()
	return err
}
```

The result of `runJob` is unnamed, so the deferred closure writes to a local `err` that nothing returns. After a panic `return err` never runs, the function returns the zero value `nil`, and a crashed job is counted as a success.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70124)

### 17. Do Go errors carry a stack trace? How do you get one when you need it, and why doesn't the standard library add one?

No: an error from `errors.New` or `fmt.Errorf` holds only a message and its wrapped cause. Go relies on each layer adding context, so the message reads like a trace of operations, and you capture a real stack yourself only where it pays off.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70120)

### 18. How do you map domain errors to HTTP or gRPC status codes without leaking internals, and where should that mapping live?

In one function at the transport layer: the domain returns its own sentinels and typed errors, and the handler or interceptor translates them with `errors.Is` and `errors.As` into a status and a safe message, with 500 or `codes.Internal` for anything unknown.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70121)

### 19. How would you implement retry with exponential backoff and a maximum number of attempts that stops as soon as the context is cancelled?

Loop up to N attempts, return on success or on an error that cannot succeed later, and between attempts wait in a `select` on `ctx.Done()` and a timer whose delay doubles each time, with a cap and random jitter.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70122)

### 20. How do you design the error API of a public package (sentinel values, exported types or behaviour interfaces), and what does each commit you to?

Every error a caller can match with `errors.Is` or `errors.As` is part of your API, as binding as a function signature. Export the least you can: sentinels for identity, types when callers need data, behaviour interfaces when they only need to ask a question.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70314)

### 21. Besides calling `recover`, what must an HTTP recovery middleware get right (think `http.ErrAbortHandler` and a response that is already half written)?

It must re-panic `http.ErrAbortHandler`, which handlers use on purpose to abort a response, and it may write a 500 only if nothing has been sent yet. Once a status is on the wire it must abort the connection, not let the response finish as a truncated 200.

[Full answer →](https://irbisa.com/topic/go-errors/#q-70315)
