# Core Concepts

Meercat is built around a simple but powerful idea: **structured, typed messaging 
between nodes, with native support for bidirectional exchanges**.

Most messaging libraries treat communication as a one-way street — you emit an event,
and somewhere downstream something reacts to it. Meercat does not impose a different
model — it embraces one-way messaging just as well. What it adds is the ability to
**optionally wait for a response** without having to wire up callbacks, manage shared
state, or coordinate responses manually.

When a node sends a message and expects a response, Meercat handles the entire
round-trip for you. The sender simply calls `sendSync` and suspends until the matching
`Back` response comes back — however complex the topology in between may be. If no
response is needed, the node can just `send` and move on. The choice is yours, message
by message.

This design choice has deep consequences. Errors, status information, and results can
flow back naturally to where they are needed. Complex topologies — with branching,
merging, routing, and synchronisation — can be expressed cleanly and safely, because
the structure of the data flow is explicit and typed.

Meercat topologies are graphs of **nodes** connected by **channels**. Each node has
a well-defined role: some nodes initiate exchanges, some process and forward messages,
some aggregate responses from multiple branches. The abstract base classes provided
by Meercat handle all the coroutine plumbing — lifecycle, subscriptions, error 
propagation, concurrent processing — so that you can focus entirely on your business
logic.

The sections below walk you through each of these concepts in detail.
## The big picture

A Meercat topology is a directed graph of nodes connected by channels. Messages flow
forward through the graph from left to right, and responses flow back in the opposite
direction. This is the core mental model you need to keep in mind when designing
a topology.
```
Initiator ──→ Node A ──→ Node B ──→ Node C
    ←──────────────────────────────────────
```

At one end of the graph sits one or more **Initiator** nodes. An initiator is the
only node that can start an exchange by itself — it emits messages without being
triggered by another node. When all initiators have finished their work, the topology
is considered complete.

At the other end sit the terminal nodes — **Sink** nodes that receive messages,
process them, and send a response back. Between the initiators and the sinks, you
can compose as many intermediate nodes as you need: forwarders, routers, broadcasters,
barriers, dispatchers.

Every exchange follows the same lifecycle:
1. The initiator emits a `Send` message and suspends, waiting for a response
2. The message travels forward through the topology, node by node
3. Each node processes the message and either forwards it or short-circuits with a response
4. The terminal node builds a `Back` response and sends it back
5. The `Back` travels back through the topology towards the initiator
6. The initiator receives the `Back` and resumes

This lifecycle is enforced by Meercat at every level. You never have to manage it
manually — the abstract base classes and the `TopologyManager` take care of it for you.

What makes Meercat powerful is that this simple model composes naturally. You can
branch the topology with a **Router**, fan out to multiple branches with a **Broadcast**,
synchronise multiple branches with a **Barrier**, or dispatch responses back to the
correct originating branch with a **BackDispatcher**. Each of these patterns is just
a node with a specific role — they all follow the same bidirectional messaging contract.

The result is a topology that is explicit, typed, and easy to reason about — no matter
how complex it gets.