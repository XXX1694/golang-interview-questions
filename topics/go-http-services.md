# HTTP Services & REST APIs interview questions

net/http, ServeMux patterns, middleware, timeouts, graceful shutdown. Middle · 23 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-http-services/)** · [All Go topics](../README.md#all-topics)

### 1. How do you write a minimal HTTP server with `net/http`, and what do `http.Handler`, `http.HandlerFunc` and `http.ServeMux` each do?

`http.Handler` is any type with a `ServeHTTP(w, r)` method; `http.HandlerFunc` turns a plain function into one; `http.ServeMux` is a handler that routes each request to another handler by its pattern. `http.ListenAndServe(addr, mux)` then serves it.

[Full answer →](https://irbisa.com/topic/go-http-services/how-do-you-write-a-minimal-http-server-with-net-http/)

### 2. How do you read a path parameter, a query parameter, a header and a JSON body in a handler, and send back a JSON response?

Path values come from `r.PathValue("id")`, query parameters from `r.URL.Query().Get("q")`, headers from `r.Header.Get(...)`, and the body is a stream you decode with `json.NewDecoder(r.Body)`. To reply, set `Content-Type`, then the status, then encode the body.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-70817)

### 3. This handler should answer `201 Created` with a JSON body. What status and `Content-Type` does the client actually get, and why?

```go
func createItem(w http.ResponseWriter, r *http.Request) {
	item := Item{ID: 42, Name: "lamp"}

	json.NewEncoder(w).Encode(item)
	w.WriteHeader(http.StatusCreated)
	w.Header().Set("Content-Type", "application/json")
}
```

The client gets `200 OK` with `Content-Type: text/plain; charset=utf-8`. The first `Write` sends the status line and headers, so the later `WriteHeader` and `Header().Set` change nothing.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71003)

### 4. Which HTTP methods are safe and idempotent, how does `PUT` differ from `PATCH`, and which status codes do you return for common outcomes?

Safe methods (`GET`, `HEAD`, `OPTIONS`) do not change server state; idempotent methods have the same effect whether sent once or ten times: the safe ones plus `PUT` and `DELETE`. `POST` and `PATCH` are neither by default, so retrying them is risky.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-70818)

### 5. What did Go 1.22 add to `http.ServeMux` routing, and how does the mux pick a handler when two patterns match?

Patterns can now include a method and wildcards, as in `GET /items/{id}`, and the handler reads the value with `r.PathValue("id")`. When several patterns match, the most specific one wins; two overlapping patterns where neither is more specific make registration panic.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71002)

### 6. How does `net/http` serve many requests at once, and what does that mean for state that handlers share?

The server runs each connection in its own goroutine, and with HTTP/2 each request stream gets its own goroutine too, so one handler runs concurrently for many requests. Anything handlers share must be safe for concurrent use.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-70819)

### 7. What is middleware in Go, and how would you write one that logs method, path, status and duration and passes a request ID down the chain?

Middleware is a function `func(http.Handler) http.Handler` that wraps the next handler and runs code before and after it. Logging the status needs a wrapper around `ResponseWriter`, and the request ID travels down the chain in `r.Context()`.

[Full answer →](https://irbisa.com/topic/go-http-services/what-is-middleware-in-go/)

### 8. In what order does a middleware chain like `a(b(c(mux)))` run, and where do request ID, logging, recovery, CORS and auth belong in it?

The outermost wrapper runs first on the way in and last on the way out: in `a(b(c(mux)))`, `a` sees the request before `b` and `c`. So every layer must sit outside the layers that depend on it.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71005)

### 9. Find the bug: after a panic in an export handler, some clients get a `200` with a cut-off JSON body ending in `internal error`.

```go
func recoverPanics(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		defer func() {
			if v := recover(); v != nil {
				slog.Error("panic", "err", v)
				http.Error(w, "internal error", http.StatusInternalServerError)
			}
		}()
		next.ServeHTTP(w, r)
	})
}
func export(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, `{"rows":[1,2,`)
	var m map[string]int
	m["x"] = 1 // panics mid-response
}
```

The middleware sends `http.Error` even though the handler already wrote part of the body, so the `500` cannot replace the committed `200`: the server logs `superfluous response.WriteHeader call` and `internal error` is appended to the half-written JSON.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-70826)

### 10. How do you decode a JSON request body safely, and what is wrong with `body, _ := io.ReadAll(r.Body)` followed by `json.Unmarshal`?

`io.ReadAll` buffers whatever the client sends, so one huge body can exhaust memory, and the ignored error hides a broken upload. Cap the body with `http.MaxBytesReader`, decode with `json.NewDecoder`, and turn each kind of failure into the right 4xx.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71009)

### 11. How should a JSON API report errors and field-level validation failures, and why is `http.Error(w, err.Error(), 500)` the wrong tool for it?

Return a stable JSON error body (RFC 9457 problem details, `application/problem+json`, is the standard shape) with a status that says whose fault it is. `http.Error` writes `text/plain`, and with `err.Error()` it leaks internals such as SQL and table names.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71004)

### 12. How would you structure a Go REST service into handler, service and repository layers, and how do the handlers get their dependencies?

Handlers deal only with HTTP, a service layer holds the business rules, and a repository hides the database. Dependencies point inward and are passed in as struct fields built once in `main`, with no package-level globals, so each test can build its own copy.

[Full answer →](https://irbisa.com/topic/go-http-services/how-would-you-structure-a-go-rest-service-into-handler-service-and-repository/)

### 13. How would you design a REST API for a resource such as blog posts: URLs, methods, pagination and versioning?

Model nouns as resources (`/posts`, `/posts/{id}`, `/posts/{id}/comments`), let the HTTP method carry the action, return honest status codes, paginate every list, and version the API so existing clients never break.

[Full answer →](https://irbisa.com/topic/go-http-services/how-would-you-design-a-rest-api-for-a-resource-such-as-blog-posts/)

### 14. For a new service, would you use the standard `net/http` mux, chi, gin, echo or fiber, and what does each choice cost?

Since Go 1.22 the standard mux handles methods and path parameters, so plain `net/http`, or chi when you also want route groups and per-route middleware, covers most services. Gin and echo add their own context type and conveniences; fiber is fast on paper but runs on `fasthttp`, outside the `net/http` ecosystem.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-70822)

### 15. How would you implement rate limiting as HTTP middleware, and what should the client get back when it hits the limit?

Keep a token bucket per client (`golang.org/x/time/rate` provides one) and check it in middleware before the handler runs. Over the limit, answer `429 Too Many Requests` with a `Retry-After` header and do no other work.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-70824)

### 16. Which timeouts should a production `http.Server` set, and why is `http.ListenAndServe(":8080", mux)` unsafe on a public port?

`http.ListenAndServe` builds a server with every timeout at zero, so a client that sends its headers one byte a minute (Slowloris) holds a connection and a goroutine forever. Build your own `http.Server` and set at least `ReadHeaderTimeout`.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71007)

### 17. How do you shut down a Go HTTP server gracefully on `SIGTERM` without dropping in-flight requests?

Catch the signal with `signal.NotifyContext`, then call `srv.Shutdown(ctx)` with a fresh timeout context: it stops accepting, closes idle connections and waits for active requests to finish. `srv.Close()` cuts live connections instead, which is what resets in-flight requests.

[Full answer →](https://irbisa.com/topic/go-http-services/how-do-you-shut-down-a-go-http-server-gracefully-on-sigterm-without-dropping/)

### 18. This handler starts a slow export in the background and answers `202 Accepted`. What is wrong with it?

```go
func (s *Server) startExport(w http.ResponseWriter, r *http.Request) {
	go func() {
		data, err := s.buildExport(r.Context())
		if err != nil {
			log.Println(err)
			return
		}
		w.Write(data)
	}()
	w.WriteHeader(http.StatusAccepted)
}
```

The goroutine outlives the request: `r.Context()` is cancelled as soon as the handler returns, so the export usually stops with `context canceled`, and writing to `w` after that point is invalid. A panic inside the goroutine also crashes the whole server.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71010)

### 19. How should a service create its `http.Client`, and how do you give each outbound call its own deadline?

Build one `*http.Client` at startup with a tuned `Transport` and reuse it everywhere, because the connection pool lives in the `Transport`. Give each call a deadline through the request context, derived from `r.Context()`, so a client hanging up cancels the upstream call too.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71012)

### 20. How do you stream Server-Sent Events from a Go handler, and why might the events arrive all at once or the stream die at `WriteTimeout`?

Write events in the `text/event-stream` format and flush each one with `http.NewResponseController(w).Flush()`. Events that arrive in one lump are stuck in a buffer (`net/http`'s or a proxy's), and the stream dies at `WriteTimeout` because on HTTP/1.x it covers the whole response.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71013)

### 21. This client reuses one `http.Client`, yet when the upstream answers `404` to many lookups, almost every call opens a new TCP and TLS connection. Why?

```go
func fetchUser(ctx context.Context, id string) (*User, error) {
	req, _ := http.NewRequestWithContext(ctx, http.MethodGet, baseURL+"/users/"+id, nil)
	resp, err := client.Do(req)
	if err != nil {
		return nil, err
	}
	defer resp.Body.Close()
	if resp.StatusCode != http.StatusOK {
		return nil, fmt.Errorf("upstream: %s", resp.Status)
	}
	var u User
	return &u, json.NewDecoder(resp.Body).Decode(&u)
}
```

On the error path the function closes the body without reading it. The `Transport` puts an HTTP/1.1 connection back into the pool only when the body was read to EOF and closed, so every early `Close` throws the connection away and the next call dials again.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71011)

### 22. How do you tune `http.Transport` for thousands of requests per second to one upstream, and how does connection reuse differ in HTTP/1.1 and HTTP/2?

Raise `MaxIdleConnsPerHost`: it defaults to 2, so under concurrency almost every connection is closed after use instead of being pooled, and each request pays a new TCP and TLS handshake. Start from a clone of `http.DefaultTransport` and size the pool to your steady concurrency.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71014)

### 23. How do you make `POST /charges` safe to retry, and which requests does Go's `http.Transport` retry on its own?

Send one `Idempotency-Key` per operation, reused by every retry, and have the server store the result under that key, so a repeat returns the saved response instead of charging again. `Transport` also replays some requests by itself when a pooled connection dies.

[Full answer →](https://irbisa.com/topic/go-http-services/#q-71015)
