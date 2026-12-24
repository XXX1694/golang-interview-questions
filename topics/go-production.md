# Go in Production interview questions

Multi-stage Docker builds, config and secrets, graceful shutdown, health and readiness, GOMAXPROCS in containers, migrations. Middle · 17 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-production/)** · [All Go topics](../README.md#all-topics)

### 1. What do a Pod, a Deployment, a Service and a ConfigMap each do, and how does a Go service get from an image to receiving traffic in Kubernetes?

A Pod runs one or more containers together; a Deployment keeps N Pods of one version running and rolls them to the next; a Service gives those Pods one stable name and address and sends traffic only to the Ready ones; a ConfigMap holds configuration that becomes env vars or files.

[Full answer →](https://irbisa.com/topic/go-production/what-do-a-pod-a-deployment-a-service-and-a-configmap-each-do/)

### 2. How should a Go service get its configuration, what does the 12-factor app say about it, and what happens when a required value is missing?

Read it from the environment once at startup into one typed `Config` struct, with defaults for safe values and validation for the rest. A missing or malformed required value stops the process with a clear error before it serves a single request.

[Full answer →](https://irbisa.com/topic/go-production/#q-71801)

### 3. What is the difference between `SIGTERM`, `SIGINT` and `SIGKILL`, and which of them can a Go program catch?

`SIGTERM` is the polite "please stop" that `docker stop` and Kubernetes send, `SIGINT` is Ctrl+C, and both can be caught with `signal.NotifyContext`. `SIGKILL` cannot be caught or ignored: the kernel ends the process at once, and no `defer` runs.

[Full answer →](https://irbisa.com/topic/go-production/#q-71802)

### 4. What does `-ldflags="-s -w"` strip from a Go binary, and what still works afterwards: panic traces, `pprof`, Delve?

`-s` drops the ELF symbol table and `-w` the DWARF debug info, which typically cuts the binary by about 30%. Panic traces and `pprof` keep working because they rely on Go's own `pclntab`, which stays; what you lose is Delve, readable core dumps and native tools like `perf`.

[Full answer →](https://irbisa.com/topic/go-production/#q-71807)

### 5. Find the bug in this graceful shutdown: on `SIGTERM`, requests that are in flight still get cut off.

```go
func run(h http.Handler, db *sql.DB) error {
	ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM)
	defer stop()
	srv := &http.Server{Addr: ":8080", Handler: h, ReadHeaderTimeout: 5 * time.Second}
	go func() {
		<-ctx.Done()
		sctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
		defer cancel()
		srv.Shutdown(sctx)
	}()

	if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
		return err
	}
	return db.Close()
}
```

`ListenAndServe` returns `ErrServerClosed` the moment `Shutdown` closes the listener, not when the drain ends. So `run` closes the DB pool and `main` exits while handlers are still running: in-flight requests fail with `sql: database is closed` or die with the process.

[Full answer →](https://irbisa.com/topic/go-production/#q-71808)

### 6. Find the bug: pods are killed with exit code 137 in the middle of a rolling update, and the `Shutdown` drain never finishes.

```yaml
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: api
      image: registry.example.com/api:1.5.0
      env:
        - name: SHUTDOWN_TIMEOUT # the context deadline passed to srv.Shutdown
          value: "25s"
      lifecycle:
        preStop:
          sleep:
            seconds: 30 # wait until the load balancer stops sending traffic
```

The pod has 30 s in total, but the `preStop` sleep alone takes 30 s and `Shutdown` is allowed another 25 s. The kubelet sends `SIGKILL` (exit code 137) while requests are still draining, so they are cut and the shutdown log line never appears.

[Full answer →](https://irbisa.com/topic/go-production/#q-71817)

### 7. How do you expose `pprof` on a production service safely, and what can an attacker do with an open `/debug/pprof/`?

Serve it on a separate admin listener that no Service, Ingress or load balancer exposes; loopback plus `kubectl port-forward` is the simplest. Left open to the internet, it leaks the command line and the shape of your code and gives anyone a cheap way to stall the process.

[Full answer →](https://irbisa.com/topic/go-production/#q-71809)

### 8. A pod restarts with `OOMKilled` and exit code 137, and the Go logs show nothing. What happened, and how is that different from a Go `out of memory` crash?

The container's memory reached its cgroup limit and the kernel's OOM killer sent `SIGKILL`: no panic, no deferred calls, no last log line. Go's own `fatal error: runtime: out of memory` is rare in a container, because the kernel kills the process before an allocation can fail.

[Full answer →](https://irbisa.com/topic/go-production/#q-71810)

### 9. How does the Horizontal Pod Autoscaler decide how many pods to run, and why is CPU a poor scaling signal for an I/O-bound Go API or a Kafka consumer?

Every 15 s the HPA computes `ceil(replicas × current / target)` per metric and scales to the largest result, within `minReplicas` and `maxReplicas`. CPU works only when CPU is the bottleneck: an API waiting on its database, or a consumer behind on a topic, can be saturated at 20% CPU.

[Full answer →](https://irbisa.com/topic/go-production/#q-71820)

### 10. What should the CI pipeline of a Go service run, in what order, and what keeps it fast (module and build caches, test sharding)?

Cheap checks first, then tests, then the artifact: `go mod tidy -diff`, `go vet` and the linter in seconds; then `go test -race`, integration tests and `govulncheck` in parallel; then one image per commit, tagged with its SHA. Restored module and build caches and sharded tests keep it fast.

[Full answer →](https://irbisa.com/topic/go-production/#q-71822)

### 11. What is the difference between rolling, blue-green and canary deployments, and what must a Go service support for any of them to have zero downtime?

Rolling replaces pods a few at a time, blue-green brings up a full second copy and switches all traffic at once, and canary sends a small share of traffic to the new version and widens it while metrics stay healthy. All three run old and new versions side by side, and the service must survive that.

[Full answer →](https://irbisa.com/topic/go-production/#q-71811)

### 12. Should database migrations run when the service starts or as a separate step of the deploy, and what goes wrong with each?

In production, as a separate step before the rollout (a CI job or a Kubernetes `Job` from the same image), so one process applies them once, with its own timeout and DDL rights. On startup is fine for a single instance, but with replicas it races and ties a failed migration to a crash loop.

[Full answer →](https://irbisa.com/topic/go-production/#q-71812)

### 13. Ten replicas each run the same hourly `time.Ticker` job, so the report goes out ten times. How do you run periodic work exactly once?

Take the schedule out of the replicas, or make them agree on who runs: a Kubernetes `CronJob` starts one pod per run, or every replica tries to claim the run in the database and only one succeeds. Either way the job must be idempotent, because no scheduler promises exactly once.

[Full answer →](https://irbisa.com/topic/go-production/#q-71821)

### 14. How does readiness gate a rolling update, and how do you make a broken release stop after its first pods instead of replacing the whole fleet?

A rolling update removes more old pods only after new ones are Ready and stay Ready for `minReadySeconds`, so readiness is the rollout's brake. It works only if a broken release cannot become Ready: check config and dependencies once during startup, then keep readiness local.

[Full answer →](https://irbisa.com/topic/go-production/#q-71813)

### 15. Behind a load balancer, a Go service causes rare `502`s at any load, and none of them appear in its own logs. How can `IdleTimeout` cause this, and what is the fix?

The load balancer keeps idle keep-alive connections to the backend and reuses them. If the Go server's `IdleTimeout` is shorter than the balancer's, the server closes a connection just as the balancer sends a request on it; the request hits a closed socket and the balancer answers `502`.

[Full answer →](https://irbisa.com/topic/go-production/#q-71814)

### 16. How do you set CPU and memory requests and limits for a Go service in Kubernetes, and what happens to `GOMAXPROCS` and `GOMEMLIMIT` if you drop the CPU limit?

Memory: limit equal to the request, with `GOMEMLIMIT` at about 90% of it. CPU: many teams drop the limit to avoid CFS throttling, but then Go 1.25 sees no cgroup limit and sets `GOMAXPROCS` to every core on the node, so set it from the CPU request yourself.

[Full answer →](https://irbisa.com/topic/go-production/#q-71815)

### 17. A service runs an HTTP API, a Kafka consumer, background workers and a DB pool. On `SIGTERM`, in what order do you shut them down, and why?

Stop taking new work, finish the work already taken, and close what that work depends on last: readiness to 503, wait for endpoints to update, drain the HTTP server and the consumer in parallel, then workers, then producers, then the DB pool, and telemetry at the very end.

[Full answer →](https://irbisa.com/topic/go-production/#q-71816)
