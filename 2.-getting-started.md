## Adding Meercat to your project

Meercat is hosted on GitHub Packages, which requires authentication.
You need to create a Personal Access Token with `read:packages` permission
on your GitHub account, and set the following environment variables:

**Linux/macOS:**
```bash
export GITHUB_PACKAGE_REGISTRY_USER=yourGithubUsername
export GITHUB_PACKAGE_REGISTRY_TOKEN=yourPersonalAccessToken
```

**Windows:**
```powershell
$env:GITHUB_PACKAGE_REGISTRY_USER="yourGithubUsername"
$env:GITHUB_PACKAGE_REGISTRY_TOKEN="yourPersonalAccessToken"
```

### Gradle (Kotlin DSL)

Add the GitHub Packages repository and the dependency to your `build.gradle.kts`:
```kotlin
repositories {
    maven {
        name = "githubPackages"
        url = uri("https://maven.pkg.github.com/sandrineBeauche/meercat")
        credentials {
            username = System.getenv("GITHUB_PACKAGE_REGISTRY_USER")
            password = System.getenv("GITHUB_PACKAGE_REGISTRY_TOKEN")
        }
    }
}

dependencies {
    implementation("org.sbm4j:meercat:1.1.1")
}
```

### Gradle (Groovy DSL)
```groovy
repositories {
    maven {
        name = "githubPackages"
        url = uri("https://maven.pkg.github.com/sandrineBeauche/meercat")
        credentials {
            username = System.getenv("GITHUB_PACKAGE_REGISTRY_USER")
            password = System.getenv("GITHUB_PACKAGE_REGISTRY_TOKEN")
        }
    }
}

dependencies {
    implementation "org.sbm4j:meercat:1.1.1"
}
```

## Your first topology: Initiator → Forwarder → Sink

This example walks you through building the simplest possible Meercat topology:
a single initiator that emits messages, a forwarder that processes them, and a sink
that receives them.
```
StringInitiator ──→ StringForwarder ──→ StringSink
```

> 💡 A working version of this example is available as an integration test in
> `src/test/kotlin/org/sbm4j/meercat/topologies/SimpleTopologyTests.kt`,
> in the test `initiator forwarder sink`. Feel free to run it directly!

### Step 1 — Choose your messages

Every exchange in Meercat is built around a pair of messages: a `Send` that travels
forward through the topology, and a `Back` that travels back to the originating node.

Meercat provides ready-to-use message classes for simple use cases.
In this example we will use `StringSend` and `StringBack`, which carry `String` values:
```kotlin
data class StringSend(override var value: String, override var sender: SendSource) 
    : SimpleSend<String>(value, sender)

data class StringBack(override val send: StringSend) 
    : SimpleBack<String>(send)
```

These classes are provided by Meercat out of the box — no need to create them yourself.
For your own use cases, you can create your own message classes by extending
`SimpleSend<T>` and `SimpleBack<T>` with any type `T`.

### Step 2 — Create your nodes

Now let's create the three nodes that will exchange messages.

In Meercat, each node extends an abstract base class that handles all the plumbing
for you: coroutine lifecycle, channel initialization, error handling, and message
dispatching. All you need to do is:
- declare which type of message your node handles by calling `performSends` or `performBacks` in `run()`
- implement your business logic in a `processSend` method

`performSends` subscribes the node to a specific message type on its input channel.
Every time a message of that type arrives, it is automatically dispatched to your
`processSend` method — concurrently, in a dedicated coroutine. The abstract base class
takes care of the rest.

---

First, the **initiator**. It emits a list of string messages one by one, waiting for
a `StringBack` response for each one before moving on. Once all messages have been
sent and acknowledged, it marks itself as completed, signalling the topology that
it has no more work to do:
```kotlin
class StringInitiator(
    override val name: String,
    override var outChannel: SuperChannel,
    val sends: List<String>
) : AbstractInitiator() {

    override suspend fun run() {
        sends.forEach { value ->
            val send = StringSend(value, this)
            // sendSync sends the message and suspends until the matching Back is received
            outChannel.sendSync<StringBack>(send)
        }
        // signal that this initiator has no more work to do
        initiatorStatus.value = NodeStatus.COMPLETED
    }
}
```

---

Next, the **forwarder**. It sits in the middle of the topology and simply passes
each `StringSend` message through to the next node without modifying it.
Notice how `run()` registers two subscriptions:
- one for incoming `StringSend` messages, dispatched to `processSend`
- one for incoming `StringBack` responses, automatically forwarded back to the initiator
  by the abstract base class

Your `processSend` just returns the message unchanged — the abstract base class
detects that the result is not a `Back` and automatically forwards it to the next node:
```kotlin
class StringForwarder(
    name: String,
    override var inChannel: SuperChannel,
    override var outChannel: SuperChannel
) : AbstractMiddleNode(name) {

    suspend fun processSend(send: StringSend): Any {
        // just return the message unchanged — the base class will forward it
        return send
    }

    override suspend fun run() {
        // subscribe to StringSend messages and dispatch them to processSend
        performSends(StringSend::class, ::processSend)
        // subscribe to StringBack responses and forward them back automatically
        performBacks(StringBack::class)
        // always call super.run() last — it waits until all subscriptions are ready
        super.run()
    }
}
```

---

Finally, the **sink**. It is the terminal node — it receives each `StringSend` message,
stores it, and returns a `StringBack` response. The abstract base class automatically
sends the response back through the channel:
```kotlin
class StringSink(
    name: String,
    override var inChannel: SuperChannel
) : AbstractSinkNode(name) {

    val receivedSends: MutableList<StringSend> = mutableListOf()

    suspend fun processSend(send: StringSend): Any {
        receivedSends.add(send)
        // buildBack() creates a default StringBack response for this send
        return send.buildBack()
    }

    override suspend fun run() {
        // subscribe to StringSend messages and dispatch them to processSend
        performSends(StringSend::class, ::processSend)
        // always call super.run() last
        super.run()
    }
}
```

### Step 3 — Connect the nodes with channels

Nodes communicate through `SuperChannel` instances. Each channel connects two nodes —
think of it as the wire between them. Let's create two channels: one between the
initiator and the forwarder, and one between the forwarder and the sink:
```kotlin
val channel1 = SuperChannel("channel1")
val channel2 = SuperChannel("channel2")
```

Then instantiate your nodes, passing the appropriate channels:
```kotlin
val initiator = StringInitiator("initiator", channel1, listOf("item1", "item2", "item3"))
val forwarder = StringForwarder("forwarder", channel1, channel2)
val sink = StringSink("sink", channel2)
```

### Step 4 — Start the topology

Now let's hand everything over to the `TopologyManager`, which will orchestrate
the startup and shutdown of the entire topology:
```kotlin
val channelManager = ChannelManager()
channelManager.channels.addAll(listOf(channel1, channel2))

val topologyManager = TopologyManager(channelManager).apply {
    nodes.addAll(listOf(initiator, forwarder, sink))
}

val parentScope = CoroutineScope(Dispatchers.Default)
topologyManager.start(parentScope)?.join()
topologyManager.waitCompleted()
topologyManager.stop()
```

The `TopologyManager` takes care of everything for you:
- Initializing all `SuperChannel` instances
- Starting all non-initiator nodes first, ensuring their collectors are ready
  to receive messages before anything is sent
- Then starting the initiator nodes, triggering the message flow
- `waitCompleted()` suspends until all initiators have finished their work

And that's it — your first Meercat topology is running! 🦡