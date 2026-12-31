---
title: "Kurkik Review for FastStream: Messaging Mistakes Python Will Not Tell You About"
description: "Forgotten routers, wrong wildcards and subscribers that feed themselves: what static analysis finds in FastStream code for Kafka, RabbitMQ, MQTT, NATS and Redis, without a broker"
date: 2026-12-31 15:38:00 +0400
author: pakisan
categories: [Development, Tools]
tags: [Kurkik, FastStream, Python, Apache Kafka, RabbitMQ, MQTT, NATS, Redis, Code Review]
keywords: "faststream, faststream kafka, faststream router not working, faststream subscriber not receiving messages, faststream include_router, faststream setuperror, faststream nats pull subscriber, faststream redis stream consumer group, mqtt wildcard subscription, python event-driven static analysis, asyncapi python, kurkik review"
# add the cover to the assets folder, then uncomment these three lines
image:
  path: /assets/assets/img/2026-12-31-kurkik-review-faststream/cover.png
  alt: "Kurkik card: Mistakes Python will not tell you about"
faq:
  - q: "Do I need Python or the project dependencies on the CI runner?"
    a: "No. Kurkik Review reads the source files and never imports or runs them"
  - q: "Does it read confluent_kafka code?"
    a: "No. It reads FastStream code. A file that uses `confluent_kafka` directly is not supported"
  - q: "Are tests checked?"
    a: "No. Test files, build output and virtualenvs are left out"
---

A FastStream service starts, the logs are clean, and no message arrives:

- 🔌 **A forgotten router**: no broker includes it, so its subscribers never start
- 🃏 **A wildcard in the wrong place**: the broker rejects the subscription
- 🐍 **A subscriber that feeds itself**: its own answer matches its own pattern
- 🧩 **Options that don't fit together**: `SetupError` at startup

Kurkik Review finds these in the source code of [FastStream](https://github.com/ag2ai/faststream) projects, for Kafka, RabbitMQ, MQTT, NATS and Redis. It doesn't import or run your code, so you need no virtualenv and no broker

```bash
{% raw %}curl -fsSL https://kurkik.pavelon.dev/review/install.sh | sh
cd my-service
kurkikr inspect{% endraw %}
```

**Note:** you need a license key, and [the 14-day trial](https://kurkik.pavelon.dev/review/) gives you one without a card. What the tool does in general is in [the first post](/posts/meet-kurkik-review/)

## Nothing starts it, and nothing reports it

My favourite one:

```python
{% raw %}router = KafkaRouter()

@router.subscriber("orders")
async def on_order(body: str): ...{% endraw %}
```

The subscriber is fine. But if no broker includes this router, FastStream never starts it. The application runs, the logs are clean, and the messages stay in Kafka. One line is missing:

```python
{% raw %}broker.include_router(router){% endraw %}
```

The same happens with a second broker that was forgotten in the application:

```python
{% raw %}app = FastStream(broker)
legacy = KafkaBroker("old:9092")

async def send():
    await legacy.publish("body", "orders")  # IncorrectState: please connect broker first{% endraw %}
```

Kurkik Review checks this for all five protocols

## Mistakes by protocol

### Kafka: a topic and a pattern

```python
{% raw %}@kafka.subscriber("orders", pattern="orders-.*")
async def on_order(body: str): ...{% endraw %}
```

A subscriber takes topics, `pattern=` or `partitions=`, but only one of them. FastStream refuses this at startup

### RabbitMQ: a quorum queue that isn't durable

```python
{% raw %}jobs = RabbitQueue("jobs", queue_type=QueueType.QUORUM, durable=False){% endraw %}
```

A quorum queue is always durable, so FastStream raises `SetupError`. Remove `durable=False`, or use a classic queue

### MQTT: a wildcard in the middle

```python
{% raw %}@mqtt.subscriber("sensors/#/temp")
async def on_message(body: str): ...{% endraw %}
```

`#` matches all remaining levels, so it must be the last one. The broker rejects the subscription. To match one level, use `sensors/+/temp`

### NATS: a pull subscriber without a stream

```python
{% raw %}@nats.subscriber("orders.created", pull_sub=True)
async def on_message(body: str): ...{% endraw %}
```

A JetStream pull subscriber needs `stream=`:

```python
{% raw %}@nats.subscriber("orders.created", pull_sub=True, stream="orders")
async def on_message(body: str): ...{% endraw %}
```

### Redis: a group without a consumer

```python
{% raw %}jobs = StreamSub("jobs", group="workers"){% endraw %}
```

A consumer group in Redis Streams needs a consumer name too. The fix is `StreamSub("jobs", group="workers", consumer="one")`

## Router prefixes

A subscriber on a router doesn't show its full name:

```python
{% raw %}from faststream.nats import NatsRouter

router = NatsRouter(prefix="warehouse.")

@router.subscriber("")
async def on_message(body: str): ...{% endraw %}
```

The real subject here is `warehouse.`, with an empty token at the end, and NATS rejects it. You see it only if you put the prefix and the subject together. Kurkik Review does this for every subscriber and publisher on a router, also when the router is included with one more prefix

## A subscriber that feeds itself

```python
{% raw %}@nats.subscriber("partner.stock.*")
@nats.publisher("partner.stock.levels")
async def on_message(body: dict) -> dict: ...{% endraw %}
```

Two decorators, and both look right. But `partner.stock.levels` matches `partner.stock.*`, so the function receives its own answer and publishes it again, without end. Kurkik Review compares the wildcards in the same way as the broker does: `*` and `>` in NATS, `+` and `#` in MQTT, patterns in Redis

## Bridges between protocols

FastStream makes it easy to receive from one broker and publish to another. After some time it is hard to say where the messages go. `kurkikr forwards` shows it:

```text
{% raw %}$ kurkikr forwards
mqtt sensors/+/readings
  → kafka readings        ⚡ cross-protocol
kafka device-commands
  → mqtt devices/commands ⚡ cross-protocol
redis orders [list]
  → kafka invoices        ⚡ cross-protocol{% endraw %}
```

## Review for the whole team

The GitHub Action from [the first post](/posts/meet-kurkik-review/) works for Python without changes: no Python on the runner, no dependencies to install. Here it is on the FastStream demo project:

- [a reporting broker that nothing starts](https://github.com/kurkik/fastapi-demo/pull/3)
- [a removed checkout listener](https://github.com/kurkik/fastapi-demo/pull/2)
- [two wrongly renamed NATS subjects](https://github.com/kurkik/fastapi-demo/pull/1)

If a part of your services is on Spring, they get the same commands and the same comment on the pull request

## With your agent

```bash
{% raw %}claude mcp add kurkikr -- kurkikr mcp{% endraw %}
```

Then ask it to review the messaging code of the service. On [the Review page](https://kurkik.pavelon.dev/review/) there is a recorded example on a demo FastStream project: the agent reported 37 problems, 34 found by the rules and 3 by reading the code

## In PyCharm

The [AsyncAPI plugin](https://plugins.jetbrains.com/plugin/15673-asyncapi) has inspections for FastStream too, one set per protocol, and they are free. PyCharm needs nothing else. In other JetBrains IDEs you also need the Python plugin

## What it can miss in FastStream

- Brokers and routers must be assigned at the module level, and class-based handlers are not read
- A shared Kafka group id is reported for Spring only
- `confluent_kafka` used directly is not supported
- Settings fields and f-strings are not followed by the inspections

## Other situations

- [All FastStream rules, with examples and fixes](https://github.com/kurkik/kurkik-review/blob/master/docs/inspections.md#faststream)
- [Setup of the GitHub Action](https://github.com/kurkik/kurkik-review/blob/master/docs/github-action.md)
- [MCP for AI agents](https://github.com/kurkik/kurkik-review/blob/master/docs/mcp.md)

## Questions people ask

### Do I need Python or the project dependencies on the CI runner?

No. Kurkik Review reads the source files and never imports or runs them

### Does it read confluent_kafka code?

No. It reads FastStream code. A file that uses `confluent_kafka` directly is not supported

### Are tests checked?

No. Test files, build output and virtualenvs are left out

## The series

1. [Meet Kurkik Review](/posts/meet-kurkik-review/)
2. [Kurkik Review for Spring](/posts/kurkik-review-spring/)
3. **Kurkik Review for FastStream (you are here)**

Which FastStream mistake cost you the most time? Tell me, and I will try to add a check for it
