# gRPC & Microservices interview questions

gRPC and protobuf evolution, deadlines, sync vs async calls, outbox and sagas, retries and circuit breakers. Senior · 20 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-microservices/)** · [All Go topics](../README.md#all-topics)

### 1. What are gRPC and Protocol Buffers, and when would you choose gRPC over REST with JSON?

gRPC is an RPC framework over HTTP/2 that uses Protocol Buffers (a typed, binary schema in a `.proto` file) to generate client and server code. Choose it for calls between your own services; keep REST/JSON for browsers and public APIs.

[Full answer →](https://irbisa.com/topic/go-microservices/what-are-grpc-and-protocol-buffers/)

### 2. What are the trade-offs between a monolith and microservices, and which would you choose for a five-person startup?

A monolith is one deployable unit; microservices are independently deployed services, each owning its data. They buy team autonomy and independent scaling, paid for with network failures, distributed data and heavy operations, so a five-person team starts with a modular monolith.

[Full answer →](https://irbisa.com/topic/go-microservices/what-are-the-trade-offs-between-a-monolith-and-microservices/)

### 3. When should services talk synchronously over REST or gRPC, and when through a message broker? What does the asynchronous option cost?

Call synchronously when the caller needs the answer to continue (a price, a permission check); publish an event when it only reports that something happened. Async buys decoupling and buffering at the cost of eventual consistency.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71220)

### 4. What are the four kinds of gRPC calls, and when is streaming the right choice over a unary call?

Unary (one request, one response), server streaming (one request, many responses), client streaming (many requests, one response) and bidirectional (both sides send independently on one stream). Stream when data is large, open-ended or live; otherwise stay unary.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71217)

### 5. This handler returns a `fmt.Errorf` error for a missing order. Which status code does the gRPC client get, and how should the handler report "not found"?

```go
func (s *server) GetOrder(ctx context.Context, req *pb.GetOrderRequest) (*pb.Order, error) {
	o, err := s.repo.Find(ctx, req.GetId())
	if errors.Is(err, sql.ErrNoRows) {
		return nil, fmt.Errorf("order %s: %w", req.GetId(), err)
	}
	if err != nil {
		return nil, err
	}
	return o, nil
}
```

The client gets `codes.Unknown` with your raw text, `order 42: sql: no rows in result set`. Any error that is not a gRPC status crosses the wire that way. Return `status.Errorf(codes.NotFound, ...)` so the caller can branch on the code.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71403)

### 6. How long should a `grpc.ClientConn` live (one per call or one per process), and what does opening a new connection for every call cost?

One per target for the life of the process: create it with `grpc.NewClient` at startup, share it between goroutines, close it at shutdown. A connection per call pays for DNS, TCP and TLS every time and throws away HTTP/2 multiplexing.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71404)

### 7. What do an API gateway, service discovery and a service mesh do, and which concerns do they take out of your Go code?

An API gateway is the single entry point for external clients (routing, auth, rate limits, TLS), service discovery tells a service where healthy instances of another one are, and a service mesh adds a proxy next to every service for mTLS, retries, timeouts, balancing and telemetry.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71226)

### 8. Which `.proto` changes are safe once clients are in production, why must a deleted field number be `reserved`, and what does proto3 `optional` add?

On the wire a field is identified only by its number, so adding or renaming fields is safe on the binary wire, while changing a number or a type, or reusing a deleted number, silently breaks old peers. `reserved` blocks the reuse; `optional` brings back field presence.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71401)

### 9. How does a gRPC deadline differ from an HTTP client timeout, and what does the server see when the client's deadline passes?

An HTTP client timeout is only a local timer: the server is told nothing about the budget and notices only when the connection is cut. A gRPC deadline travels with the call in the `grpc-timeout` header, so the handler's `ctx` carries the same deadline and is cancelled when it passes.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71405)

### 10. What is a gRPC interceptor, and why does an auth interceptor that works for every unary method never run for streaming ones?

An interceptor is gRPC middleware: a function wrapped around every call for auth, logging, metrics or recovery. Unary and streaming calls go through two separate chains, so an interceptor registered only with `grpc.ChainUnaryInterceptor` never sees a stream.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71406)

### 11. Find the bug: one client's request makes the orders pod restart, and every other in-flight call fails with `Unavailable`.

```go
func (s *server) ListOrders(ctx context.Context, req *pb.ListOrdersRequest) (*pb.ListOrdersResponse, error) {
	limit := int(req.Page.Size)
	if limit <= 0 || limit > 100 {
		limit = 20
	}
	orders, next, err := s.repo.List(ctx, req.GetCustomerId(), limit, req.Page.Token)
	if err != nil {
		return nil, status.Error(codes.Internal, "list orders failed")
	}
	return &pb.ListOrdersResponse{Orders: orders, NextPageToken: next}, nil
}
```

`req.Page` is a message field, so it is a nil pointer when the client leaves it unset, and `req.Page.Size` panics. grpc-go does not recover panics in handlers, so one such request crashes the whole process and every call in flight on it.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71227)

### 12. This client returns the first in-stock item from a server stream. No-match searches log `search failed: EOF`, and goroutines pile up. What are the two bugs?

```go
func findFirst(ctx context.Context, c pb.CatalogClient, q string) (*pb.Item, error) {
	stream, err := c.Search(ctx, &pb.SearchRequest{Query: q})
	if err != nil {
		return nil, err
	}
	for {
		item, err := stream.Recv()
		if err != nil {
			log.Printf("search failed: %v", err)
			return nil, err
		}
		if item.GetInStock() {
			return item, nil
		}
	}
}
```

`io.EOF` from `Recv` is the normal end of a stream, not a failure; and returning early without cancelling the stream's context leaves the stream alive. Check for `io.EOF`, and derive a cancellable context with `defer cancel()`.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71218)

### 13. How does gRPC's built-in retry work, which status codes belong in `retryableStatusCodes`, and why must the method be idempotent before you enable it?

gRPC retries a failed call by itself when the service config has a `retryPolicy` for the method: up to `maxAttempts` tries with backoff, only for the status codes you list. Enable it only for idempotent methods, because `Unavailable` does not prove the server did nothing.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71409)

### 14. What does a circuit breaker do, what are its three states, and when should it trip?

A circuit breaker wraps calls to one dependency and stops calling it once failures cross a threshold, failing fast instead of waiting on timeouts. It goes from closed to open on failures, to half-open after a cool-down to let a few trial calls through, and back to closed if they succeed.

[Full answer →](https://irbisa.com/topic/go-microservices/what-does-a-circuit-breaker-do-what-are-its-three-states/)

### 15. Find the bug: a week after a deploy, this circuit breaker keeps opening for 30 s at a time, though the dependency fails one call in a thousand.

```go
func (b *Breaker) Do(fn func() error) error {
	b.mu.Lock()
	if b.failures >= 5 && time.Since(b.lastFail) < 30*time.Second {
		b.mu.Unlock()
		return ErrOpen
	}
	b.mu.Unlock()
	err := fn()
	b.mu.Lock()
	if err != nil {
		b.failures++
		b.lastFail = time.Now()
	}
	b.mu.Unlock()
	return err
}
```

`failures` is never reset on success, so it counts every error since the process started. After the fifth one, however far apart, each single failure opens the breaker for 30 s and rejects calls to a healthy dependency.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71228)

### 16. Ten replicas sit behind a Kubernetes `ClusterIP` Service. REST traffic spreads evenly, but gRPC sends about 90% of calls to one pod. Why, and how do you fix it?

kube-proxy balances connections, not requests, and gRPC sends every call as a stream on one long-lived HTTP/2 connection, so the pod that got the connection gets the traffic. Balance per request instead: in the client or in an L7 proxy.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71407)

### 17. A dependency's p99 jumps from 400 ms to 6 s and four services behind a shared caller fall over. Clients retry 3x with 30 s timeouts. What amplified it, and what stops it?

Retries multiply load exactly when capacity is lowest (three attempts at each of three hops is up to 27 times the traffic), and 30 s timeouts keep every stuck request holding a goroutine and a pooled connection until the shared caller runs out of goroutines and connections for everyone.

[Full answer →](https://irbisa.com/topic/go-microservices/a-dependencys-p99-jumps-from-400-ms-to-6-s-and-four-services-behind-a-shared/)

### 18. Some orders never get their `OrderCreated` event, and publishing before the commit instead gives events for orders that rolled back. Which pattern fixes both?

Two writes to two systems cannot be made atomic by reordering them. Use the transactional outbox: insert the event into an `outbox` table in the same database transaction as the order, and let a separate relay publish it to the broker.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71414)

### 19. Checkout must reserve stock, charge the card and book a courier, each in a different service. Why not a distributed transaction, and how does a saga work instead?

A saga is a sequence of local transactions, each with a compensating action; if a step fails, the finished ones are compensated in reverse order. It replaces two-phase commit, which holds locks across services, at the price of isolation.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71415)

### 20. How do you build a distributed lock on Redis, and why is a lock without a fencing token unsafe?

Acquire with `SET key token NX PX ttl`; release with a script that deletes the key only if it still holds your token. The lock can expire while its holder is paused, so two holders act at once; a fencing token (growing with every acquisition, checked by the resource) rejects the stale one.

[Full answer →](https://irbisa.com/topic/go-microservices/#q-71225)
