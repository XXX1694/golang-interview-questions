# Message Brokers: Kafka & RabbitMQ interview questions

Partitions, consumer groups and offsets, replication and acks, delivery guarantees, idempotent producers, retention and compaction, RabbitMQ exchanges and acks, event schemas. Middle · 19 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/go-message-brokers/)** · [All Go topics](../README.md#all-topics)

### 1. Explain Kafka's topic, partition, consumer group and offset, and how Kafka differs from RabbitMQ.

Kafka is a distributed append-only log: a topic is split into partitions, each an ordered log, and consumers in a group share the partitions and record progress as an offset per partition. RabbitMQ is a message queue: messages are routed into queues, acknowledged one by one and deleted.

[Full answer →](https://irbisa.com/topic/go-message-brokers/explain-kafkas-topic-partition-consumer-group-and-offset/)

### 2. What exchange types does RabbitMQ have, and how do bindings and routing keys decide which queues receive a message?

A producer publishes to an exchange, not to a queue, and the exchange copies the message into every queue whose binding matches. Direct matches the routing key exactly, topic matches it against patterns, fanout ignores it and feeds every bound queue, and headers matches on message headers.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74601)

### 3. What did ZooKeeper do for Kafka, and what changed when Kafka 4.0 switched to KRaft?

ZooKeeper stored the cluster's metadata (brokers, topics, partition leaders, configs, ACLs) and elected the controller. KRaft moves that metadata into Kafka itself: a small quorum of controller nodes keeps it as a Raft-replicated log, and Kafka 4.0 removed ZooKeeper mode entirely.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74602)

### 4. Why is Kafka so fast on ordinary disks, and what do the append-only log, the page cache, batching and zero-copy each contribute?

Kafka turns every workload into large sequential I/O: each partition is an append-only file, reads and writes go through the OS page cache, records travel in compressed batches, and the broker sends log data to consumers with `sendfile`, without copying it through the JVM.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74603)

### 5. How long does Kafka keep messages, and what is the difference between time- or size-based retention and log compaction?

Kafka deletes data by age or size, never because it was read: `retention.ms` (7 days by default) and `retention.bytes` remove whole old segments. Log compaction (`cleanup.policy=compact`) instead keeps at least the latest record for every key, so the topic works as a table of current values.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74604)

### 6. Where does Kafka keep a consumer group's committed offsets, what does `auto.offset.reset` do, and how do you replay a topic from a given time?

Committed offsets live in the compacted internal topic `__consumer_offsets`, one record per group, topic and partition. `auto.offset.reset` applies only when a partition has no valid committed offset: `latest` (the Java default) jumps to the end, `earliest` starts at the oldest record, `none` fails.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74605)

### 7. Events for one order arrive out of order, and growing the consumer group from 12 to 24 members did not reduce lag. 12 partitions, messages sent without a key. Why both?

Kafka orders messages only within a partition, and keyless messages are spread across all twelve, so two events of one order land on different partitions and race. And each partition is read by one member of the group, so members 13 to 24 got nothing.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-71413)

### 8. A broker died and some acknowledged messages are gone. How do `acks`, the replication factor, `min.insync.replicas` and the ISR decide whether a write survives?

With `acks=1` the leader confirms a write before any follower has copied it, so when that leader dies the new one never had the record. A write survives losing a broker with `acks=all`, replication factor 3 and `min.insync.replicas=2`: it is confirmed only once at least two replicas hold it.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74606)

### 9. What does `enable.idempotence` on a Kafka producer prevent, how does it keep order across retries, and which duplicates does it not stop?

It stops the producer's own retries from writing a batch twice: the broker gives the producer an id, each batch carries a per-partition sequence number, and the leader discards a batch it already has. It does not stop a send your code repeats, a restarted producer or a consumer that processes twice.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74607)

### 10. Each HTTP request publishes one event through this `kafka.Writer` and takes just over a second. Why, and what do `BatchTimeout`, `BatchSize` and `Async` trade off?

```go
var w = &kafka.Writer{
	Addr:     kafka.TCP("kafka-1:9092", "kafka-2:9092"),
	Topic:    "orders",
	Balancer: &kafka.Hash{},
}

// Called once per POST /orders, after the order is saved.
func publishCreated(ctx context.Context, o Order) error {
	return w.WriteMessages(ctx, kafka.Message{
		Key:   []byte(o.ID),
		Value: o.JSON(),
	})
}
```

`WriteMessages` blocks until its batch is sent, and the writer sends a batch when it reaches `BatchSize` (100 messages by default) or when `BatchTimeout` (1 second by default) expires. One message per request never fills a batch, so every call waits out the full second.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74608)

### 11. Which Go Kafka client would you choose (`franz-go`, `segmentio/kafka-go`, `confluent-kafka-go`, `sarama`), and what does each one cost you?

For a new service, `franz-go`: pure Go, actively developed, and it covers almost the whole protocol, idempotence and transactions included. `kafka-go` has the simplest API but neither feature, `confluent-kafka-go` is complete but brings cgo, and `sarama` is the oldest and the most verbose.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74609)

### 12. This consumer commits each offset, then hands the message to a worker pool. After a pod eviction, hundreds of events were silently lost. Where did they go?

```go
func consume(ctx context.Context, r *kafka.Reader, jobs chan<- kafka.Message) error {
	for {
		m, err := r.FetchMessage(ctx)
		if err != nil {
			return err
		}
		if err := r.CommitMessages(ctx, m); err != nil {
			return err
		}
		jobs <- m // 16 goroutines read jobs and call handle(ctx, m)
	}
}
```

Committing before the work is done makes the consumer at-most-once: the group already recorded those offsets as processed, so whatever was queued or in flight died with the pod and will never be redelivered. Commit only after the effect is durable.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-71412)

### 13. After a broker failover the payments consumer replays a minute of messages and some customers pay twice. Product wants exactly-once delivery. What do you build?

At-least-once delivery plus an idempotent consumer. Exactly-once delivery over a network is impossible (a lost message and a lost acknowledgement look the same to the sender), so you make the effect happen once instead.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-71411)

### 14. One malformed message makes the consumer fail and retry forever, and its whole partition stops moving. How do you handle poison messages?

Separate permanent errors from transient ones, retry only the transient ones with bounded backoff, and park the rest in a dead-letter topic with the error and the source offset, then commit and move on. One message that will never succeed must not block a partition.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-71222)

### 15. What must be true for a RabbitMQ message to survive a broker restart, and what do publisher confirms and quorum queues add?

The queue must be durable, the message published as persistent (`DeliveryMode: 2`), and the publisher must wait for a confirm, because only a confirm means the broker has taken the message. To survive losing the node itself, the queue must also be a quorum queue, replicated across nodes with Raft.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74610)

### 16. Find the bug: when a worker pod is killed mid-job, the RabbitMQ messages it was processing are gone, although the queue is durable and the messages persistent.

```go
func work(ctx context.Context, ch *amqp.Channel) error {
	msgs, err := ch.Consume("thumbnails", "", true, false, false, false, nil)
	if err != nil {
		return err
	}
	for d := range msgs {
		if err := render(ctx, d.Body); err != nil {
			log.Printf("render failed: %v", err)
		}
	}
	return nil
}
```

`Consume` is called with `autoAck` set to `true`, so the broker treats each message as done the moment it writes it to the socket, and deletes it. Whatever the worker was rendering, and everything buffered in `msgs`, dies with the pod. Use manual acks and `Ack` only after the work succeeds.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74611)

### 17. Several consumers read one RabbitMQ queue. Who gets which message, what happens to ordering, and when do you need a single active consumer?

Consumers on one queue compete: each message goes to exactly one of them, handed out in turn up to each consumer's prefetch limit. The queue itself stays FIFO, but parallel processing and redeliveries break the order in which work finishes; a single active consumer, or a queue per key, restores it.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74612)

### 18. Should an `OrderUpdated` event carry the whole order or only its id, and what does each choice cost the consumers?

A thin event (`order_id` and a version) only notifies, so every consumer calls the orders service back, which adds coupling, load and races. A fat event carries the state consumers need, so they work on their own, at the price of bigger messages and a payload that becomes a public contract.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74613)

### 19. Producers and consumers of an event deploy on their own schedules. How do you change the event's schema safely, and what does a schema registry check?

Make only compatible changes, in an order that keeps every running version working: add fields with defaults, and never rename, retype or reuse one. A schema registry enforces it: each new schema is registered before use, and the registry rejects it if it breaks the subject's compatibility rule.

[Full answer →](https://irbisa.com/topic/go-message-brokers/#q-74614)
