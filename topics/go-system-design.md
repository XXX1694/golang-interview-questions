# Backend System Design interview questions

Caching, queues, idempotency, rate limiting, consistency, outbox, pagination, SLAs. Senior · 22 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-system-design/)** · [All Go topics](../README.md#all-topics)

### 1. What is the difference between cache-aside, read-through, write-through and write-behind caching, and when would you pick each?

They differ in who fills the cache and when the database is written. Cache-aside and read-through fill the cache on a miss; write-through writes cache and database together; write-behind writes the cache now and the database later, trading durability for write speed.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71701)

### 2. What is the difference between strong and eventual consistency, and what do CAP and PACELC actually tell you when you design a service?

Strong consistency: every read sees the latest committed write. Eventual: replicas converge once writes stop, so reads can be stale meanwhile. CAP: during a network partition you keep either consistency or availability. PACELC adds that even without a partition you trade latency for consistency.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71702)

### 3. What is consistent hashing, why does `hash(key) % N` move almost every key when you add a node, and where is it used?

Consistent hashing puts nodes and keys on one hash ring, and a key belongs to the first node clockwise from it, so adding an eleventh node moves about 1/11 of the keys. With `hash(key) % N` the owner depends on N itself: going from 10 to 11 nodes moves about 91% of them.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71717)

### 4. How do fixed window, sliding window, token bucket and leaky bucket rate limiting differ, and which one would you choose?

Fixed window counts requests per clock interval: cheapest, but it lets a double burst through at the boundary. Sliding windows fix that with more memory or an approximation; a token bucket allows a set burst, then a steady rate; a leaky bucket queues requests and lets them out at a constant rate.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71703)

### 5. Producers enqueue work faster than consumers can process it. What is backpressure, and where do you apply it in a Go service and across a queue?

Backpressure is the slow side making the fast side slow down instead of buffering without limit. In a process it is a bounded channel or semaphore that blocks or rejects; across a broker it is a capped backlog watched through consumer lag, with producers told `429` or `503` when it is full.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71704)

### 6. How do you implement keyset (cursor) pagination when the sort column is not unique, and what do you give up compared with `OFFSET`?

Sort by the column plus a unique tie-breaker and continue from the last row seen with a row comparison: `WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC`. Every page is an index range scan however deep you go; you give up jumping to page N and a cheap total count.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71705)

### 7. UUIDv4, UUIDv7 or a `bigint` identity as the primary key: what does each do to a Postgres B-tree index, and when do you need Snowflake-style ids?

A `bigint` identity is 8 bytes and always inserts at the right edge of the index. A random UUIDv4 (16 bytes) lands on a random leaf page, so the index fragments and stops fitting in memory. UUIDv7 starts with a timestamp, so it inserts almost like a sequence yet needs no database to create it.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71718)

### 8. Find the bug: two retries of the same payment arrive 5 ms apart, and both charge the card.

```go
func (s *Service) Pay(ctx context.Context, key string, req PayRequest) ([]byte, error) {
	var saved []byte
	err := s.db.QueryRowContext(ctx,
		`SELECT response FROM idempotency_keys WHERE key = $1`, key).Scan(&saved)
	if err == nil {
		return saved, nil // seen this key before: replay the stored response
	}
	resp, err := s.psp.Charge(ctx, req)
	if err != nil {
		return nil, err
	}
	_, err = s.db.ExecContext(ctx,
		`INSERT INTO idempotency_keys (key, response) VALUES ($1, $2)`, key, resp)
	return resp, err
}
```

The check and the insert are separate steps, so two requests with the same key both find nothing and both charge; the key row is written only after the charge. The key has to be claimed atomically, before any side effect happens.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71706)

### 9. Your API calls four dependencies in sequence, each with a 99.9% SLO. What availability can you promise, and how do you promise more than they give you?

Serial dependencies multiply: `0.999⁴ ≈ 99.6%`, about 2.9 hours of downtime a month before any bug of your own. To promise more, make dependencies optional or redundant (a cache, a fallback, async work, a second replica) so their failure stops being yours.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71708)

### 10. When do you put an in-process cache in front of Redis, and how do you keep 40 pods' local copies from going stale or melting on one hot key?

Add a small in-process cache when Redis round trips or a few hot keys dominate: it answers in nanoseconds and spreads a hot key's load across pods. The price is 40 independent copies, so keep their TTL short, broadcast invalidations and accept seconds of staleness.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71707)

### 11. Users sometimes see an old price for hours after an update, although every write deletes the cache key. Which races cause it, and how do you close them?

Delete-on-write still loses a race: a reader misses, loads the old row, the writer commits and deletes the key, then the reader stores the old value, which then lives for the full TTL. Replica lag and lost deletes widen the window.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71709)

### 12. A user saves their profile, reloads and sees the old name: reads go to an async replica. How do you give read-your-writes without sending all reads to the primary?

Send a user's reads to the primary only while their own write may not have reached the replica: remember the write's position (or time) for that user, and use a replica only once it has replayed that position. Everyone else keeps reading replicas.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71710)

### 13. How do you choose the timeout for a call to a dependency, and when do hedged requests help with tail latency?

Set the timeout from the dependency's measured latency (a little above its p99 and inside the caller's remaining deadline), not a round number. Hedging sends a second copy of a slow idempotent read after about the p95, so one straggling replica no longer sets your p99.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71711)

### 14. Your outbox relay polls the table every 100 ms. When would you replace it with CDC such as Debezium, and what new failure modes does a replication slot bring?

Move to CDC when polling's latency or database load starts to hurt, or when you need every change rather than only the events the code remembers to write. The price is a new component reading the WAL, and a stalled replication slot makes Postgres keep WAL until the disk fills.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71712)

### 15. A flash sale has 100 units and 50,000 buyers in the first second. How do you avoid overselling without the inventory row becoming the bottleneck?

Make the check and the decrement one atomic statement (`UPDATE ... SET stock = stock - $2 WHERE stock >= $2`), so overselling is impossible. Then keep the crowd away from that one hot row: admit buyers through Redis, sell reservations with an expiry, and take payment afterwards.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71713)

### 16. Design a ledger for money transfers between accounts: double-entry records, idempotency, balances and reconciliation.

Record every movement as an immutable transfer whose entries sum to zero (minus on one account, plus on the other), written in one database transaction with the cached balances. A mistake is fixed by a reversing transfer, never by an edit, and reconciliation checks that the sums still hold.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71722)

### 17. Design a URL shortener like bit.ly: 100 million new links a month, far more reads than writes. Walk through the API, ID generation, storage and redirects.

Allocate a unique number from a counter (a database sequence or ID ranges per app instance), encode it in base62, store code → URL keyed by the code and serve redirects from a cache: reads outnumber writes about 100 to 1. Most of the design is ID generation and the read path.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71714)

### 18. Design a view counter for videos that receive 50,000 increments a second: where do you count, how do you persist, and what can you lose?

Never one `UPDATE` per view. Each API pod adds views up in memory and flushes the deltas every second to Redis or to a log such as Kafka, and a job folds the totals into Postgres in batches. A view count may be a little late and a little approximate, and that is what makes 50,000 a second cheap.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71719)

### 19. Design a notification service that sends email, SMS and push to millions of users. How do you handle spikes, retries, duplicates and user preferences?

An API that validates and enqueues, a router that applies preferences and templates, and per-channel queues drained by workers that call the providers within their rate limits. Delivery is at least once, so every message carries an idempotency key and is deduped before sending.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71715)

### 20. Design the backend of a chat: delivery to online and offline users, ordering within a conversation, read receipts and storage.

Clients keep a WebSocket to a gateway tier. A message is stored first, with the next sequence number of its conversation, then pushed to the recipients' gateways via a presence registry; offline devices get a push and, on reconnect, fetch everything after the last number they have.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71720)

### 21. Design a news feed: fan-out on write versus fan-out on read, and what changes for an account with ten million followers?

Fan-out on write copies each new post id into every follower's stored feed, so a read is one lookup; fan-out on read merges the latest posts of everyone the user follows at request time. Real systems mix them: write fan-out for most authors, a read-time merge for the few with millions of followers.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71721)

### 22. Design a rate limiter for a public API on 50 replicas, 100 requests a second per API key. Where does the state live, and what happens when Redis is slow or down?

Keep a token bucket per API key in Redis and update it with one Lua script, so the check and the update are atomic across every replica and cost one round trip. Bound the Redis call with a short timeout, and on failure fall back to a local limiter at each pod's share instead of dropping the limit.

[Full answer →](https://irbisa.com/topic/go-system-design/#q-71716)
