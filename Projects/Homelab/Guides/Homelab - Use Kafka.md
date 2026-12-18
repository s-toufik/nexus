---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Use Kafka

> List topics and read what an app sees.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Topics
1. `kubectl --context homelab -n kafka get kafkatopics`

## 2. Read a topic as an app
1. Run:
   - `make kafka-consume TOPIC=<topic> APP=<app>`
   - raw: `kubectl --context homelab -n kafka get secret kafka-user-<app> -o jsonpath='{.data.password}' | base64 -d | kubectl --context homelab -n kafka exec -i kafka-combined-0 -- sh -ec 'config=/tmp/consumer-$$.properties; printf "security.protocol=SASL_PLAINTEXT\nsasl.mechanism=SCRAM-SHA-512\nsasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required username=\"<app>\" password=\"%s\";\n" "$(cat)" > $config; /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --consumer.config $config --topic <topic> --from-beginning --timeout-ms 10000'`
2. Check: the messages print, then it stops after 10 seconds of silence.

## If it goes wrong
- `TopicAuthorizationException`: the app's `kafka.read` doesn't list the topic.

## Why it works
- [[Homelab data]] — topics, users, ACLs.
- [[Kafka]].
