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

This example demonstrates the simplest possible Meercat topology: a single initiator
that emits messages, a forwarder that processes them, and a sink that receives them.
```
StringInitiator ──→ StringForwarder ──→ StringSink
```

A working version of this example is available as an integration test in
`src/test/kotlin/org/sbm4j/meercat/topologies/SimpleTopologyTests.kt`,
in the test `initiator forwarder sink`.

### The messages

Meercat provides ready-to-use message classes for simple use cases.
`StringSend` and `StringBack` carry `String` values:
```kotlin
data class StringSend(override var value: String, override var sender: SendSource) 
    : SimpleSend<String>(value, sender)

data class StringBack(override val send: StringSend) 
    : SimpleBack<String>(send)
```

Similarly, `IntSend` and `IntBack` carry `Int` values:
```kotlin
data class IntSend(override var value: Int, override var sender: SendSource) 
    : SimpleSend<Int>(value, sender)

data class IntBack(override val send: SimpleSend<Int>) 
    : SimpleBack<Int>(send)
```

For your own use cases, you can create your own message classes by extending
`SimpleSend<T>` and `SimpleBack<T>` with any type `T`.

### The nodes

**StringInitiator** emits a list of string messages and waits for a `StringBack` response
for each one before moving on. Once all messages have been sent and acknowledged,
it marks itself as completed.
```kotlin
class StringInitiator(
    override val name: String,
    override var outChannel: SuperChannel,
    val sends: List<String>
) : AbstractInitiator() {

    override suspend fun run() {
        sends.forEach { value ->
            val send = StringSend(value, this)
            outChannel.sendSync<StringBack>(send)
        }
        initiatorStatus.value = NodeStatus.COMPLETED
    }
}
```

**StringForwarder** is a transparent forwarder — it simply passes each `StringSend`
message through to the next node without modifying it.
```kotlin
class StringForwarder(
    name: String,
    override var inChannel: SuperChannel,
    override var outChannel: SuperChannel
) : AbstractMiddleNode(name) {

    suspend fun processSend(send: StringSend): Any {
        return send
    }

    override suspend fun run() {
        val clazz = StringSend::class
        performSends(clazz, ::processSend)

        val backClazz = StringBack::class
        val backFlow = inChannel.getBackFlow(backClazz)
        performBacks(backClazz, backFlow)

        super.run()
    }
}
```

**StringSink** is the terminal node — it receives each `StringSend` message,
stores it, and returns a default `StringBack` response.
```kotlin
class StringSink(
    name: String,
    override var inChannel: SuperChannel
) : AbstractSinkNode(name) {

    val receivedSends: MutableList<StringSend> = mutableListOf()

    suspend fun processSend(send: StringSend): Any {
        receivedSends.add(send)
        return send.buildBack()
    }

    override suspend fun run() {
        val clazz = StringSend::class
        performSends(clazz, ::processSend)
        super.run()
    }
}
```

### Assembling and starting the topology
```kotlin
val channel1 = SuperChannel("channel1")
val channel2 = SuperChannel("channel2")

val initiator = StringInitiator("initiator", channel1, listOf("item1", "item2", "item3"))
val forwarder = StringForwarder("forwarder", channel1, channel2)
val sink = StringSink("sink", channel2)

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

The `TopologyManager` takes care of:
- Initializing all `SuperChannel` instances
- Starting all non-initiator nodes first, ensuring their collectors are ready
- Then starting the initiator nodes, triggering the message flow
- `waitCompleted()` suspends until all initiators have finished