# Meercat

Meercat is a lightweight Kotlin library for building typed, bidirectional messaging topologies. It provides a clean abstraction over Kotlin coroutines and Flow, letting you focus on your business logic rather than the plumbing of asynchronous communication.

---

## Origin

Meercat did not start as a library. It emerged gradually from the development of [KtScraping](https://github.com/...), a Kotlin scraping framework inspired by Python's Scrapy. As the complexity of KtScraping's pipelines grew, a recurring set of patterns crystallized into what became Meercat — a general-purpose foundation for any application that needs structured, asynchronous message flows.

---

## Core Idea

In Meercat, a **topology** is a graph of **nodes** connected by **channels**. Each node has a well-defined role:

| Node type | Interfaces | Role |
|---|---|---|
| **Source** | `Initiator`, `SendSource` | Autonomously initiates message exchanges and receives responses |
| **Consumer** | `SendConsumer` | Receives messages, processes them, and sends back a response |
| **Forwarder** | `SendForwarder`, `BackForwarder` | Sits between nodes, transforming messages or responses as they pass through |
| **Combinator** | `Barrier`, `BackDispatcher` | Merges multiple input branches into a single output |
| **Propagator** | `Router`, `Broadcast` | Fans a single input out to multiple output branches |

Messages flow in two directions:

- ➡️ **Forward**: a `Send` message travels from a source towards a consumer.
- ⬅️ **Backward**: a `Back` response travels back to the originating source, carrying the processing result and any errors that occurred along the way.

---

## Design Philosophy

Meercat is deliberately minimal. It does not require any external infrastructure — no broker, no serialization framework, no configuration files. It is purely in-process, built entirely on Kotlin coroutines and Flow, and feels natural to any Kotlin developer.

Key principles:

- **Typed**: every node, every channel, every message is fully typed.
- **Bidirectional**: responses are first-class citizens, not an afterthought.
- **Error-aware**: errors are carried transparently in `Back` responses through the entire topology, all the way back to the originating source.
- **Lightweight**: no external dependencies, no infrastructure, no boilerplate.
- **Composable**: nodes can combine multiple behaviours through Kotlin interface delegation, allowing a single node to act as a `Barrier` for some messages and a `BackDispatcher` for others.

---

## Why "Meercat"?

Meerkats are small, highly social animals known for their sophisticated communication networks and coordinated teamwork — each individual plays a specific role in the colony. Meercat the library works the same way: small, focused nodes, each with a clear responsibility, communicating in a coordinated and structured fashion.

> *And yes, a certain 8-year-old who thinks she is a meerkat may have had some influence on the name.* 🦡

---

## What's Next?

- [Getting Started](getting-started.md) — set up your first topology in minutes
- [Core Concepts](core-concepts.md) — understand nodes, channels, and message flow
- [Node Types](node-types.md) — a guide to every node type in Meercat
- [Advanced Patterns](advanced-patterns.md) — combining behaviours, barriers, and broadcast topologies

