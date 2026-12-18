---
type: concept
domain: Data
level: intermediate
tags: [concept, data, messaging]
updated: 2026-12-18
---

# Kafka

> A distributed, durable log of events. Producers append messages to **topics**; topics are split into **partitions**; consumers read at their own pace, tracking their **offset**, in **consumer groups** that share the work.

## Why it matters
Kafka decouples systems: the producer doesn't know who reads, readers can replay history, a slow consumer doesn't slow the producer. It's the backbone of event-driven architectures and data pipelines in many companies.

## How it works
- A **topic** is a set of append-only partitions; order is guaranteed *within* a partition (choose the **key** so related events share one).
- Messages stay for the **retention** time/size, read or not.
- **Consumer group**: each partition is read by one consumer of the group → parallelism up to the partition count. **Lag** = how far behind a group is.
- **Brokers** store partitions; **replication** copies them for fault tolerance.
- **KRaft**: Kafka's own consensus for metadata (replaced ZooKeeper).
- **Listeners**: the addresses a broker *listens* on vs **advertised** ones it tells clients to use — the classic source of connection bugs.

## In our projects
- Strimzi runs one combined broker and controller in KRaft mode, `kafka-combined-0`, on the worker, with a 10 GB volume and replication factor 1 ([[Homelab data]], [[Operator]]).
- One listener: `kafka-kafka-bootstrap.kafka.svc:9092`, inside the cluster only, with SCRAM-SHA-512. Each app gets a `KafkaUser` with exactly the ACLs its `kafka:` entry in the apps registry asks for, and its password in `<app>-kafka`.
- Topics are declared in the `kafka` chart: `notifications` (3 partitions, 7 days) and `notifications.dlq` (1 partition, 30 days).
- [[Tasker]] writes `notifications` through an outbox ([[Transactional outbox]]); [[Notification service]] reads them as consumer group `notification-service`, each event a CloudEvents JSON carrying its whole body ([[Event-carried state transfer]]), and sends the unreadable ones to `notifications.dlq`.
- Read a topic as an app would: `make kafka-consume TOPIC=<topic> APP=<app>` ([[Homelab - Use Kafka]]).
- Kafka is not backed up: topics are a transport, and the services keep the record in PostgreSQL.

## Pitfalls we met
- Kubernetes' Service env variables (`KAFKA_PORT=…`) can be read as Kafka settings by an image → `enableServiceLinks: false`.
- An app without a `kafka:` entry has no user, so it can't even connect: adding a topic to an app is a change to the apps registry, not just to its code.

## Check yourself
1. Why can't a consumer group with 5 consumers go faster than one with 3 on a 3-partition topic?
> [!success]- Answer
> Each partition is read by one consumer of the group at a time. Three partitions keep three consumers busy, and the other two sit idle. More parallelism needs more partitions.
2. Explain listeners vs advertised listeners. Why does a laptop on the tailnet not reach our Kafka?
> [!success]- Answer
> A listener is the address the broker binds to; the advertised address is what it tells clients to connect to next. Ours listens and advertises inside the cluster only, as `kafka-kafka-bootstrap.kafka.svc:9092`, a name a laptop can't resolve or reach. Reading a topic goes through the cluster: `make kafka-consume` runs the consumer inside the broker's pod.

## Go further
- [Kafka introduction](https://kafka.apache.org/intro), [documentation](https://kafka.apache.org/documentation/).
- [Kafka listeners explained](https://www.confluent.io/blog/kafka-listeners-explained/) (Robin Moffatt).
