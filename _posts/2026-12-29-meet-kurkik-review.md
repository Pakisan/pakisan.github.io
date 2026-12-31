---
title: "Meet Kurkik Review: Static Analysis for Event-Driven APIs in Spring and FastStream"
description: "Static analysis for messaging code in Java, Kotlin and Python: find APIs, topology and wrong configurations in Spring and FastStream, and catch API drift on every GitHub pull request, with SARIF and MCP"
date: 2026-12-29 19:23:00 +0400
author: pakisan
categories: [Development, Tools]
tags: [Kurkik, AsyncAPI, Spring Boot, FastStream, Code Review, GitHub Actions, MCP, AI Agents]
keywords: "kurkik review, static analysis event-driven, asyncapi code review, api drift detection, kafka static analysis, spring kafka inspections, faststream inspections, github action kafka review, sarif code scanning, messaging topology from source code, mcp server kafka code, ai agent code review, jetbrains focus, kurkik"
image:
  path: /assets/assets/img/2026-12-29-meet-kurkik-review/cover.png
  alt: "Kurkik card: Catch API drift before your consumers do"
faq:
  - q: "Does my code leave my machine?"
    a: "No. Kurkik Review reads the code on your machine or CI runner and sends no code, results or telemetry. It goes online only for its license, and with an offline key it makes no request at all"
  - q: "Do I need a broker, a build or an IDE?"
    a: "No. It reads the source code directly"
  - q: "How much does it cost?"
    a: "$8 a month or $80 a year. There is a 14-day trial, and it needs no card"
  - q: "Does it work outside of GitHub?"
    a: "Yes. `kurkikr diff` and `kurkikr inspect` run locally and in any CI. The pull request comment is ready for GitHub only"
---

AI writes code faster than engineers, or even other agents, can review it. And a broken messaging API is one of the easiest things to miss:

- 🌫️ **Lost channels**: nobody knows who still reads this topic
- 🐍 **Loops**: a listener sends the message back to itself
- 🎭 **Quiet changes**: a renamed consumer group is one line in a big diff
- 🪦 **Wrong settings**: the code compiles, and the application doesn't start

**Kurkik Review** reads the source code of your Spring or FastStream project, in Java, Kotlin or Python, and shows which messaging APIs are there, how they are connected, what is configured wrong and what a pull request changes

```bash
{% raw %}curl -fsSL https://kurkik.pavelon.dev/review/install.sh | sh{% endraw %}
```

**Note:** it needs no broker, no build and no IDE. It is paid software with a 14-day trial, no card needed

## Why now

In September I wrote about [IDEA as the backend for AI coding agents on Spring Messaging](https://pavelon.dev/posts/asyncapi-jetbrains-plugin-idea-as-the-backend-for-ai-coding-agents-on-spring-messaging/). The idea was simple: an agent works better when it can ask for facts about the code, instead of guessing them from a text search. My [AsyncAPI plugin](https://plugins.jetbrains.com/plugin/15673-asyncapi) already knew these facts for messaging code, but only inside the IDE

Then two things happened

**Netflix published numbers.** In October JetBrains shared [how Netflix connected its code intelligence to coding agents](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/), Claude Code and Codex, without an open IDE. The agents were typically 20-30% more efficient in tokens and time, and correctness held steady or improved. These numbers are about the JetBrains engine, not about Kurkik. But they support the same idea: agents need precise answers about code

**JetBrains changed its strategy.** In December they [announced](https://blog.jetbrains.com/blog/2026/12/15/redefining-the-ide-intelligence-delivered-everywhere/) JetBrains Focus, a new workspace, and IDE CLI, which brings their code intelligence to the terminal and CI. The post says it directly: "The IDE, as most people think of it, is going away"

Some developers are happy with this, others are thinking about leaving. I don't want the users of my plugin to depend on that choice. So I extracted the analysis from the plugin into a standalone tool, and now it works in the terminal, in CI and with any agent that speaks MCP. If you stay in a JetBrains IDE, the plugin stays with you too

## The goals

- **See every API.** Which channels the code receives from and sends to, with payloads
- **Catch mistakes before they run.** Wrong configurations, shared consumer groups, listeners that send messages back to themselves
- **Make changes visible.** A renamed topic or a new consumer group should not hide in a big diff
- **Give the same facts to people and agents.** One analysis in the terminal, on the pull request and over MCP

## What it does

### Finds the APIs

`kurkikr apis` lists every channel per protocol, with the place in the code:

```text
{% raw %}$ kurkikr apis
kafka — Apache Kafka (84 channels)
  fulfilment.messages.public
    ⬇ receive  payload SendPublicMessageRequest
      PublicMessagesListener.java:26
  fulfilment.messages.public.replies
    ⬆ send     MessagesRouter.java:35
    ↩ reply    @SendTo{% endraw %}
```

### Draws the topology

`kurkikr topology` shows who produces and who consumes, and which channels have only one side in this project:

```text
{% raw %}$ kurkikr topology
kafka  orders.accepted       ⬆ 3  ⬇ 1
kafka  orders.created        ⬆ 0  ⬇ 3
       consumed only
kafka  fulfilment.replies    ⬆ 3  ⬇ 0
       produced only{% endraw %}
```

And `kurkikr forwards` shows messages that come in on one protocol and go out on another, for example from MQTT to Kafka

### Inspects the configuration

`kurkikr inspect` has 125 rules. They look for two kinds of mistakes: the framework refuses to start, or it starts and messages are silently lost

```text
{% raw %}$ kurkikr inspect
ERROR  PublicMessagesListener.java:21
'three' is not a number, so Spring for
Apache Kafka cannot read concurrency.
WARNING  app/nats/router.py:11
count_stock() sends to
'warehouse.stock.levels' by its reply,
which it also listens to. It receives
its own message and sends it again.{% endraw %}
```

Every finding has a severity, a file, a line and an explanation of what the framework or the broker will do. All rules, with examples and fixes, are in the [inspection catalog](https://github.com/kurkik/kurkik-review/blob/master/docs/inspections.md)

### Compares branches

`kurkikr diff` compares your code with any branch, tag or commit, and doesn't touch your working tree:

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

## How it works

1. **Read.** Kurkik Review reads the source files. It never builds or runs your code
2. **Resolve.** It finds the real channel names behind constants, `${...}` properties and router prefixes. A name that is decided at runtime is shown as written and marked unresolved, never guessed
3. **Connect.** It follows calls from a listener to a send, up to 5 hops, also across protocols
4. **Inspect.** The rules check listeners, senders and what they declare
5. **Compare.** For a diff, it scans both versions and pairs the APIs by the code that declares them, not by line numbers. So code that only moved inside its file is not reported as a change

Your code stays on your machine or CI runner

## The workflow on GitHub

The same check runs on every pull request. Add your license key as the repository secret `KURKIK_REVIEW_LICENSE_KEY`, and this file as `.github/workflows/kurkik-review.yml`:

```yaml
{% raw %}name: Kurkik Review

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  kurkik-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: kurkik/kurkik-review@master   # or a release tag
        with:
          license-key: ${{ secrets.KURKIK_REVIEW_LICENSE_KEY }}
          fail-on: new-errors{% endraw %}
```

What happens on a pull request:

1. The action compares the pull request with its target branch
2. It posts one comment with APIs that were added, removed, changed or moved, and with new and fixed findings. Later runs update the same comment
3. With `fail-on: new-errors` the job fails if the change brings an error that the target branch didn't have. With `fail-on: api-changes` it fails on any API change

You can see it on real pull requests in the demo projects, for [Spring](https://github.com/kurkik/spring-jvm-demo/pull/5) and for [FastStream](https://github.com/kurkik/fastapi-demo/pull/3)

## SARIF output

SARIF is a standard JSON format for results of static analysis. Kurkik Review writes its findings to `.kurkik-review/inspections.sarif`, so other tools can read them without a special integration

The most useful one is GitHub code scanning. The findings appear in the Security tab, and the new ones are shown right on the changed lines of the pull request. The reusable workflow turns the upload on for you:

```yaml
{% raw %}name: Kurkik Review

on:
  pull_request:
  push:
    branches: [main]

jobs:
  kurkik-review:
    permissions:
      contents: read
      pull-requests: write
      security-events: write
      actions: read         # private repositories
    uses: kurkik/kurkik-review/.github/workflows/review.yml@master   # or a release tag
    secrets:
      license-key: ${{ secrets.KURKIK_REVIEW_LICENSE_KEY }}
    with:
      fail-on: new-errors{% endraw %}
```

Keep the run on pushes to `main`: GitHub needs it to know which findings are new. Code scanning is available for public repositories, and for private ones with GitHub Code Security

## For agents

One command gives the same analysis to your agent over MCP:

```bash
{% raw %}claude mcp add kurkikr -- kurkikr mcp{% endraw %}
```

The agent can ask which APIs a service has, what happens after a message arrives, and why the service won't start. Every answer also says if it is complete, and which places in the source to read if it is not

## What it can miss

- It reads Spring and FastStream. Spring Cloud Stream and `confluent_kafka` are not supported
- Some Kotlin constructs are read incompletely
- Several services in one repository are best scanned one at a time
- Payloads are compared by type name, so a new field inside `Order` is not reported by the diff

## Questions people ask

### Does my code leave my machine?

No. Kurkik Review reads the code on your machine or CI runner and sends no code, results or telemetry. It goes online only for its license, and with an offline key it makes no request at all

### Do I need a broker, a build or an IDE?

No. It reads the source code directly

### How much does it cost?

$8 a month or $80 a year. There is a 14-day trial, and it needs no card

### Does it work outside of GitHub?

Yes. `kurkikr diff` and `kurkikr inspect` run locally and in any CI. The pull request comment is ready for GitHub only

## The series

1. **Meet Kurkik Review (you are here)**
2. [Kurkik Review for Spring](/posts/kurkik-review-spring/)
3. [Kurkik Review for FastStream](/posts/kurkik-review-faststream)
