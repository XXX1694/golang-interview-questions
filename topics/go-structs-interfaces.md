# Structs, Methods & Interfaces interview questions

Structs, embedding, method sets, implicit interfaces, type switches. Junior · 24 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-structs-interfaces/)** · [All Go topics](../README.md#all-topics)

### 1. How does Go do OOP without classes: what does it use for encapsulation, inheritance and polymorphism?

Go has no classes and no inheritance. Methods attach to any named type, encapsulation works per package through capitalised names, reuse comes from composition and embedding, and polymorphism comes from interfaces.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/how-does-go-do-oop-without-classes/)

### 2. What is the difference between a keyed struct literal `T{Name: v}` and a positional one `T{v1, v2}`, and which should you write?

A keyed literal names the fields it sets and leaves the rest at their zero value; a positional one must list every field in declaration order. Write keyed literals: a field added or reordered later breaks or silently changes every positional one.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70101)

### 3. Why can't you add a method to `time.Time` or `int`, and what do you do instead?

A method can only be declared on a named type defined in the same package, so `time.Time` and `int` are closed to you. Define your own type (`type Celsius float64`, or a struct that embeds `time.Time`) and put the method there.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69902)

### 4. Which structs can you compare with `==` or use as a map key, and what changes when you add a `[]string` field?

A struct is comparable only if every one of its fields is comparable, so one slice, map or func field takes `==` and map-key use away from the whole struct, and the compiler tells you so.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70102)

### 5. What is the empty struct `struct{}` used for in Go?

`struct{}` has no fields and takes zero bytes, so it is the type for values that carry no data: set members in `map[K]struct{}`, signals on `chan struct{}`, and types that exist only for their methods.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69903)

### 6. What is an interface in Go, and how does implicit satisfaction differ from `implements` in Java?

An interface is a set of method signatures, and any type that has those methods satisfies it automatically; there is no `implements` declaration. The type and the interface need not know about each other, so you can write an interface for a type you do not own.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/what-is-an-interface-in-go/)

### 7. What is the empty interface `any`, when is it the right type, and when should you use generics instead?

`any` is an alias for `interface{}`, the interface with no methods, so every type satisfies it. Use it when values of genuinely unknown type pass through (`fmt`, JSON, context values) and generics when the type varies between callers but is fixed for each call.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/what-is-the-empty-interface-any-when-is-it-the-right-type/)

### 8. What is the difference between a type assertion `v.(T)` and a type switch, and what happens when an assertion fails with and without `ok`?

A type assertion checks for one type: `s := v.(string)` panics if the value inside is not a `string`, while `s, ok := v.(string)` gives the zero value and `false`. A type switch tests several types in one statement and binds the value with the matching type in each case.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/what-is-the-difference-between-a-type-assertion-v-t-and-a-type-switch/)

### 9. What is `fmt.Stringer`, and why does `fmt.Sprintf("%v", u)` inside `func (u User) String() string` overflow the stack?

`fmt.Stringer` is the one-method interface `String() string`, and `fmt` calls it for `%v`, `%s` and `Println`. Formatting the receiver with `%v` inside `String` therefore calls `String` again, and again, until the stack overflows.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70103)

### 10. When do you give a method a pointer receiver instead of a value receiver?

Use a pointer receiver when the method changes the receiver, when the struct holds something that must not be copied such as a `sync.Mutex`, or when copying it is measurably expensive. Otherwise a value receiver is fine; it always works on a copy.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/when-do-you-give-a-method-a-pointer-receiver-instead-of-a-value-receiver/)

### 11. What is a method set, and why does `Worker{}` not satisfy an interface whose `Run` method has a pointer receiver?

The method set of `T` holds only its value-receiver methods; the method set of `*T` holds both kinds. Interface satisfaction reads the method set, so a `Worker` value has no `Run` and only `*Worker` implements the interface.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/what-is-a-method-set/)

### 12. Go has no constructors. What is the `NewT` convention, and when do you reach for functional options?

A constructor is an ordinary function, by convention `NewT` (or `New` when the package has one main type), that validates input, fills defaults and returns the value, often with an `error`. Functional options pass optional settings as a variadic list of `func(*T)` values.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69906)

### 13. What does this program print, and why doesn't `Outer.Name` override the `Name` that `Describe` calls?

```go
type Base struct{}

func (Base) Name() string       { return "base" }
func (b Base) Describe() string { return "I am " + b.Name() }

type Outer struct{ Base }

func (Outer) Name() string { return "outer" }

func main() {
	o := Outer{}
	fmt.Println(o.Name())
	fmt.Println(o.Describe())
	fmt.Println(o.Base.Name())
}
```

It prints `outer`, `I am base`, `base`. Embedding is composition, not inheritance: `o.Describe()` is just `o.Base.Describe()`, its receiver is a `Base`, and inside it `b.Name()` is `Base.Name`; nothing dispatches up to `Outer`.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70108)

### 14. What does embedding an interface in a struct do, and when is it useful?

The struct gets every method of the interface, forwarded to whatever value the field holds, so it satisfies the interface and you redefine only the methods you want to change. `sort.Reverse` works exactly this way: it embeds `sort.Interface` and redefines `Less`.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69907)

### 15. Find the bug: the audit log written by `logEvent` holds only timestamps; `name` and `user_id` never appear.

```go
type Event struct {
	time.Time
	Name   string `json:"name"`
	UserID int64  `json:"user_id"`
}

func logEvent(w io.Writer, e Event) error {
	b, err := json.Marshal(e)
	if err != nil {
		return err
	}
	_, err = w.Write(append(b, '\n'))
	return err
}
```

Embedding `time.Time` promotes its `MarshalJSON` to `Event`, so `Event` itself implements `json.Marshaler` and `json.Marshal` writes only the timestamp, `"2026-10-15T09:00:00Z"`. `name` and `user_id` are silently dropped.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69911)

### 16. What is a struct tag, how do packages like `encoding/json` read it, and what happens when a tag has a typo?

A struct tag is a string attached to a field, kept in the type's metadata and read at run time through `reflect.StructField.Tag`. The compiler does not check it, so a malformed tag is silently ignored and the package falls back to its defaults.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/what-is-a-struct-tag-how-do-packages-like-encoding-json-read-it/)

### 17. Go has no `implements` keyword. How do you make the compiler check that a type satisfies an interface right where the type is defined?

Add `var _ Store = (*PostgresStore)(nil)` next to the type. It assigns a typed nil pointer to the interface, so the build fails in the type's own package the moment a method is renamed or its signature drifts.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70111)

### 18. Where should an interface be declared in Go, and what does "accept interfaces, return structs" mean?

Declare an interface in the package that uses it, with only the methods that package calls, and have constructors return concrete types. The consumer then depends on a small contract, and the producer stays free to add methods without breaking anyone.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/where-should-an-interface-be-declared-in-go/)

### 19. What does this code print, and why does calling a method on a nil pointer not panic?

```go
type Tree struct {
	Left, Right *Tree
	Val         int
}

func (t *Tree) Sum() int {
	if t == nil {
		return 0
	}
	return t.Val + t.Left.Sum() + t.Right.Sum()
}

func main() {
	var t *Tree
	fmt.Println(t.Sum())
	fmt.Println((&Tree{Val: 1, Left: &Tree{Val: 2}}).Sum())
}
```

It prints `0` and then `3`. A method call on a pointer is an ordinary function call with the pointer as its first argument, so a nil receiver is legal; it panics only when the method dereferences it, and `Sum` checks for nil first.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69909)

### 20. This code prints `false` and then panics. Why is `w` not nil, and how do you fix `auditLog`?

```go
func auditLog(enabled bool) io.Writer {
	var buf *bytes.Buffer
	if enabled {
		buf = new(bytes.Buffer)
	}
	return buf
}

func main() {
	w := auditLog(false)
	fmt.Println(w == nil)
	w.Write([]byte("x"))
}
```

An interface value holds two things (the dynamic type and a pointer to the value) and equals nil only when both are empty. Returning a nil `*bytes.Buffer` as `io.Writer` fills in the type, so `w == nil` is `false`, and `Write` then runs on a nil receiver.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70113)

### 21. When are two interface values equal under `==`, and when does that comparison panic at run time?

Two interface values are equal when both are nil, or when they hold the same dynamic type and equal values. If the types match but are not comparable, such as slices or maps, `==` compiles and then panics with `comparing uncomparable type []int`.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69910)

### 22. Find the bug: under load the service using this `Cache` sometimes crashes with `concurrent map read and map write` and sometimes hangs.

```go
type Cache struct {
	mu sync.Mutex
	m  map[string]string
}

func (c *Cache) Set(k, v string) {
	c.mu.Lock()
	defer c.mu.Unlock()
	c.m[k] = v
}

func (c Cache) Get(k string) string {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.m[k]
}
```

`Get` has a value receiver, so each call copies the whole `Cache`, mutex included, and locks the copy. `Get` and `Set` never exclude each other on the shared map, which crashes with `concurrent map read and map write`; a copy taken while `Set` holds the lock blocks forever.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-69912)

### 23. How is an interface value represented at run time (`eface`, `iface`, `itab`), and what does putting a value into an interface cost?

An interface value is two machine words: a type word and a data pointer. For `any` (an `eface`) the first word is the dynamic type; for an interface with methods (an `iface`) it points to an `itab` holding the type and the method table. A non-pointer value must be copied to get an address.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70114)

### 24. Two structs with the same four fields measure 24 and 16 bytes under `unsafe.Sizeof`. What decides struct layout, and when is reordering fields worth it?

Fields are placed in declaration order, each at an offset that is a multiple of its own alignment. The compiler never reorders them, so you remove the padding yourself by declaring the widest fields first.

[Full answer →](https://irbisa.com/topic/go-structs-interfaces/#q-70115)
