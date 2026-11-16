# Redis & Caching interview questions

Data types, single-threaded execution, persistence, eviction and expiry, pipelining and Lua, cache penetration and stampedes, Sentinel and Cluster. Middle · 17 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-redis/)** · [All Go topics](../README.md#all-topics)

### 1. Why is Redis so fast even though it executes commands on a single thread, and what did I/O threads in Redis 6 change?

Redis keeps all data in memory and runs commands one at a time on one thread over an event loop (`epoll` on Linux), so a command takes microseconds with no locks. Redis 6 added optional I/O threads that write replies (and read requests, if enabled) in parallel; commands still run on the main thread.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74701)

### 2. Which Redis data types do you know, and which backend task does each one fit?

Strings hold cached values and counters, hashes hold objects, lists are queues and recent-item feeds, sets keep unique members, sorted sets rank members by a score, and streams are an event log read by consumer groups. The right type lets Redis do the work atomically on the server.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74702)

### 3. What is the difference between Redis and Memcached, and when would you still choose Memcached?

Memcached is a multi-threaded in-memory cache of plain values, with no persistence or replication. Redis adds data structures, persistence, replication, scripting and clustering, but runs commands on one thread. Memcached still fits a big blob cache that should use every core of one machine.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74703)

### 4. How do you put a Redis cache in front of Postgres in a Go service, and how do you prevent a stampede when a hot key expires?

Cache-aside: read Redis; on a miss read Postgres and store the result with a TTL; on a write update Postgres, then delete the key. A stampede (thousands of misses hitting the database at once) is stopped by collapsing concurrent misses with `singleflight` and jittering TTLs.

[Full answer →](https://irbisa.com/topic/go-redis/#q-70922)

### 5. Find the bug: every cache miss is logged as an error, and the handler answers `500` instead of loading the product from Postgres.

```go
func (c *Cache) Product(ctx context.Context, id int64) (Product, error) {
	key := fmt.Sprintf("product:%d", id)
	b, err := c.rdb.Get(ctx, key).Bytes()
	if err != nil {
		c.log.ErrorContext(ctx, "cache get", "key", key, "err", err)
		return Product{}, err
	}
	if b == nil { // miss: load from Postgres and fill the cache
		return c.load(ctx, key, id)
	}
	var p Product
	err = json.Unmarshal(b, &p)
	return p, err
}
```

go-redis reports a missing key as the error `redis.Nil` (its text is `redis: nil`), not as empty bytes, so every miss takes the `err != nil` branch and is returned as a failure. The `b == nil` branch that should load from Postgres never runs.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74704)

### 6. Requests for ids that do not exist pass straight through the cache to Postgres. What is cache penetration, and how do negative caching and a Bloom filter stop it?

Cache penetration is traffic for keys that do not exist: the database finds nothing, so nothing is cached, and every repeat goes to Postgres again. Cache the miss itself for a short TTL, and put a Bloom filter of existing ids in front when the ids are too random for cached misses to repeat.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74705)

### 7. This loop reads 500 prices with one `GET` each and takes about 250 ms, while Redis CPU sits near idle. Why, and what do `MGET` and pipelining change?

```go
func (s *Store) Prices(ctx context.Context, ids []string) (map[string]string, error) {
	out := make(map[string]string, len(ids))
	for _, id := range ids {
		v, err := s.rdb.Get(ctx, "price:"+id).Result()
		if errors.Is(err, redis.Nil) {
			continue // no price cached for this id
		}
		if err != nil {
			return nil, err
		}
		out[id] = v
	}
	return out, nil
}
```

Each `GET` is a full network round trip, and the loop waits for every reply before it sends the next request: 500 × about 0.5 ms is 250 ms, while Redis spends microseconds per command. `MGET` and a pipeline send the whole batch in one round trip.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74706)

### 8. This lookup gives Redis 50 ms, yet when Redis stalls, the handler hangs for seconds. Why does the deadline not apply, and how should the client be configured?

```go
var rdb = redis.NewClient(&redis.Options{Addr: "cache:6379"})

func price(ctx context.Context, sku string) (string, error) {
	// Redis gets 50 ms; past that the caller reads Postgres instead.
	ctx, cancel := context.WithTimeout(ctx, 50*time.Millisecond)
	defer cancel()
	return rdb.Get(ctx, "price:"+sku).Result()
}
```

By default go-redis does not apply the context's deadline to the socket: with `ContextTimeoutEnabled` false, a read waits up to the client's own `ReadTimeout`, which is seconds. Turn the option on, keep `ReadTimeout` and `WriteTimeout` as a backstop, and stop calling Redis while it is failing.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74707)

### 9. How does Redis delete keys whose TTL has passed, and why can expired keys still take up memory?

Two ways: lazily, when a command touches a key whose TTL has passed, and actively, in a background cycle that samples keys with a TTL about ten times a second. A key that nobody reads waits for that sampler, so expired keys can hold memory for a while.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74708)

### 10. What happens when Redis reaches `maxmemory`, and which eviction policy (`allkeys-lru`, `allkeys-lfu`, `volatile-ttl`, `noeviction`) fits a cache?

With the default policy, `noeviction`, writes start failing with `OOM command not allowed when used memory > 'maxmemory'` while reads still work. A cache should use `allkeys-lru`, or `allkeys-lfu` when a steady set of hot keys must survive one-off scans of cold ones.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74709)

### 11. How does Redis persist data with RDB snapshots and the AOF, and how many writes can you lose on a crash with each?

RDB writes a point-in-time snapshot from a forked child, so a crash loses everything since the last snapshot, often minutes. The AOF logs every write: with the default `appendfsync everysec` a crash loses about one second, with `always` almost nothing, at a high cost in write latency.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74710)

### 12. What is atomic in Redis: how do `MULTI`/`EXEC`, `WATCH` and Lua scripts differ, and why does a Redis transaction never roll back?

Every single command is atomic, since one thread runs commands one at a time. `MULTI`/`EXEC` runs a queued batch with nothing in between but cannot branch on what it reads, `WATCH` adds an optimistic check, and a Lua script reads, decides and writes in one step. None of them rolls back.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74711)

### 13. Why can a single `KEYS *`, or a `DEL` of a two-million-member set, stall Redis for every client, and what do `SCAN` and `UNLINK` do instead?

Redis runs commands on one thread, so an O(N) command blocks every other client until it finishes: `KEYS` walks the whole keyspace, and `DEL` of a huge set frees millions of elements on the spot. `SCAN` walks the keyspace in small cursor steps, and `UNLINK` frees the memory in a background thread.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74712)

### 14. How do you use Redis as a queue (a list with `BLMOVE`, Pub/Sub, or a stream with a consumer group), and what does each lose when a consumer crashes?

A list popped with `BRPOP` loses the message a crashed consumer was holding, Pub/Sub stores nothing and drops messages for anyone not connected, and a stream with a consumer group keeps each entry pending until it is acknowledged, so another consumer can claim a crashed one's work.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74713)

### 15. How do Redis Sentinel and Redis Cluster differ, how does Cluster spread keys over 16384 hash slots, and why do some multi-key commands fail with `CROSSSLOT`?

Sentinel gives one primary automatic failover: sentinels agree that it is down and promote a replica, but all data still lives on one primary. Cluster also shards: a key maps to one of 16384 slots by `CRC16(key) mod 16384`, each primary owns a range of slots, and a command spanning slots is refused.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74714)

### 16. Redis replication is asynchronous. Which acknowledged writes can a failover lose, and what do `WAIT` and `min-replicas-to-write` change?

The primary replies before any replica has the write, so a failover to a lagging replica loses what it never received, and an isolated primary keeps accepting writes that are discarded when it rejoins. `min-replicas-to-write` bounds that window and `WAIT` narrows it; neither makes Redis consistent.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74715)

### 17. Redis goes down, every read falls through to Postgres, and Postgres falls over too. What should have been in place before the outage?

Postgres was sized for the few percent of reads that miss, so losing the cache multiplies its load many times. You need a cache that fails over instead of disappearing, fast failure on Redis errors, and a cap on how many misses each pod sends to Postgres, with the excess shed or served stale.

[Full answer →](https://irbisa.com/topic/go-redis/#q-74716)
