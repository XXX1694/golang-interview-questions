# Generics & Type Parameters interview questions

Type parameters, constraints, type sets, inference, GC shape stenciling. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-generics/)** · [All Go topics](../README.md#all-topics)

### 1. What do generics give you over `any` (`interface{}`), and when is `any` still the right choice?

Generics let one piece of code work over many types while the compiler still checks them: a `Stack[int]` accepts only `int`, needs no type assertions and stores values inline, while a `[]any` accepts anything and checks nothing until run time.

[Full answer →](https://irbisa.com/topic/go-generics/what-do-generics-give-you-over-any-interface/)

### 2. How do you declare a generic function and a generic type in Go, say `Map`, `Filter` and a `Stack[T]` with methods?

Type parameters go in square brackets before the ordinary parameters (`func Map[T, U any](xs []T, f func(T) U) []U`) and after a type's name (`type Stack[T any] struct{ items []T }`). Methods repeat the parameter in the receiver: `func (s *Stack[T]) Push(v T)`.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70517)

### 3. This `Max` does not compile. Why, and which constraint fixes it?

```go
func Max[T any](a, b T) T {
	if a > b {
		return a
	}
	return b
}
```

`any` promises nothing about `T`, so the body may use only operations that every type supports, and `>` is not one of them: slices and structs have no order. Constrain `T` with `cmp.Ordered` and `>` becomes legal.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70518)

### 4. How do you return the zero value of a type parameter `T` from a generic function, and why do `nil`, `0` and `T{}` not work?

Declare **`var zero T`** and return it: a type parameter has no literal for its zero value, because `nil`, `0` and `""` each fit only some types.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70702)

### 5. What does the `~` mean in a constraint like `~string`, and why does `[T string]` reject a `type UserID string`?

The `~` means "underlying type": **`~string`** admits every named type built on `string`, while a bare `string` admits only `string` itself.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70701)

### 6. Which inputs does Go use to infer type arguments, and why does a constructor like `NewSet()` still have to be written `NewSet[string]()`?

Inference uses the **types of the arguments you pass**, never the type the result is assigned to. A type parameter that appears only in the result has to be written out.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70704)

### 7. Why can `type Number interface{ ~int | ~float64 }` be used only as a constraint and never as `var n Number`, and where does `cmp.Ordered` come from?

An interface that **lists types** (a union, or any `~` term) is a constraint only and can never be the type of a value. The ready-made `Ordered` lives in the standard library as `cmp.Ordered` since Go 1.21; the old `golang.org/x/exp/constraints` import is no longer needed.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70706)

### 8. `Cents` and `Micros` both have `String()`, yet `v.String()` does not compile for `T interface{ Cents | Micros }`. Why, and what may a union term be?

A type parameter has only the methods its constraint **declares**, and a union declares types, not methods; the `String` both members happen to have is invisible. Embed `fmt.Stringer` next to the union.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70707)

### 9. What does this print, and why does the switch need `any(v)` rather than `v.(type)`?

```go
type MyInt int

func Describe[T any](v T) string {
	switch any(v).(type) {
	case int:
		return "int"
	case fmt.Stringer:
		return "stringer"
	default:
		return "other"
	}
}

// in main:
fmt.Println(Describe(42), Describe(MyInt(42)), Describe(time.Second))
```

It prints `int other stringer`. A type switch matches the exact dynamic type, so `MyInt` is not `int` even though its underlying type is; `time.Duration` lands in `fmt.Stringer` because it has a `String` method.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70519)

### 10. Find the bug: `OrDefault` never falls back to `def` here, and the next line panics.

```go
// OrDefault returns def when v is unset.
func OrDefault[T any](v, def T) T {
	if any(v) == nil {
		return def
	}
	return v
}

var cfg *Config // not loaded yet
c := OrDefault(cfg, &Config{Timeout: 5 * time.Second})
fmt.Println(c.Timeout)
```

`any(v) == nil` is true only for a nil interface. A nil `*Config` converted to `any` is a non-nil interface holding a typed nil, so `OrDefault` returns `cfg` and `c.Timeout` dereferences a nil pointer.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70520)

### 11. `Index[T comparable](s []T, v T)` accepts a `[]any`, compiles, then panics with `comparing uncomparable type []int`. Why didn't `comparable` prevent it?

`comparable` only promises that `==` compiles. Since Go 1.20 an ordinary interface such as `any` **satisfies** it, and for interface values the real check happens at run time.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70705)

### 12. Find the bug: this typed `sync.Map` wrapper panics the first time each user id is requested.

```go
// Cache is a typed wrapper over sync.Map.
type Cache[K comparable, V any] struct {
	m sync.Map
}

func (c *Cache[K, V]) Put(k K, v V) { c.m.Store(k, v) }

func (c *Cache[K, V]) Get(k K) (V, bool) {
	v, ok := c.m.Load(k)
	return v.(V), ok
}

user, ok := users.Get(id)
if !ok {
	user = loadUser(id)
}
```

On a miss `Load` returns a nil `any`, and the single-value assertion `v.(V)` panics with `interface conversion: interface {} is nil, not main.User` before the caller ever sees `ok == false`.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70521)

### 13. This leaderboard sort returns rows with equal scores in an arbitrary order. What is wrong with the comparison function?

```go
type Row struct {
	Name  string
	Score int
}

slices.SortFunc(rows, func(a, b Row) int {
	if a.Score < b.Score {
		return -1
	}
	return 1
})
```

It never returns `0`, so two rows with the same score each claim to be greater than the other. `slices.SortFunc` needs a **consistent three-way result**: negative, zero, positive.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70708)

### 14. How do you write a range-over-func iterator with `iter.Seq`, what does `yield` returning `false` mean, and where does cleanup go?

An `iter.Seq[V]` is a `func(yield func(V) bool)`: you call `yield` for each value and stop as soon as it returns `false`, which means the loop body did `break` or `return`. Cleanup goes in a `defer` inside the iterator, since only the iterator knows what it opened.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70713)

### 15. When is a type parameter the wrong tool, and how do you choose between generics, an interface and plain concrete types?

Use a type parameter when the code is **the same for every type** and only the element type changes: containers, `slices`-style algorithms, operators like `+`. When the behaviour differs per type, use an interface; when there are only two or three types, concrete code is often clearer.

[Full answer →](https://irbisa.com/topic/go-generics/when-is-a-type-parameter-the-wrong-tool/)

### 16. `Scale[E ~int32](s []E, c E) []E` accepts your `type Point []int32` but returns a plain `[]int32`. What signature keeps `Point`, and why does the call site not change?

Parameterise the slice as well (`func Scale[S ~[]E, E ~int32](s S, c E) S`), and **the result type is whatever the caller passed**. `E` is still inferred from `S`, so the call site does not change.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70715)

### 17. Before Go 1.27 a method could not declare its own type parameters, as in `func (s *Set[T]) Map[U comparable](f func(T) U) *Set[U]`. Why, and what changed in Go 1.27?

Methods are how types satisfy interfaces, and a generic method would need a body for every `U` while interfaces are checked at run time. Go 1.27 allows type parameters on concrete methods but keeps the ban for interface methods: a generic method never satisfies an interface.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70709)

### 18. `Decode[T Validator]` rejects `Row` because `Validate` has a pointer receiver, and `Decode[*Row]` unmarshals into a nil pointer. How do you constrain `*T` instead?

Take **two type parameters** (`[T any, PT interface{ *T; Validator }]`) so the value stays a `T` while the methods come from `*T`, which you reach inside the body as `PT(&v)`.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70710)

### 19. How does the Go compiler implement generics (GC-shape stenciling with dictionaries), and when is a generic function slower than the interface version?

Go compiles a generic function **once per GC shape** (roughly the underlying memory layout, with all pointer types sharing one shape) and passes each instantiation a hidden dictionary of type information. It is neither C++ templates nor interfaces.

[Full answer →](https://irbisa.com/topic/go-generics/#q-70714)
