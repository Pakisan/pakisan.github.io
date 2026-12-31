---
title: "Kurkik Review for Spring: Messaging Mistakes That Compile"
description: "Shared consumer groups, handlers that are never called, refused queues and endless loops: what static analysis finds in Spring code for Kafka, RabbitMQ, Pulsar, Amazon SQS, SNS, JMS and STOMP"
date: 2026-12-30 17:09:00 +0400
author: pakisan
categories: [Development, Tools]
tags: [Kurkik, Spring Boot, Apache Kafka, RabbitMQ, Apache Pulsar, Amazon SQS, Code Review]
keywords: "spring kafka mistakes, kafkalistener same group id, duplicate consumer group kafka, rabbitlistener not receiving messages, rabbithandler not called, x-message-ttl precondition_failed, sqs fifo message group id, pulsarlistener concurrency exclusive, jmslistener concurrency, stomp convertandsend not received, spring messaging static analysis, kurkik review"
# add the cover to the assets folder, then uncomment these three lines
image:
  path: /assets/assets/img/2026-12-30-kurkik-review-spring/cover.png
  alt: "Kurkik card: Messaging mistakes that compile"
faq:
  - q: "Is Spring Cloud Stream supported?"
    a: "No. Kurkik Review reads the listeners and templates of Spring for Kafka, RabbitMQ, Pulsar, Amazon SQS, Amazon SNS, JMS and STOMP"
  - q: "Does it work with Kotlin?"
    a: "Yes, for the same protocols. Some Kotlin constructs are read incompletely, and import aliases are not followed"
  - q: "Does it read application.yml?"
    a: "Yes. Names like `${topics.orders}` are resolved from your properties. A name that no file sets is shown as written and marked unresolved"
---

Messaging code in Spring compiles, the diff looks fine, and then:

- 👥 **Two listeners share a group**: each of them sees only a part of the messages
- 🔇 **A handler is never called**: nobody reads the queue, and nothing fails
- 🐍 **A listener feeds itself**: one message is processed without end
- 🚫 **The broker refuses a queue**: because of the type of one argument

Kurkik Review finds these in the source code, in Java and Kotlin. It has 83 rules for Spring, and a few more that are shared between protocols

```bash
{% raw %}curl -fsSL https://kurkik.pavelon.dev/review/install.sh | sh
cd my-service
kurkikr inspect{% endraw %}
```

**Note:** you need a license key, and [the 14-day trial](https://kurkik.pavelon.dev/review/) gives you one without a card. What the tool does in general is in [the first post](/posts/meet-kurkik-review/)

## The application starts, but messages are lost

These are the worst, because nothing fails

### Two listeners in one consumer group

```java
{% raw %}@KafkaListener(topics = "orders", groupId = "shop")
void bill(String payload) {}

@KafkaListener(topics = "orders", groupId = "shop")
void ship(String payload) {}{% endraw %}
```

Consumers with the same group id split the partitions of a topic between them. So some orders are billed but never shipped, and others are shipped but never billed. If both methods must see every order, give them different groups:

```java
{% raw %}@KafkaListener(topics = "orders", groupId = "billing")
void bill(String payload) {}

@KafkaListener(topics = "orders", groupId = "shipping")
void ship(String payload) {}{% endraw %}
```

The two listeners can be in different classes, far from each other. Kurkik Review looks at the whole project

### A handler that is never called

```java
{% raw %}@RabbitListener(queues = "orders")
class Orders {
    void onOrder(String payload) {}
}{% endraw %}
```

There is a listener on the class, but no `@RabbitHandler` on the method. Spring AMQP doesn't complain. It registers no listener, and nobody reads the queue

### A FIFO queue without the order

```java
{% raw %}class Sender {
    private SqsTemplate sqs;
    void send(String order) { sqs.send(to -> to.queue("orders.fifo").payload(order)); }
}{% endraw %}
```

The queue is FIFO, but the send sets no message group id. `SqsTemplate` then gives every message a random one, and the order is lost. The fix is `.messageGroupId(...)`

### A message to nobody

```java
{% raw %}@Controller
class Orders {
    private SimpMessagingTemplate template;
    void send(Order order) { template.convertAndSend("/orders", order); }
}{% endraw %}
```

If the STOMP broker is configured for `/topic` and `/queue`, it doesn't handle `/orders`, and nobody receives this message. Kurkik Review reads your `MessageBrokerRegistry` configuration to know the prefixes

## The application doesn't work as configured

### Concurrency on an exclusive Pulsar subscription

```java
{% raw %}@PulsarListener(topics = "orders", concurrency = "3")
void onOrder(String payload) {}{% endraw %}
```

A Pulsar subscription is exclusive by default, and holds only one consumer. For three you need another type:

```java
{% raw %}@PulsarListener(topics = "orders", concurrency = "3", subscriptionType = SubscriptionType.Shared)
void onOrder(String payload) {}{% endraw %}
```

### A TTL that RabbitMQ refuses

```java
{% raw %}@RabbitListener(queuesToDeclare = @Queue(name = "orders",
        arguments = @Argument(name = "x-message-ttl", value = "60000")))
void onOrder(String payload) {}{% endraw %}
```

It looks right, but `@Argument` sends the value as a `String` by default, and RabbitMQ takes a TTL only as an integer. The queue is refused with `PRECONDITION_FAILED`. Add the type:

```java
{% raw %}@Argument(name = "x-message-ttl", value = "60000", type = "java.lang.Integer"){% endraw %}
```

### Swapped bounds in JMS

```java
{% raw %}@JmsListener(destination = "orders", concurrency = "10-5")
void onOrder(String payload) {}{% endraw %}
```

Spring JMS doesn't refuse this. Its default container ignores the upper bound and always runs 10 consumers

## The serpent that eats its own tail

```java
{% raw %}@KafkaListener(topics = "partner.sync")
void onMessage(String payload) {
    kafkaTemplate.send("partner.sync", payload);
}{% endraw %}
```

The listener receives its own message and sends it again, without end, unless a condition in the code stops it. In a real project the send is rarely in the same method. It is in a service, which is called by another service. Kurkik Review follows the calls up to 5 hops

## Names behind constants and properties

In Spring projects the topic is often not a string in the annotation:

```java
{% raw %}@KafkaListener(topics = "${topics.orders}")
void onOrder(String payload) {}{% endraw %}
```

Kurkik Review reads constants and your application properties, so it shows the real topic. This matters in a diff too: if somebody changes `topics.orders` in `application.yml` and doesn't touch the listener, the pull request still gets "changed: channels"

If the value isn't in the project, the name is shown as written and marked unresolved. The inspections stay silent about it, because they don't guess

## What a pull request shows

```text
{% raw %}$ kurkikr diff --base origin/main
1 added, 0 removed, 2 changed
findings 3 new, 0 fixed
+ kafka receive fulfilment.orders.refunded
~ kafka receive notifications.messages.public
    concurrency: null → "three"
~ kafka receive orders.messages.public
    group: "orders-public-replier"
         → "orders-public-router"{% endraw %}
```

Look at the last change. A renamed consumer group is one small line in a code review. But for Kafka it is a new group, without the offsets of the old one. It can skip messages or read the topic from the beginning, depending on `auto.offset.reset`

On GitHub the same report is a comment on the pull request. Here are examples from the demo project:

- [announce returned and delayed shipments](https://github.com/kurkik/spring-jvm-demo/pull/5)
- [tell fulfilment about cancelled orders](https://github.com/kurkik/spring-jvm-demo/pull/4)
- [stop listening for paid orders](https://github.com/kurkik/spring-jvm-demo/pull/1)

The workflow file and the SARIF output for GitHub code scanning are in [the first post](/posts/meet-kurkik-review/)

## In your IDE

If you work in IntelliJ IDEA, the [AsyncAPI plugin](https://plugins.jetbrains.com/plugin/15673-asyncapi) highlights these mistakes while you write. Its inspections are free, and cover Kafka, Pulsar, SQS, SNS and JMS. The RabbitMQ, STOMP and loop checks are only in Review today, and will come to the plugin in a new version

## What it can miss in Spring

- Spring Cloud Stream is not supported
- A send is recognised by the declared type of its template, so a template from an untyped factory or a `var` is missed
- RabbitMQ queues, exchanges and bindings declared as a `@Bean` are not checked, only those in annotations
- Some Kotlin constructs are read incompletely, and import aliases are not followed

## Other situations

- [All Spring rules, with examples and fixes](https://github.com/kurkik/kurkik-review/blob/master/docs/inspections.md#spring)
- [Setup of the GitHub Action](https://github.com/kurkik/kurkik-review/blob/master/docs/github-action.md)
- [MCP for AI agents](https://github.com/kurkik/kurkik-review/blob/master/docs/mcp.md)

## Questions people ask

### Is Spring Cloud Stream supported?

No. Kurkik Review reads the listeners and templates of Spring for Kafka, RabbitMQ, Pulsar, Amazon SQS, Amazon SNS, JMS and STOMP

### Does it work with Kotlin?

Yes, for the same protocols. Some Kotlin constructs are read incompletely, and import aliases are not followed

### Does it read application.yml?

Yes. Names like `${topics.orders}` are resolved from your properties. A name that no file sets is shown as written and marked unresolved

## The series

1. [Meet Kurkik Review](/posts/meet-kurkik-review/)
2. **Kurkik Review for Spring (you are here)**
3. [Kurkik Review for FastStream](/posts/kurkik-review-faststream)
