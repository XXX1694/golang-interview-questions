# Architecture & Patterns in Go interview questions

SOLID in Go, Clean and hexagonal architecture, DDD building blocks, CQRS, Go-idiomatic patterns, dependency injection. Middle · 17 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-architecture/)** · [All Go topics](../README.md#all-topics)

### 1. What do the five SOLID principles say, and what does each one look like in Go, a language without classes or inheritance?

SOLID is a set of five design rules: single responsibility, open/closed, Liskov substitution, interface segregation and dependency inversion. In Go they apply to packages, types and small interfaces rather than to class hierarchies, and implicit interfaces make most of them cheap.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74501)

### 2. What do DRY, KISS and YAGNI mean, and when does removing duplication make Go code worse?

DRY (don't repeat yourself) says each piece of knowledge lives in one place, KISS (keep it simple) says choose the simplest design that works, and YAGNI (you aren't gonna need it) says do not build for needs you only imagine. Merging duplicates hurts when the copies only look alike.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74502)

### 3. What do low coupling and high cohesion mean, and how do a Go package's imports and exported names show that it has neither?

Coupling is how much one package depends on the details of others; cohesion is how closely the code inside one package belongs together. Aim for low coupling and high cohesion: a change then stays inside one package, and each package does one job.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74503)

### 4. `ReadOnlyCache` satisfies `Cache` by returning an error from `Set`. Which SOLID principle does it break, and how do you fix the design?

```go
type Cache interface {
	Get(ctx context.Context, key string) ([]byte, bool)
	Set(ctx context.Context, key string, val []byte) error
}

var ErrReadOnly = errors.New("cache is read-only")

// Serves a snapshot embedded in the binary.
type ReadOnlyCache struct{ data map[string][]byte }

func (c *ReadOnlyCache) Get(_ context.Context, key string) ([]byte, bool) {
	v, ok := c.data[key]
	return v, ok
}

func (c *ReadOnlyCache) Set(context.Context, string, []byte) error { return ErrReadOnly }
```

It breaks the Liskov substitution principle: code written against `Cache` expects `Set` to store the value, and `ReadOnlyCache` compiles but breaks that promise at run time. Fix it with interface segregation: split reading from writing, so a read-only type never claims to have `Set`.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74504)

### 5. What is the difference between Dependency Inversion, Dependency Injection and Inversion of Control, and which of them does a hand-wired Go `main` use?

Dependency inversion is a design rule: business code depends on an interface it owns. Dependency injection is a technique: a component gets its dependencies passed in. Inversion of control is the wider idea that something else drives your code. A hand-wired `main` does DI without a container.

[Full answer →](https://irbisa.com/topic/go-architecture/what-is-the-difference-between-dependency-inversion-dependency-injection/)

### 6. How do you do dependency injection in Go, and do you need a framework like `wire` or `fx`?

Pass dependencies in explicitly, as constructor parameters stored in struct fields, and wire the whole graph by hand in `main`. Most services need no framework, and the compiler already checks hand-written wiring.

[Full answer →](https://irbisa.com/topic/go-architecture/how-do-you-do-dependency-injection-in-go/)

### 7. Which classic design patterns do you actually use in Go, and which ones does the language make unnecessary or reduce to a single function?

Most patterns survive but shrink to a language feature: Strategy is an interface or a function value, Decorator is middleware, Builder becomes functional options, Singleton is `sync.OnceValue`, Iterator is `iter.Seq`. Patterns built on inheritance have nothing to do in Go.

[Full answer →](https://irbisa.com/topic/go-architecture/which-classic-design-patterns-do-you-actually-use-in-go/)

### 8. How do you implement the Strategy pattern in Go, and when is a function type like `http.HandlerFunc` better than a one-method interface?

A strategy is a value the caller passes in to pick the behaviour: a one-method interface or simply a function. Take a function when the behaviour is one stateless call; take an interface when implementations carry state or configuration, need a name in logs, or may grow a second method.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74507)

### 9. Find the bug: after wrapping `UserRepo` in a caching decorator, `UpdateEmail` succeeds but `Get` keeps returning the old email until the TTL expires.

```go
type cachedRepo struct {
	UserRepo // methods not defined below go straight to the database
	cache    *ttlCache[int64, User]
}

func (r *cachedRepo) Get(ctx context.Context, id int64) (User, error) {
	if u, ok := r.cache.Get(id); ok {
		return u, nil
	}
	u, err := r.UserRepo.Get(ctx, id)
	if err == nil {
		r.cache.Set(id, u)
	}
	return u, err
}
```

The decorator embeds `UserRepo`, so `UpdateEmail` is promoted from the inner repository: writes go straight to the database and never touch the cache. `Get` keeps serving the cached `User` until its TTL runs out.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74508)

### 10. What are Clean Architecture and hexagonal (ports and adapters) architecture, what is the dependency rule, and when is it overkill for a Go service?

Both put the business rules in the centre and everything technical (HTTP, SQL, Kafka, third-party APIs) at the edge, under one rule: source code dependencies point only inward. The core declares ports (interfaces), adapters implement them, and `main` plugs them together.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74509)

### 11. What makes a repository interface leak the database (`*sql.Rows`, SQL fragments, ORM models in its signatures), and what should it expose instead?

It leaks when its signatures carry storage types or storage concepts, because then every caller depends on the database through the interface that was meant to hide it. A repository should take and return domain types, report domain errors, and offer queries named by intent.

[Full answer →](https://irbisa.com/topic/go-architecture/what-makes-a-repository-interface-leak-the-database-sql-rows-sql-fragments-orm/)

### 12. How do you keep a third-party SDK's types (a payment provider, an S3 client) out of your domain code, and what does an anti-corruption layer buy you?

Declare a port in your own terms (`payment.Gateway` with your `Charge` type and `ErrDeclined`) and implement it in one adapter package, the only one that imports the SDK and translates its types, statuses and errors. That adapter is the anti-corruption layer: the provider's model stops there.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74511)

### 13. What are an entity, a value object and an aggregate in DDD, and how do you protect an aggregate's invariants in Go when struct fields are exported?

An entity has an identity that survives changes (an order with its id), a value object is defined only by its values and never changes (`Money`), and an aggregate is a cluster of them changed only through its root, which guards the invariants. In Go, unexported fields and methods do the guarding.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74512)

### 14. Go has no sealed classes or enums with data. How do you model a closed set of variants, such as payment methods or order states, so a missing case is caught?

Use an interface with an unexported marker method: only its own package can declare that method, so the set is closed. Each variant is a struct with its own data, code branches with a type switch, and a linter (`gochecksumtype`, or `exhaustive` for `iota` enums) fails the build on a missing case.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74513)

### 15. What is a bounded context in DDD, and how does it decide where one Go package or service ends and the next one begins?

A bounded context is the boundary inside which one model and its terms have one meaning: a `Product` in the catalogue (description, photos) is not the `Product` in the warehouse (weight, shelf) or in billing (price, tax). Each context gets its own package or service, its own types and its own data.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74514)

### 16. What is CQRS, when is a separate read model worth it, and what does it cost you in consistency?

CQRS (command query responsibility segregation) splits the code that changes state from the code that reads it: commands go through the domain model, queries read a model shaped for the screen. A separate read model pays off when reads and writes differ sharply, and it costs eventual consistency.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74515)

### 17. What is event sourcing, how does it differ from storing current state plus an outbox, and what makes it hard to run in production?

In event sourcing the append-only log of domain events is the source of truth, and current state is computed by replaying it. With state plus an outbox the row is the truth and events are notifications published about changes to it: you can drop or reshape old events without losing any data.

[Full answer →](https://irbisa.com/topic/go-architecture/#q-74516)
