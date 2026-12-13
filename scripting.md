# Gadgets & Gizmos Library Scripting

The scripting APIs let compatible Lua hosts use your devices and native functions. They also supply sessions and storage when your mod hosts a computer of its own.

The shared APIs are in `script`. A LuaJ host can use them without CC:Tweaked.

## Contents

- [Device Bindings](#device-bindings)
- [Native Functions](#native-functions)
- [Lua Ports](#lua-ports)
- [Hosting a Session](#hosting-a-session)
- [Files and Media](#files-and-media)
- [Terminal Input](#terminal-input)
- [Network Requests](#network-requests)
- [Device Catalogues and Calls](#device-catalogues-and-calls)
- [Session and Engine Contracts](#session-and-engine-contracts)
- [Port Declaration Tools](#port-declaration-tools)
- [Authorized File Roots and Volumes](#authorized-file-roots-and-volumes)
- [Source Editing and Persistence](#source-editing-and-persistence)
- [Terminal Frames and Previews](#terminal-frames-and-previews)
- [WebSockets and Network Policy](#websockets-and-network-policy)
- [Practice Computers and Additional Bindings](#practice-computers-and-additional-bindings)

## Device Bindings

Implement `ScriptPeripheralBinding` for a device, or extend `ScriptBlockPeripheral<T>` for an existing block entity. Register a factory during common setup:

```java
ScriptPeripheralRegistry.register(
        ResourceLocation.fromNamespaceAndPath("yourmod", "machine"), 100,
        (target, side) -> deviceFactory.apply(target));
```

Here `deviceFactory` returns a binding only for supported blocks and null otherwise. The host discovers the target, resolves its binding, and publishes it in its script device catalogue. Registration does not by itself install a native CC peripheral capability on that block.

In the binding, expose only the intended methods:

```java
@ScriptFunctionBinding(mainThread = true)
@ScriptMethodDoc(name = "getStatus", signature = "getStatus(): string",
        description = "Returns the machine's current status")
public String getStatus() {
    return status.get();
}
```

`status` is the binding's supplier reading its existing machine. The host must honor the main-thread policy for world-facing calls. A block binding can use `requireTarget()` before reading its native state.

`bindMethods(ScriptMethods)` adds conditional or explicit calls. `ScriptMethods.data(target)` also exposes the same typed data ports used by graph Get/Set Data.

From Lua, after a host exposes your type:

```lua
local machine = peripheral.find("yourmod_machine")
assert(machine, "Expose a machine first")
print(machine.getStatus())
```

Wrapped methods use dot calls because the target is already bound. Keep `getType()` stable and include a method's help with its implementation.

## Native Functions

`ScriptEnvironment` supplies globals/modules as ordinary values and `ScriptCallable` functions. For example, return this environment from your `ScriptHost.environment()`:

```java
ScriptCallable twice = args -> {
    if (args.size() != 1 || !(args.getFirst() instanceof Number value)) {
        return CompletableFuture.failedFuture(new IllegalArgumentException("Expected a number"));
    }
    return CompletableFuture.completedFuture(new Object[] { value.doubleValue() * 2 });
};
return CompletableFuture.completedFuture(new ScriptEnvironment(Map.of(),
        Map.of("yourmod.math", Map.of("double", twice))));
```

The script can then call it:

```lua
local maths = require("yourmod.math")
print(maths.double(4))
```

This callable performs a calculation. A callable reading/changing a world needs the host's game-thread dispatch before completing its future. Validate finite values/ranges when they control a machine.

## Lua Ports

In a graph-backed computer, declare the ports your script uses:

```lua
node.addInputPort("value")
node.addOutputPort("result")
node.addExecIn("run")
node.addExecOut("done")

execEvent.on("run").run = function()
    outputs.result = (tonumber(inputs.value) or 0) * 2
    execEvent.pulse("done")
end
```

The host reconciles declarations into its schema and forwards the `run` pulse. Literal declarations can be discovered without executing source. Dynamic declarations also need the runtime port-change path.

Use `ScriptPorts.reconcile` when source changes, keeping script-owned and manually authored ports separate. Handle renamed/removed wires with the resulting schema.

`ScriptExecPulse` carries the output snapshot at that pulse. Poll it when execution timing matters instead of waiting only for the final result. Set `node.persistentOutputs = true` when outputs should survive between invocations; this is separate from saving files.

## Hosting a Session

Your `ScriptHost` supplies existing devices, files, output, and world calls. Create a session collection for that owner:

```java
var sessions = new ScriptSessions(server,
        id -> LuaJRuntimes.create(id, host));
sessions.register("main", source,
        Map.of("value", GraphValue.number(4)), Map.of("result", "number"),
        true, Set.of("run"), Set.of("done"));
```

Here `source` is the Lua above and `host` is your implementation. Tick and pulse from the owning server lifecycle:

```java
sessions.pulse("main", "run");
sessions.tick((key, result) -> {
    if (!result.valid()) errors.accept(result.error());
});
```

`errors` is your error-report callback. Tick continuously; a single pulse does not replace the computer's lifecycle. Source/schema revisions discard stale completions.

Close the collection when its owner is removed. LuaJ runtime selection stays behind `LuaJRuntimes`; do not pass interpreter objects between runtime loaders.

## Files and Media

[ScriptFileStorage](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptFileStorage.java) is the common filesystem boundary:

| Store | Use |
| --- | --- |
| [ScriptMemoryStorage](#api-scriptmemorystorage) | Isolated writable prototype/preview. |
| [ScriptDirectoryStorage](#api-scriptdirectorystorage) | Persistent checked directory with a quota. |
| [ScriptMountedStorage](#api-scriptmountedstorage) | Volumes under mount paths. |
| [ScriptPooledStorage](#api-scriptpooledstorage) | Physical disks exposed as one tree/quota. |
| [PortableMedia](#api-portablemedia) | Item disk identity with files retained by the world. |

<a id="api-scriptmemorystorage"></a>
<details>
<summary>ScriptMemoryStorage — usage and parameters</summary>

Capacity is bytes and the path is relative to this virtual store. The source is your program string. This is isolated writable storage; attach it to a preview/host and handle `IOException`. Contents do not become persistent merely because the script has a file API.

```java
var files = new ScriptMemoryStorage(64 * 1024);
files.write("start.lua", source.getBytes(StandardCharsets.UTF_8));
```

Calls and parameter types (`script`):

```text
ScriptMemoryStorage(long capacity)
long capacity()
long used()
boolean exists(String path)
boolean directory(String path)
boolean readOnly(String path)
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptMemoryStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptMemoryStorage.java)

</details>

<a id="api-scriptdirectorystorage"></a>
<details>
<summary>ScriptDirectoryStorage — usage and parameters</summary>

`volumeDirectory` is a server-selected `Path` for this volume and capacity is bytes. Paths passed to file operations are virtual paths relative to that root. Handle I/O/quota failures and retain the unsaved edit; use the host’s save directory, not an unrestricted client path.

```java
var files = new ScriptDirectoryStorage(volumeDirectory, 1024 * 1024);
files.write("start.lua", bytes);
```

Calls and parameter types (`script`):

```text
ScriptDirectoryStorage(Path root, long capacity) throws IOException
ScriptDirectoryStorage(DirectoryRoot root, long capacity)
long capacity()
void capacity(long value)
java.util.Optional<Path> localPath(String path) throws IOException
Location location(String path)
boolean exists(String path) throws IOException
boolean directory(String path) throws IOException
boolean readOnly(String path) throws IOException
List<Entry> list(String path) throws IOException
long used() throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
DirectoryRoot.java.util.Optional<Path> existing() throws IOException
DirectoryRoot.Path create() throws IOException
DirectoryRoot.default void written() throws IOException
DirectoryRoot.default void discardEmpty() throws IOException
```

[Source: ScriptDirectoryStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptDirectoryStorage.java)

</details>

<a id="api-scriptmountedstorage"></a>
<details>
<summary>ScriptMountedStorage — usage and parameters</summary>

The root and disk implement `ScriptFileStorage`; the mount name is one protected virtual boundary. Retain the combined store with the computer. Removal/availability must be checked on the live disk wrapper rather than continuing to use an old detached writable copy.

```java
var files = new ScriptMountedStorage(rootStorage)
        .mount("disk", diskStorage);
byte[] program = files.read("disk/start.lua");
```

Calls and parameter types (`script`):

```text
ScriptMountedStorage(ScriptFileStorage root)
ScriptMountedStorage mount(String name, ScriptFileStorage storage)
Location location(String path) throws IOException
java.util.Optional<java.nio.file.Path> localPath(String path) throws IOException
<T> T access(String path, Operation<T> operation) throws IOException
boolean exists(String path) throws IOException
boolean directory(String path) throws IOException
boolean readOnly(String path) throws IOException
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptMountedStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptMountedStorage.java)

</details>

<a id="api-scriptpooledstorage"></a>
<details>
<summary>ScriptPooledStorage — usage and parameters</summary>

`disks` is an ordered list of physical `ScriptFileStorage` volumes. The long reservation supplier accounts for other data sharing the quota. The pool keeps whole files on disks; call capacity/used/free-space through this logical view rather than adding the same shared reservation per disk.

```java
var files = new ScriptPooledStorage(disks, () -> reservedBytes);
```

Calls and parameter types (`script`):

```text
ScriptPooledStorage(List<ScriptFileStorage> disks) throws IOException
ScriptPooledStorage(List<ScriptFileStorage> disks, java.util.function.LongSupplier reserved) throws IOException
List<ScriptFileStorage> disks()
java.util.function.LongSupplier reservation()
long reserved()
long capacity()
long used() throws IOException
long fileUsed() throws IOException
Location location(String path) throws IOException
<T> T access(String path, Operation<T> operation) throws IOException
Optional<Path> localPath(String path) throws IOException
boolean exists(String path) throws IOException
boolean directory(String path) throws IOException
boolean readOnly(String path) throws IOException
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptPooledStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptPooledStorage.java)

</details>

<a id="api-portablemedia"></a>
<details>
<summary>PortableMedia — usage and parameters</summary>

The stack is the actual removable medium; `id` resolves/retains its item identity. Open its world-owned files with a byte quota on the server and handle `IOException`. Keep that ID when moving the same disk; an independent copy needs an independent identity.

```java
UUID diskId = PortableMedia.id(stack);
var files = PortableMedia.open(server, diskId, capacityBytes);
```

Calls and parameter types (`script`):

```text
static UUID id(ItemStack stack)
static boolean matches(ItemStack stack, UUID id)
static String label(ItemStack stack)
static String customLabel(ItemStack stack)
static void label(ItemStack stack, String label)
static synchronized ScriptDirectoryStorage open(MinecraftServer server, UUID id, long capacity) throws IOException
static synchronized ScriptDirectoryStorage open(MinecraftServer server, UUID id, long capacity, ScriptMediaDirectories.Kind kind) throws IOException
```

[Source: PortableMedia.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/PortableMedia.java)

</details>

For a short file example:

```java
var files = new ScriptMemoryStorage(64 * 1024);
files.mkdir("programs");
files.write("programs/start.lua", "print('Ready')\n".getBytes(StandardCharsets.UTF_8));
byte[] sourceBytes = files.read("programs/start.lua");
```

Supply the live store from `ScriptHost.fileStorage()`. Use a save-owned directory for persistence, not a client-selected path. Storage operations can throw `IOException`; retain the user's edit when a save fails.

`ScriptFiles.path` validates virtual paths. `ScriptStorageCapacity` reports quotas. Pools keep whole files on their physical disks; a shared reservation can account for other host data using that quota.

`PortableMedia.id(stack)` identifies a disk. Keep that identity when moving the same item. Labels use `PortableMedia.label`; the file contents stay in the world's media storage.

## Terminal Input

`ScriptTerminal` supplies a display snapshot. `ScriptInput` converts a validated gesture to an event using the terminal's actual dimensions. Send it to the existing session rather than creating another computer during render.

`ScriptTerminalOs` supports a retained shell around a launched program. The owning host keeps its input and close policy.

## Network Requests

`ScriptHttp` performs bounded asynchronous requests using the LuaJ server policy from `config.LuaNetworkConfig`:

```java
var request = new ScriptHttp.Request(url, "GET", "", Map.of());
var response = ScriptHttp.request(request, LuaNetworkConfig.policy());
```

`url` is the requested address. Handle the returned stage, response code, and failure. Its continuation is not automatically on the game thread.

`ScriptWebSocket.open` supplies a bounded socket owner with `poll`, `send`, and `close`. Poll through the computer host and close it when the session ends. Native CC sessions use CC:Tweaked's own network settings.

## Device Catalogues and Calls

`ScriptDevice` describes one host-owned device: its name, primary/additional types, aliases, stable references, and method names. `catalog()` supplies the public peripheral description used by clients. Keep the reference stable while the device moves; keep side aliases relative to the computer's current orientation.

`ScriptPeripheralSides.adjacent(level, pos, front)` resolves loaded neighbours and their side aliases. A host should not invent a second independent device just because the same target is visible under a side alias and a saved name.

[ScriptMethods](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptMethods.java) binds the actual callable surface. For a conditional method in your binding's `bindMethods` implementation:

```java
methods.bind("getTemperature", args -> new Object[] { temperature.getAsDouble() });
```

Here `temperature` is your supplier. Bind only when the target supports it. Annotation-based binding and explicit methods share this intended list; they do not expose every Java method on the target.

| Contract | Supply |
| --- | --- |
| [ScriptPeripheralBinding.getType/getAdditionalTypes](#api-scriptperipheralbinding) | Stable device type names used by discovery. |
| [getTarget](#api-table-1-gettarget) and binding equality | The actual target identity, so wrappers can recognize the same device. |
| [ScriptMethods.bind(binding)](#api-scriptmethods) | The binding's explicitly annotated and conditional methods. |
| [ScriptMethods.data(target)](#api-scriptmethods) | Typed data ports shared with graph Get/Set Data. |
| [ScriptPeripheralNetwork](#api-scriptperipheralnetwork) | A host's remote device names/types/methods and bounded remote calls. |
| [ScriptArguments](#api-scriptarguments) | Zero-based arguments for a call accepting the complete list. |
| [ScriptValues](#api-scriptvalues) | Bounded conversion between graph values, primitives, and declared script output tables. |

<a id="api-scriptperipheralbinding"></a>
<details>
<summary>ScriptPeripheralBinding — usage and parameters</summary>

Add this method to the existing binding and supply `getType()` with a stable type string. `temperature` reads the live target on the game thread. Include the matching `ScriptMethodDoc` for a real exposed method; optional methods can instead be added in `bindMethods`.

```java
@ScriptFunctionBinding(mainThread = true)
public double getTemperature() { return temperature.getAsDouble(); }
```

Calls and parameter types (`script`):

```text
public interface ScriptPeripheralBinding
String getType()
default Set<String> getAdditionalTypes()
default Object getTarget()
default boolean equals(ScriptPeripheralBinding other)
default void bindMethods(ScriptMethods methods)
@ScriptFunctionBinding @ScriptMethodDoc(name = "getApiVersion", signature = "getApiVersion(): number", description = "Returns the stable Gadgets & Gizmos CC API version") default int getApiVersion()
@ScriptFunctionBinding @ScriptMethodDoc(name = "methods", signature = "methods(): table", description = "Lists the documented Lua signatures exposed by this peripheral") default List<String> methods()
@ScriptFunctionBinding @ScriptMethodDoc(name = "help", signature = "help([method: string]): table|string", description = "Returns all method help or the help text for one method") default Object help(Optional<String> method)
```

[Source: ScriptPeripheralBinding.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptPeripheralBinding.java)

</details>

<a id="api-scriptmethods"></a>
<details>
<summary>ScriptMethods — usage and parameters</summary>

`methods` is the existing binding’s `ScriptMethods`. The string is the exposed Lua method name, arguments are zero-based ordinary values, and the `Object[]` represents return values. This pure calculation needs no world access; world calls still require the host’s main-thread policy.

```java
methods.bind("double", args -> {
    if (args.size() != 1 || !(args.getFirst() instanceof Number value)) {
        throw new ScriptException("Expected a number");
    }
    return new Object[] { value.doubleValue() * 2 };
});
```

Calls and parameter types (`script`):

```text
ScriptMethods bind(String name, Call call)
ScriptMethods bind(ScriptPeripheralBinding binding)
Set<String> names()
Object[] call(String name, List<Object> args) throws Exception
ScriptMethods bind(Object target, String exposed, String nativeName)
ScriptMethods data(BlockEntity target)
Call.Object[] invoke(List<Object> args) throws Exception
```

[Source: ScriptMethods.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptMethods.java)

</details>

<a id="api-scriptperipheralnetwork"></a>
<details>
<summary>ScriptPeripheralNetwork — usage and parameters</summary>

`network` implements the host’s remote-device interface. The whole argument list begins with the remote attachment name and method, followed by method arguments. Check presence/types/method catalogue and propagate script errors; do not expose unapproved devices merely because their name was supplied.

```java
Object[] result = network.callRemote(new ScriptArguments(
        List.of(deviceName, "getStatus")));
```

Calls and parameter types (`script`):

```text
public interface ScriptPeripheralNetwork
Map<String, String> getPeripherals()
String peripheral(String id)
List<String> getNamesRemote()
boolean isPresentRemote(String name)
Object[] getTypeRemote(String name)
Boolean hasTypeRemote(String name, String type)
List<String> getMethodsRemote(String name)
Object[] callRemote(ScriptArguments args)
```

[Source: ScriptPeripheralNetwork.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptPeripheralNetwork.java)

</details>

<a id="api-scriptarguments"></a>
<details>
<summary>ScriptArguments — usage and parameters</summary>

`values` is the zero-based call argument list. Use typed accessors for the expected type and report conversion/index failures as a failed call. `getTableUnsafe` returns a table view for deliberately validated table handling, not permission to retain an arbitrary mutable script object.

```java
var args = new ScriptArguments(values);
int amount = args.getInt(0);
```

Calls and parameter types (`script`):

```text
record ScriptArguments(List<Object> values)
int getInt(int idx)
Object get(int idx)
Map<?, ?> getTableUnsafe(int idx)
```

[Source: ScriptArguments.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptArguments.java)

</details>

<a id="api-scriptvalues"></a>
<details>
<summary>ScriptValues — usage and parameters</summary>

`graphValue` is the common typed value; `returnedTable` is the script’s result table and `declaredOutputs` maps allowed names to type strings. Conversion bounds the untrusted table and keeps only the declared output surface. Handle malformed/unsupported values as validation failure.

```java
Object luaValue = ScriptValues.encode(graphValue);
var outputs = ScriptValues.outputs(returnedTable, declaredOutputs);
```

Calls and parameter types (`script`):

```text
static Object encode(GraphValue val)
static Map<String, GraphValue> outputs(Map<?, ?> table, Map<String, String> schema)
static Object defaultValue(String type)
```

[Source: ScriptValues.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptValues.java)

</details>

<a id="api-table-1-gettarget"></a>
<details>
<summary>getTarget — usage and parameters</summary>

Return the actual bound target, not a newly created wrapper on every call. `machine` is the existing device object. Also implement binding equality consistently when separate wrappers represent the same target.

```java
@Override public Object getTarget() { return machine; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptPeripheralBinding.java)

</details>

Validate argument counts, value types, ranges, and target availability inside the exposed call. A successful device lookup is not authorization to change that device. Keep the same checks whether the caller is a graph, Lua session, or another host.

## Session and Engine Contracts

Use `ScriptSessions` when the library should manage several named sessions for your owner. Implement [ScriptSession](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java) when supplying a script engine of your own, or use one session directly when your host already owns its lifecycle.

| Session method/data | Meaning |
| --- | --- |
| [register(ScriptRequest)](#api-table-2-register-scriptrequest) | Reconcile the persistent source/schema without necessarily firing an execution input. |
| [submit(request, port)](#api-table-2-submit-request-port) | Execute the request for a particular pulse. |
| [tick](#api-table-2-tick) | Advance owning-thread work and publish completed asynchronous work. |
| [poll](#api-table-2-poll) / [ScriptResult](#api-scriptresult) | Consume a completed invocation, including its request revision and error. |
| [pollExec](#api-table-2-pollexec) / [ScriptExecPulse](#api-scriptexecpulse) | Consume every execution output with its output snapshot. |
| [pollOutput](#api-table-2-polloutput) / [ScriptOutputChange](#api-scriptoutputchange) | Consume changed outputs and explicit removals while the program is still running. |
| [pollPort](#api-table-2-pollport) / [ScriptPortChange](#api-scriptportchange) | Consume a runtime schema change. |
| [terminal](#api-table-2-terminal), [reference](#api-table-2-reference), [output](#api-table-2-output) | Read that session's current retained public state. |
| [input](#api-table-2-input), [monitorInput](#api-table-2-monitorinput) | Deliver validated terminal/monitor gestures to the existing computer. |
| [acceptsPulse](#api-table-2-acceptspulse), [running](#api-table-2-running) | Check whether the live session can accept the requested operation. |
| [drainLoadNanos](#api-table-2-drainloadnanos) | Collect executed work for the host's load accounting. |
| [close](#api-table-2-close) | Stop its work and release devices, files, network resources, and interpreter state. |

<a id="api-scriptresult"></a>
<details>
<summary>ScriptResult — usage and parameters</summary>

`result` comes from the existing session. Match its session UUID and revision before publishing; the example checks the revision after the host has matched the UUID. `valid()` checks its error, while `executed` distinguishes completed execution from validation-only responses.

```java
if (!result.valid()) {
    showError.accept(result.error());
} else if (result.revision() == currentRevision) {
    publish.accept(result.outputs());
}
```

Calls and parameter types (`script`):

```text
record ScriptResult(UUID id, long revision, Map<String, GraphValue> outputs, String error, boolean executed, long sequence, String inputPort)
ScriptResult(UUID id, long revision, Map<String, GraphValue> outputs, String error, boolean executed, long sequence)
ScriptResult(UUID id, long revision, Map<String, GraphValue> outputs, String error)
ScriptResult(UUID id, long revision, Map<String, GraphValue> outputs, String error, boolean executed)
boolean valid()
static ScriptResult validation(ScriptRequest req, String error)
static ScriptResult failure(ScriptRequest req, String error)
```

[Source: ScriptResult.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptResult.java)

</details>

<a id="api-scriptexecpulse"></a>
<details>
<summary>ScriptExecPulse — usage and parameters</summary>

The session owns queued execution-output events. Dispatch each pulse with its declared output port and captured output snapshot, after checking identity/revision. Do not collapse several pulses into the latest final result.

```java
ScriptExecPulse pulse = session.pollExec();
if (pulse != null) dispatch.accept(pulse);
```

Calls and parameter types (`script`):

```text
record ScriptExecPulse(UUID id, long revision, String port, Map<String, GraphValue> outputs)
```

[Source: ScriptExecPulse.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptExecPulse.java)

</details>

<a id="api-scriptoutputchange"></a>
<details>
<summary>ScriptOutputChange — usage and parameters</summary>

`outputs` is the receiving session-owned value map. Validate the change UUID/revision first. Explicit removals matter as well as replacements; a still-running program can update outputs before returning a `ScriptResult`.

```java
ScriptOutputChange change = session.pollOutput();
if (change != null) {
    change.removed().forEach(outputs::remove);
    outputs.putAll(change.changed());
}
```

Calls and parameter types (`script`):

```text
record ScriptOutputChange(UUID id, long revision, Map<String, GraphValue> changed, Set<String> removed)
```

[Source: ScriptOutputChange.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptOutputChange.java)

</details>

<a id="api-scriptportchange"></a>
<details>
<summary>ScriptPortChange — usage and parameters</summary>

The change identifies session/revision, port name/type, whether it is output/execution, and whether to remove it. Reconcile through the host schema/wire policy; do not mutate source text or silently drop connected wires just because a runtime declaration arrived.

```java
ScriptPortChange change = session.pollPort();
if (change != null) reconcilePorts.accept(change);
```

Calls and parameter types (`script`):

```text
record ScriptPortChange(UUID id, long revision, String name, boolean output, boolean execution, boolean remove, String declaration)
ScriptPortChange(UUID id, long revision, String name, boolean output, boolean execution, boolean remove)
```

[Source: ScriptPortChange.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptPortChange.java)

</details>

<a id="api-table-2-register-scriptrequest"></a>
<details>
<summary>register(ScriptRequest) — usage and parameters</summary>

`session` is the existing ScriptSession and `request` is a ScriptRequest containing its UUID, revision, source, live inputs, declared outputs, and execution-port settings. Call on the owning game thread to reconcile the current program; use submit for an explicit execution pulse.

```java
session.register(request);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-submit-request-port"></a>
<details>
<summary>submit(request, port) — usage and parameters</summary>

Arguments are the current ScriptRequest and the execution-input name. The basic contract supports exec; named inputs require an engine which implements them. Admission can change while a handler is busy, so do not queue arbitrary repeated pulses.

```java
if (session.acceptsPulse("exec")) session.submit(request, "exec");
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-tick"></a>
<details>
<summary>tick — usage and parameters</summary>

No arguments or return value. Call once per owning game tick to advance work and publish asynchronous completions, then drain the result queues. Do not tick the same session again from a render callback.

```java
session.tick();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-poll"></a>
<details>
<summary>poll — usage and parameters</summary>

No arguments. Returns the next ScriptResult, or null when the queue is empty. `completed` is your result consumer; inspect valid/error before applying outputs. Discard results for superseded program revisions. ScriptSessions performs this reconciliation when you use the higher-level host API.

```java
ScriptResult result;
while ((result = session.poll()) != null) {
    if (result.id().equals(request.id()) && result.revision() == request.revision()) {
        completed.accept(result);
    }
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-pollexec"></a>
<details>
<summary>pollExec — usage and parameters</summary>

No arguments. Returns a queued ScriptExecPulse or null. `onPulse` is your consumer; validate request identity/revision and route the pulse using its captured output snapshot. Do not substitute the session’s later current outputs.

```java
ScriptExecPulse pulse;
while ((pulse = session.pollExec()) != null) onPulse.accept(pulse);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-polloutput"></a>
<details>
<summary>pollOutput — usage and parameters</summary>

No arguments. Returns a ScriptOutputChange or null. Apply its changed values and explicit removals to the matching current program; do not keep removed keys in the host’s retained graph output.

```java
ScriptOutputChange change;
while ((change = session.pollOutput()) != null) onOutputChange.accept(change);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-pollport"></a>
<details>
<summary>pollPort — usage and parameters</summary>

No arguments. Returns a ScriptPortChange or null. Validate its identity/revision, then reconcile the named input/output or execution port, including remove. `onPortChange` is your host callback, not a library singleton.

```java
ScriptPortChange change;
while ((change = session.pollPort()) != null) onPortChange.accept(change);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-terminal"></a>
<details>
<summary>terminal — usage and parameters</summary>

No arguments. Returns the session’s current ScriptTerminal, which may be null when the engine has no terminal. Draw that frame without starting another program; `showTerminal` is your existing presentation callback.

```java
ScriptTerminal frame = session.terminal();
if (frame != null) showTerminal.accept(frame);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-reference"></a>
<details>
<summary>reference — usage and parameters</summary>

No arguments. Returns the engine’s public computer reference, or null when unavailable. Publish this supported reference instead of exposing the interpreter or a live engine implementation object.

```java
GraphValue computer = session.reference();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-output"></a>
<details>
<summary>output — usage and parameters</summary>

Pass the declared output name as a String. Returns the value actually published by the computer, or null when absent. Handle absence/removal instead of silently reusing an old host cache.

```java
GraphValue speed = session.output("speed");
if (speed != null) displaySpeed.accept(speed);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-input"></a>
<details>
<summary>input — usage and parameters</summary>

`validatedInput` is a ScriptInput created from an authorised terminal gesture. Returns whether the engine accepted it. Check the player’s access to this specific computer before forwarding; the session contract does not perform host ownership checks.

```java
boolean accepted = session.input(validatedInput);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-monitorinput"></a>
<details>
<summary>monitorInput — usage and parameters</summary>

Arguments are the exposed monitor name and a validated ScriptInput. Use the matching monitor’s coordinates/dimensions and authorise the physical interaction before forwarding. False means the engine did not accept the gesture.

```java
boolean accepted = session.monitorInput("status", validatedInput);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-acceptspulse"></a>
<details>
<summary>acceptsPulse — usage and parameters</summary>

Pass the execution-input name. The boolean describes current handler availability; it is not a promise that arbitrary future requests will be accepted. Query immediately before submitting the intended pulse.

```java
boolean ready = session.acceptsPulse("exec");
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-running"></a>
<details>
<summary>running — usage and parameters</summary>

No arguments. Returns whether the session currently has live work. A persistent program can remain running while waiting for events; this is separate from whether a particular execution input can accept a pulse.

```java
boolean active = session.running();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-drainloadnanos"></a>
<details>
<summary>drainLoadNanos — usage and parameters</summary>

No arguments. Returns and drains measured execution nanoseconds since the previous call, including engine work on other threads. Collect once into the host’s compute accounting; multiple consumers would split the measurement.

```java
long executedNanos = session.drainLoadNanos();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

<a id="api-table-2-close"></a>
<details>
<summary>close — usage and parameters</summary>

No arguments or return value. Close when the host removes/replaces this session or shuts down. Release retained host references too; a closed session is not a reusable program cache.

```java
session.close();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSession.java)

</details>

`ScriptRequest` includes session UUID, revision, source, inputs, output schema, auto-start policy, and execution ports. `ScriptUpdate.between(previous, next)` describes changed source/schema and input replacements/removals. Keep these request revisions separate from the graph's authored-document revision.

A host receiving a completion must match its session identity and revision before publishing it. A source edit or removal can make an in-flight result stale. Failure should preserve the user's source and report the error, not replace the program with an empty successful result.

`ScriptHost` is the world-facing boundary: devices/calls, environment, files, and the host services used by the engine. A `ScriptCallable` returns a stage containing an `Object[]`; that array represents multiple Lua return values. Complete it with a failure when a call fails rather than returning an error string as a successful value.

## Port Declaration Tools

`ScriptPortDeclarations.read(source)` locates literal declarations with line ranges and input/output/execution identity. `at` edits a declaration at a chosen line. `ScriptExecPorts.read/validate` handles literal execution ports without executing the script.

These parsers distinguish code from comments and strings. Do not search/replace raw source text to infer ports. Runtime-generated declarations still need the session's port-change path, and the host must reconcile resulting wires through `ScriptPorts`.

`ScriptGraphCodec` serializes shared graph/script values, while `ScriptHexColors`, `TerminalColors`, and `ScriptTextLayout` retain the terminal's colour/text conventions. Use the common encoding on both ends of a host protocol.

## Authorized File Roots and Volumes

Expose only the roots a caller is permitted to access. [ScriptFileService](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptFileService.java) accepts that approved root map for catalogue and edit requests:

```java
var roots = Map.of("disk", new ScriptFileService.Root("Disk", diskStorage));
CompoundTag reply = ScriptFileService.handle(roots, request);
```

`diskStorage` is the live authorized `ScriptFileStorage`; `request` is the host's validated file request. Handle `IOException`, then publish the reply through the same ordered request path. Root names identify virtual volumes, not unrestricted operating-system paths.

| Store/wrapper | Use and lifecycle |
| --- | --- |
| [ScriptDirectoryStorage](#api-scriptdirectorystorage) | A checked directory with a quota. Keep its root inside the save/application directory selected by the server. |
| [ScriptMemoryStorage](#api-scriptmemorystorage), [ScriptEmptyStorage](#api-scriptemptystorage) | An isolated writable store or an explicitly unavailable/empty store. |
| [ScriptMountedStorage](#api-scriptmountedstorage) | Mount named volumes under an existing root; keep mount boundaries protected. |
| [ScriptPooledStorage](#api-scriptpooledstorage) | Expose several physical disks as one tree, retaining whole-file ownership and a shared reservation. |
| [ScriptResourceStorage](#api-scriptresourcestorage) | Read-only files from a resource-pack directory, including addon-provided programs. |
| [ScriptOverlayStorage](#api-scriptoverlaystorage) | Keep a few host-owned boot files separate from the selected live volume. |
| [ScriptAvailableStorage](#api-scriptavailablestorage) | Recheck the physical medium/connection during access, including an already-open file. |
| [ScriptObservedStorage](#api-scriptobservedstorage) | Publish file path changes after mutations, avoiding a full volume rescan. |
| [ScriptLabelledStorage](#api-scriptlabelledstorage), [ScriptMediaLabel](#api-scriptmedialabel) | Keep a volume's readable label separate from its identity/path. |

<a id="api-scriptemptystorage"></a>
<details>
<summary>ScriptEmptyStorage — usage and parameters</summary>

Use when a drive exists but no readable medium is present. Only the virtual root is available; file reads/writes fail with `IOException`. Do not substitute a writable memory disk and imply the absent physical disk saved those files.

```java
ScriptFileStorage files = new ScriptEmptyStorage();
boolean rootAvailable = files.directory("");
```

Calls and parameter types (`script`):

```text
boolean exists(String path)
boolean directory(String path)
boolean readOnly(String path)
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptEmptyStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptEmptyStorage.java)

</details>

<a id="api-scriptresourcestorage"></a>
<details>
<summary>ScriptResourceStorage — usage and parameters</summary>

`resources` is the appropriate `ResourceManager`; the ID selects a resource-pack directory. The result is a read-only virtual volume suitable for bundled programs. Rebuild against reloaded resources as required by the host rather than writing to the resource manager.

```java
var rom = new ScriptResourceStorage(resources,
        ResourceLocation.fromNamespaceAndPath("yourmod", "programs"));
```

Calls and parameter types (`script`):

```text
ScriptResourceStorage(ResourceManager resources, ResourceLocation directory)
boolean exists(String path)
boolean directory(String path)
boolean readOnly(String path)
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptResourceStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptResourceStorage.java)

</details>

<a id="api-scriptoverlaystorage"></a>
<details>
<summary>ScriptOverlayStorage — usage and parameters</summary>

`disk` is the real selected volume and the names reserve host-owned boot files in the overlay. Keep the overlay alive with the computer; ordinary paths still reach the disk. This boundary does not authorize access to another volume.

```java
var files = new ScriptOverlayStorage(disk, Set.of("startup.lua"));
```

Calls and parameter types (`script`):

```text
ScriptOverlayStorage(ScriptFileStorage storage, Set<String> names)
boolean exists(String path) throws IOException
boolean directory(String path) throws IOException
boolean readOnly(String path) throws IOException
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptOverlayStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptOverlayStorage.java)

</details>

<a id="api-scriptavailablestorage"></a>
<details>
<summary>ScriptAvailableStorage — usage and parameters</summary>

The wrapper forwards to `disk` only while the availability supplier is true. Derive `connected` from the current physical medium/controller connection so already-open handles fail when removed. Handle the resulting I/O failure in the host.

```java
var liveFiles = new ScriptAvailableStorage(disk, () -> connected);
```

Calls and parameter types (`script`):

```text
ScriptAvailableStorage(ScriptFileStorage storage, BooleanSupplier available)
<T> T access(String path, Operation<T> operation) throws IOException
java.util.Optional<java.nio.file.Path> localPath(String path) throws IOException
Location location(String path) throws IOException
boolean exists(String path) throws IOException
boolean directory(String path) throws IOException
boolean readOnly(String path) throws IOException
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptAvailableStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptAvailableStorage.java)

</details>

<a id="api-scriptobservedstorage"></a>
<details>
<summary>ScriptObservedStorage — usage and parameters</summary>

The wrapped store remains the real volume. The callback receives a changed virtual path and an optional destination for moves; update only the affected catalogue/editor entries. Do not scan/rewrite the entire volume for every event.

```java
var observed = new ScriptObservedStorage(disk, change -> {
    refreshPath.accept(change.path());
});
```

Calls and parameter types (`script`):

```text
ScriptObservedStorage(ScriptFileStorage storage, Consumer<Change> changed)
<T> T access(String path, Operation<T> operation) throws IOException
Location location(String path) throws IOException
java.util.Optional<java.nio.file.Path> localPath(String path) throws IOException
boolean exists(String path) throws IOException
boolean directory(String path) throws IOException
boolean readOnly(String path) throws IOException
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
record Change(String path, String destination)
```

[Source: ScriptObservedStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptObservedStorage.java)

</details>

<a id="api-scriptlabelledstorage"></a>
<details>
<summary>ScriptLabelledStorage — usage and parameters</summary>

The label supplier and rename consumer operate on the actual current medium. File identity/access checks remain with the wrapped store. Rename through the normal server action and save the changed stack; a label is not a new disk ID.

```java
var labelled = new ScriptLabelledStorage(disk,
        () -> PortableMedia.label(stack), value -> PortableMedia.label(stack, value));
```

Calls and parameter types (`script`):

```text
ScriptLabelledStorage(ScriptFileStorage storage, Supplier<String> label, Consumer<String> rename)
String label() throws IOException
void label(String value) throws IOException
Location location(String path) throws IOException
Optional<Path> localPath(String path) throws IOException
<T> T access(String path, Operation<T> operation) throws IOException
boolean exists(String path) throws IOException
boolean directory(String path) throws IOException
boolean readOnly(String path) throws IOException
List<Entry> list(String path) throws IOException
byte[] read(String path) throws IOException
void write(String path, byte[] data) throws IOException
void mkdir(String path) throws IOException
void delete(String path) throws IOException
void move(String path, String dest) throws IOException
```

[Source: ScriptLabelledStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptLabelledStorage.java)

</details>

<a id="api-scriptmedialabel"></a>
<details>
<summary>ScriptMediaLabel — usage and parameters</summary>

This optional interface reads/renames the live medium. Handle `IOException`; null clears a custom name. Check the host’s item/volume permission before calling it, and preserve the same underlying volume identity.

```java
if (files instanceof ScriptMediaLabel labelled) {
    String previous = labelled.label();
    labelled.label("Engine programs");
}
```

Calls and parameter types (`script`):

```text
public interface ScriptMediaLabel
String label() throws IOException
void label(String value) throws IOException
```

[Source: ScriptMediaLabel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptMediaLabel.java)

</details>

For example, mount a disk into an existing writable root:

```java
var files = new ScriptMountedStorage(rootStorage).mount("disk", diskStorage);
```

Supply this retained store through your host. `ScriptFileStorage.location` identifies the underlying volume/path for identity-sensitive operations. Its `access` method retains wrapper checks around an operation. A `localPath` is optional; remote, pooled, and resource stores are not required to be ordinary OS files.

`ScriptStorageCapacity.of(storage, path)` resolves quota/free-space reporting. `ScriptStorageFullException` reports an unsuccessful capacity check. `ScriptStorageApi.bind` supplies bounded filesystem calls for a host environment; it does not authorize additional roots.

`PortableMedia`, `ScriptMediaDirectories`, and `ComputeResources.Volume` keep a removable disk's identity, files, and label together. `ScriptStoragePeripherals` exposes host-approved volumes as drives. Do not duplicate files by giving the same physical medium another independent disk identity.

## Source Editing and Persistence

[ScriptSourceEdits](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptSourceEdits.java) coalesces source changes separately from graph/schema edits. `submit(requestId)` returns one pending save; send it, then `acknowledge` the exact request with the server's stored source/result. Keep the draft on conflict or failed save and let the user retry.

`ScriptFileBuffers` does the same for several open files, retaining dirty/read-only/saving/error state for each identity. Use `load` for an accepted baseline, `edit` for local typing, `save`/`saveAll` for intent, and the submit/acknowledge path for transport. Calling `save` alone is not persistence.

`ScriptEditorTabs` keeps script and file identities separate in one tab strip. `ScriptWorkspaceState`/`ScriptWorkspacePreferences` retain selected tabs, expanded folders, and pane sizes independently of source buffers and running computers.

For a database-backed host, `ScriptSourceStore` stores source separately from serialized documents. `separate` extracts embedded source before saving a document; `hydrate` supplies it when loading. `writeSource` returns a `SourceWrite` distinguishing `SAVED`, `UNCHANGED`, `CONFLICT`, `MISSING`, `UNAVAILABLE`, and `INVALID`. Match the previous source when editing so another client cannot be overwritten silently.

The client workspaces are `client.ui.ScriptEditorWorkspace` and `ScriptFileWorkspace`. `CodeEditor` supplies the text control; `LuaSyntax`, `LuaIndentation`, and `LuaCompletions` supply language presentation. Their source/draft callbacks must still use the acknowledged host save path.

## Terminal Frames and Previews

`ScriptTerminal` is an immutable character-grid snapshot. It includes text, foreground/background colours, palette, cursor, and blink state. Convert it for a display through the shared frame shape:

```java
CompoundTag frame = terminal.displayFrame("yourmod:computer");
```

`terminal` is the existing session's snapshot. `toValue/fromValue` uses graph transport, while `fromDisplayFrame` reads a compatible display payload. `ScriptTerminalFrames.publish/frame` associates the current extended frame with a host-owned target; `release(server, ownerId)` removes that owner's frames and `ScriptTerminalSize` keeps bounds consistent with the host's actual character grid.

Use `ScriptInput.point` to convert a pointer into terminal cells and `arguments(width, height)` to validate the resulting event against the current size. The host authorizes the source/session before calling `ScriptSession.input`. The terminal's display size and the player's GUI pixel dimensions are different values.

`client.ui.ScriptTerminalView`, `TerminalPreview`, `ScriptTextRenderer`, and `client.render.ScriptTerminalRenderer` supply terminal presentations. Keep them connected to the existing session and forward events through its host.

`ScriptFilePreviews.handle` runs a browser preview in a dedicated session against approved roots. Close its token when the preview closes. `ScriptTerminalOs.source(program, path)` wraps a program with a retained shell; it changes the computer's program flow rather than creating another screen-owned VM.

## WebSockets and Network Policy

For a retained socket, use the same explicit policy as HTTP:

```java
var opening = ScriptWebSocket.open(
        new ScriptWebSocket.Request(url, Map.of(), 10), policy);
```

`url` is the requested socket address, `10` is the timeout in seconds, and `policy` is the server's `ScriptNetworkPolicy`. Handle the opening stage's failure. Once open, `poll` supplies received messages or closure events, `send(bytes, binary)` returns a stage, and `close` releases the socket.

`ScriptNetworkPolicy` contains local-address permission and HTTP/WebSocket byte limits. Keep the server's configured policy; a script cannot loosen it by selecting a different host wrapper. Network continuations must dispatch back to the owning thread before reading or changing world state.

## Practice Computers and Additional Bindings

[ScriptPreview](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptPreview.java) runs isolated local practice sessions with stand-in peripherals whose device calls do not change the world. It is suitable for a tutorial sandbox: supply its catalogue, `run` the source/schema, tick its listener, and close it with the practice owner. A preview result must not be published into the real computer's graph runtime.

`ScriptPeripheral` is the public catalogue description, `ScriptFunction` is the retained function/source definition, and `ScriptException` carries a failed script-facing call. `ScriptFileStorageProvider` exposes an existing object's authorized filesystem. `WorldSurveyPeripheral` binds a block entity implementing `WorldSurveyProvider` to serializable survey tables through the common device API.

`LuaScripts` supplies source wrappers used by compatible hosts. `ScriptDisplayMethods` supplies stand-in terminal query shapes where display mutations intentionally produce no frames, such as a preview binding. The actual Lua interpreter implementations remain behind `ScriptSession`/`LuaJRuntimes`.

[Wiki Home](README.md)
