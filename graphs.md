# Gadgets & Gizmos Library Graphs

Use the graph APIs to add nodes to compatible controllers or connect tools to their graph editor.
The shared node registry describes what a node exposes. The runtime registry supplies the operation it performs.

The examples use classes in `graph`, with editing contracts in `graph.edit` and events in `namedevents`.

## Contents

- [Adding a Node](#adding-a-node)
- [Values and Ports](#values-and-ports)
- [State and Host Services](#state-and-host-services)
- [Editing an Existing Graph](#editing-an-existing-graph)
- [Shared Editing](#shared-editing)
- [Named Events](#named-events)
- [Running Your Own Host](#running-your-own-host)
- [Node Presentation and Dynamic Schemas](#node-presentation-and-dynamic-schemas)
- [Targets, Variables, and Player Scope](#targets-variables-and-player-scope)
- [Reusable Node Operations](#reusable-node-operations)
- [Runtime Observation and Streaming](#runtime-observation-and-streaming)
- [Evaluation, Profiling, and Editor Tools](#evaluation-profiling-and-editor-tools)
- [Portable Functions and Exporters](#portable-functions-and-exporters)
- [Host Topology and External Inputs](#host-topology-and-external-inputs)

## Adding a Node

Register the definition and executor once during common setup. This node multiplies two inputs:

```java
GraphApi.nodes().register("yourmod:gain", "math",
        Map.of("value", "number", "gain", "number"),
        Map.of("result", "number"), false);

GraphApi.runtimes().register("yourmod:gain", (ctx, inputs) -> {
    double value = inputs.getOrDefault("value", GraphValue.number(0)).asNumber();
    double gain = inputs.getOrDefault("gain", GraphValue.number(1)).asNumber();
    return Map.of("result", GraphValue.number(value * gain));
});
```

The definition's inputs/outputs are port IDs and types. `false` marks this as stateless. A compatible host can offer the shared definition and call its executor with resolved inputs.

If you own a controller, `GraphApi.nodes("yourmod")` and `runtimes("yourmod")` give it an owned pair with shared extensions as a fallback. Use the same registry pair in its browser and runtime. Register a general extension in the shared pair; an owner-only definition will not appear in every host.

## Values and Ports

| Value | Create it | Read it |
| --- | --- | --- |
| Number | [GraphValue.number(12.5)](#api-graphvalue) | [asNumber()](#api-table-0-asnumber) |
| Boolean | [GraphValue.bool(true)](#api-graphvalue) | [asBoolean()](#api-table-0-asboolean) |
| String | [GraphValue.string("ready")](#api-graphvalue) | [asString()](#api-table-0-asstring) |
| List | [GraphValue.list(values)](#api-graphvalue) | [entries()](#api-table-0-entries) |
| Map | [GraphValue.map(values)](#api-graphvalue) | [member("key")](#api-table-0-member-key) |

<a id="api-graphvalue"></a>
<details>
<summary>GraphValue — usage and parameters</summary>

Factories retain typed immutable data. Use number/bool/string/list/map for the intended port type; nested member/entries access returns GraphValue wrappers. Validate finite physical inputs before normalizing them into graph numbers.

```java
var value = GraphValue.map(Map.of("speed", 12.5));
double speed = value.member("speed").asNumber();
```

Calls and parameter types (`graph`):

```text
record GraphValue(String type, Object value)
static GraphValue number(double value)
static GraphValue bool(boolean value)
static GraphValue string(String value)
static GraphValue list(List<?> value)
static GraphValue map(Map<?, ?> value)
double asNumber()
boolean asBoolean()
String asString()
GraphValue member(String key)
static GraphValue of(Object val)
List<GraphValue> entries()
```

[Source: GraphValue.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValue.java)

</details>

<a id="api-table-0-asnumber"></a>
<details>
<summary>asNumber() — usage and parameters</summary>

No arguments. Returns a double using GraphValue’s conversion rules. Validate the declared input type and physical range before applying the value to a device.

```java
double speed = GraphValue.number(12.5).asNumber();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValue.java)

</details>

<a id="api-table-0-asboolean"></a>
<details>
<summary>asBoolean() — usage and parameters</summary>

No arguments. Returns the value’s boolean conversion; use the declared boolean port type when the distinction between false and a missing value matters.

```java
boolean enabled = GraphValue.bool(true).asBoolean();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValue.java)

</details>

<a id="api-table-0-asstring"></a>
<details>
<summary>asString() — usage and parameters</summary>

No arguments. Returns a string representation. Use GraphValue.string for authored text rather than treating arbitrary display text as a stable identifier.

```java
String status = GraphValue.string("ready").asString();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValue.java)

</details>

<a id="api-table-0-entries"></a>
<details>
<summary>entries() — usage and parameters</summary>

No arguments. Returns the collection’s GraphValue entries. Read each element through its intended type conversion; the wrappers do not contain live inventory slots.

```java
List<GraphValue> items = GraphValue.list(List.of(1, 2, 3)).entries();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValue.java)

</details>

<a id="api-table-0-member-key"></a>
<details>
<summary>member(&quot;key&quot;) — usage and parameters</summary>

Pass the member’s string key. The result is another GraphValue, so choose its intended conversion afterwards. Validate required fields instead of assuming every map has the same schema.

```java
GraphValue settings = GraphValue.map(Map.of("speed", 12.5));
double speed = settings.member("speed").asNumber();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValue.java)

</details>

Port names are exact: `value` and `Value` differ. An execution port is a pulse; returning a Boolean does not schedule the next operation.

Handle missing values in the executor. Validate a physical control request before creating a normal numeric value: `GraphValue.number` replaces non-finite numbers with zero.

Use `GraphPortOrder` when the authored port order matters, and dynamic-port schema helpers when configuration changes which ports exist.

## State and Host Services

A shared executor can run for many nodes. Store each node's state in [GraphExecutionContext](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphExecutionContext.java), not a mutable executor field. For example, inside a stateful executor:

```java
var previous = ctx.state("count");
double count = previous == null ? 0 : previous.asNumber();
if (ctx.executionTriggered()) {
    ctx.state("count", GraphValue.number(++count));
}
return Map.of("count", GraphValue.number(count));
```

The host scopes that state to the current node. It also supplies the tick, node ID, configuration, and optional typed services.

Read a level only when the host provides it:

```java
var level = ctx.service(GraphHostServices.LEVEL);
if (level.isEmpty()) return Map.of("available", GraphValue.bool(false));
return Map.of("available", GraphValue.bool(true));
```

`GraphHostServices` also defines block entity, targets, outputs, command policy, and time services. A preview may lack real world services. An effectful node should require the intended execution pulse, then validate its target/access on the server.

## Editing an Existing Graph

Use the [VersionedGraphEditor](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/edit/VersionedGraphEditor.java) supplied by the controller integration. Editing changes a draft; applying it makes it active.

Here `editor` is that editor and `nodeId` is an existing main-graph node:

```java
var draft = editor.snapshot(VersionedGraphEditor.View.DRAFT);
var result = editor.mutateDraft(draft.revision(), List.of(
        new GraphMutation.RenameNode("", nodeId, "Engine throttle")));
if (result.saved() && editor.validateDraft().valid()) {
    result = editor.applyDraft(result.revision());
}
```

Check `result.applied()` before reporting that the active graph changed. Show its message/diagnostics when a request fails. If a revision is stale, refresh the draft rather than replacing newer changes with an old document.

| Mutation family | Use |
| --- | --- |
| Add/remove/move nodes and edges | Change topology or layout. |
| Node data and aliases | Change supported configuration or an authored alias. |
| Functions and SCM action functions | Edit callable subgraphs and action associations. |
| Variables | Add/change/remove document values. |

An empty function ID selects the main graph. For a function graph use its ID. Read real IDs for new records from `resolvedIds()`.

`GraphDocumentSnapshot` describes the authored document. `GraphDataValue` preserves its structured configuration; `GraphValue` is the runtime value representation.

## Shared Editing

For an editor supporting several players, [GraphCollaboration](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphCollaboration.java) owns the server draft and `GraphCollaborationReplica` keeps pending client edits.

After checking the player's edit permission, the server accepts a patch against the client's base revision:

```java
shared.join(playerId);
var accepted = shared.edit(playerId, commandId, baseRevision, patch, validator);
if (accepted != null) {
    long revision = accepted.revision();
    CompoundTag acceptedPatch = accepted.patch();
}
```

Here `shared` is your live `GraphCollaboration`, `validator` returns a canonical valid document or null, and the command/base values come from that client's ordered stream. Send accepted changes and acknowledgements through your existing transport.

`GraphDocumentPatch` edits records by identity. A stale patch cannot recreate a record deleted after its base. If retained history cannot satisfy a client, send a full snapshot. Remove membership when its editor closes.

Applying the shared draft to live control remains a separate host action.

## Named Events

Named Events exchange a topic and `GraphValue` between controllers and registered integrations without depending on an ACC implementation.

On the server, publish from your endpoint:

```java
var source = new NamedEventSource(server, dimension, worldPosition, "yourmod:engine");
NamedEventBus.publish(NamedEvent.of(source, "yourmod:telemetry",
        GraphValue.map(Map.of("speed", 12.5)), 64));
```

Subscribe when the receiving owner starts. Here `receive` is its callback and `receiverId` is a unique string for that live subscriber:

```java
var subscription = NamedEventBus.subscribe(receiverId, event -> {
    if (event.source().server() != server) return;
    if (!event.source().dimension().equals(dimension)) return;
    if (!event.name().equals("yourmod:telemetry")) return;
    receive.accept(event.data());
});
```

The bus calls receivers on the publishing thread. A world-facing publisher uses its server thread. A receiver enforcing a positive distance must also compare the event's source position with its own world position; the raw bus does not enforce the range for it.

Close `subscription` when its owner is removed. Preserve the event UUID/origin when forwarding, and use `excluding(transportId)` to avoid returning through the same bridge. Topic names filter messages; they do not grant control permission.

## Running Your Own Host

`GraphModel` and `GraphCompiler` provide topology/lookups for an existing document model. They do not supply a complete controller scheduler or screen.

`GraphEventScheduler` bounds queued work. `GraphIncrementalCache` retains pure values while dependencies remain valid. Keep pulses/stateful operations non-retained. [GraphTelemetryDemand](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphTelemetryDemand.java) limits observation to the ports requested by visible consumers.

Use `GraphProfiler` for real diagnostic timings and the compute reference-work APIs for gameplay hardware costs. See [Machines](machines.md#compute-upgrades).

## Node Presentation and Dynamic Schemas

A node's definition says what it can execute. [GraphNodePresentationRegistry](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphNodePresentationRegistry.java) adds defaults, grouped ports, and options for compatible editors. Register alongside the node definition:

```java
GraphNodePresentationRegistry.register("yourmod:gain",
        new GraphNodePresentationRegistry.Presentation(
                Map.of("gain", GraphValue.number(1)),
                List.of(new GraphNodePresentationRegistry.Section(
                        "settings", "Settings", List.of("gain")))));
```

The IDs refer to ports from your definition. A host calls `initialize` for new node data and `synchronize` when reconciling existing data; it must retain authored values. `inputOptions` supplies registered choices and `orderedInputs` applies the presentation order.

Use `GraphPortOrder.ports("value", "number", "gain", "number")` when declaring a stable order rather than relying on `Map.of` iteration. The input/output order tags also retain sampled dynamic ports through a save/load.

| API | Use |
| --- | --- |
| [GraphDynamicPortSchema.retainConnectedOutputs](#api-graphdynamicportschema) | Retain connected ports when an unloaded target gives an incomplete schema. |
| [GraphDynamicPortSchema.resolveInlinePorts](#api-graphdynamicportschema) | Resolve configured inline-field ports alongside the base schema. |
| [GraphInputVisibility.Condition](#api-graphinputvisibility.condition) | Make a field conditional on a selector without deleting its saved value. |
| [GraphInputVisibility.configure/filter/filterValues](#api-graphinputvisibility) | Publish conditions, choose visible ports, and choose writes active in the selected mode. |
| [GraphInputDefaults](#api-graphinputdefaults) | Resolve an authored value before a legacy fallback; explicit false/zero are still authored values. |
| [GraphNodeAvailability.canReplace](#api-graphnodeavailability) | Preserve disabled nodes already in a graph while rejecting newly introduced disabled instances. |
| [GraphNodeNamespaceAliases](#api-graphnodenamespacealiases) | Resolve the host's supported saved type aliases during migration. |

<a id="api-graphdynamicportschema"></a>
<details>
<summary>GraphDynamicPortSchema — usage and parameters</summary>

Resolved/previous map port IDs to type strings; connected contains output IDs still wired. Use the returned schema when live sampling is incomplete, rather than dropping a saved connected output because its target unloaded.

```java
var ports = GraphDynamicPortSchema.retainConnectedOutputs(resolved, previous, connected);
```

Calls and parameter types (`graph`):

```text
static Map<String, String> retainConnectedOutputs(Map<String, String> resolved, Map<String, String> previous, Collection<String> connectedPorts)
static CompoundTag retainConnectedOutputs(CompoundTag resolved, CompoundTag previous, Collection<String> connectedPorts)
static Map<String, String> resolveInlinePorts(Map<String, String> base, Map<String, InlinePort> fields)
record InlinePort(String source, String type)
```

[Source: GraphDynamicPortSchema.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphDynamicPortSchema.java)

</details>

<a id="api-graphinputvisibility"></a>
<details>
<summary>GraphInputVisibility — usage and parameters</summary>

The map key is the conditional input; selector names the mode input, values are its active choices, and fallback is used when unset. Filter visible ports and accepted writes using the same conditions without deleting saved inactive values.

```java
var conditions = Map.of("speed", new GraphInputVisibility.Condition(
        "mode", List.of("automatic"), "manual"));
GraphInputVisibility.configure(data, targetId, conditions);
```

Calls and parameter types (`graph`):

```text
static void configure(CompoundTag data, String target, Map<String, Condition> conditions)
static Map<String, String> filter(Map<String, String> ports, CompoundTag data, CompoundTag bindings)
static Map<String, GraphValue> filterValues(Map<String, GraphValue> values, Map<String, Condition> conditions)
public static final String CONDITIONS_TAG
record Condition(String selector, List<String> values, String fallback)
```

[Source: GraphInputVisibility.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphInputVisibility.java)

</details>

<a id="api-graphinputdefaults"></a>
<details>
<summary>GraphInputDefaults — usage and parameters</summary>

Data is the authored node tag, port is its exact ID, and the last value is a legacy/missing fallback. Explicit false/zero/empty authored values must not be mistaken for absence.

```java
boolean enabled = GraphInputDefaults.booleanValue(data, "enabled", false);
String label = GraphInputDefaults.text(data, "label", "Machine");
```

Calls and parameter types (`graph`):

```text
static boolean booleanValue(CompoundTag data, String port, boolean fallback)
static String text(CompoundTag data, String port, String fallback)
static CompoundTag configuredValue(CompoundTag data, String port)
static String selectPort(CompoundTag data, String preferred, String fallback, boolean connected)
```

[Source: GraphInputDefaults.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphInputDefaults.java)

</details>

<a id="api-graphnodeavailability"></a>
<details>
<summary>GraphNodeAvailability — usage and parameters</summary>

Graphs are serialized CompoundTag documents; the predicate identifies disabled type IDs. Reject newly introduced disabled nodes while allowing an existing saved instance to remain under the host’s policy.

```java
boolean allowed = GraphNodeAvailability.canReplace(previousGraph, proposedGraph, disabledType);
```

Calls and parameter types (`graph`):

```text
static boolean canReplace(CompoundTag prev, CompoundTag next, Predicate<String> disabled)
```

[Source: GraphNodeAvailability.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphNodeAvailability.java)

</details>

<a id="api-graphnodenamespacealiases"></a>
<details>
<summary>GraphNodeNamespaceAliases — usage and parameters</summary>

Owner/alias are namespace strings, savedType is the old node ID, and the predicate confirms valid registered IDs. Register only migrations owned by your host; do not redirect unrelated namespaces.

```java
GraphNodeNamespaceAliases.register("yourmod", "legacyowner");
String type = GraphNodeNamespaceAliases.resolve(savedType, "yourmod", isRegistered);
```

Calls and parameter types (`graph`):

```text
static synchronized void register(String owner, String alias)
static synchronized String resolve(String id, String owner, Predicate<String> registered)
```

[Source: GraphNodeNamespaceAliases.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphNodeNamespaceAliases.java)

</details>

<a id="api-graphinputvisibility.condition"></a>
<details>
<summary>GraphInputVisibility.Condition — usage and parameters</summary>

Selector is the other input’s stable port ID, values lists the active choices, and fallback applies when the selector is absent. Store this condition under the dependent input ID and use the same rule for visible inputs and accepted writes.

```java
var condition = new GraphInputVisibility.Condition("mode",
        List.of("automatic"), "manual");
```

Calls and parameter types (`graph`):

```text
record Condition(String selector, List<String> values, String fallback)
```

[Source: GraphInputVisibility.Condition.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphInputVisibility.java)

</details>

An executor and its editor must use the same dynamic schema. When a device is temporarily unavailable, retain connected output identities until the host has a definitive schema change.

## Targets, Variables, and Player Scope

`GraphTargetSource` supplies current targets through host services. `GraphTargetSelection` resolves saved, named, and runtime bindings and retains face identity. A face is part of a selection: two ports on different sides of the same block can be separate targets.

For a multi-target Get/Set Data node, `GraphTargetPortLayout.compose` returns its merged schema, labels, sections, and a map back to physical target/port bindings. Use those bindings for dispatch; a displayed merged port name is not a block position.

`GraphVariableTypes` supplies choices, storage types, default values, and NBT conversion. `GraphSaveState.mergeVariables` preserves live server values while an authored graph is replaced. An edit to a variable definition and an event changing its runtime value follow different revision paths.

`PlayerScopedMap` stores separate player-owned values and `GraphPlayerScopePlan` identifies which operations need that player context. Include the active player/context in evaluation cache identity. `GraphInteractionOutputs` carries interaction ownership to downstream writes; see [World access and interaction ownership](world.md#world-access-and-interaction-ownership).

## Reusable Node Operations

The library also supplies node families and value operations which a host can adopt. An addon normally registers only its own node; a new host can use these families instead of implementing equivalent built-ins.

| Family | APIs and purpose |
| --- | --- |
| Arithmetic and units | [graph.math.MathGraphNodes](#api-mathgraphnodes), [MathGraphValues](#api-mathgraphvalues), [AngleConversionNode](#api-angleconversionnode), [UnitConversionNode](#api-unitconversionnode). |
| Flow and retained state | [ManualPulseNode](#api-manualpulsenode), [GraphLogic](#api-graphlogic), [GraphComparison](#api-graphcomparison), [GraphBoundedLoop](#api-graphboundedloop), [GraphCounters](#api-graphcounters), [GraphIntervals](#api-graphintervals), [GraphTransitions](#api-graphtransitions). |
| Collections and text | [GraphCollectionNodes](#api-graphcollectionnodes), [GraphCollectionOperations](#api-graphcollectionoperations), [GraphStringOperations](#api-graphstringoperations), [GraphNbtCollections](#api-graphnbtcollections). |
| Curves and colour | [CurveGraphNode](#api-curvegraphnode), [GradientGraphNode](#api-gradientgraphnode), [ColorGraphNode](#api-colorgraphnode), [GraphColorValue](#api-graphcolorvalue). |
| World/player/time data | [TargetGraphNodes](#api-targetgraphnodes), [PlayerGraphValue](#api-playergraphvalue), [TimeGraphNode](#api-timegraphnode), [DimensionPressureGraphNode](#api-dimensionpressuregraphnode). |
| Files, scripts, compute | [LuaGraphNode](#api-luagraphnode), [ScriptNodePorts](#api-scriptnodeports), [ComputeClusterGraphNodes](#api-computeclustergraphnodes), [ComputeThermalNodes](#api-computethermalnodes). |
| Authored blocks and values | [GraphBlockPosition](#api-graphblockposition), [GraphBlockSettings](#api-graphblocksettings), [GraphFrequencyData](#api-graphfrequencydata), [GraphImageValue](#api-graphimagevalue), [GraphWidgetValue](#api-graphwidgetvalue). |
| Data operations | [GraphDataOperations](#api-graphdataoperations), [GraphDataDependencies](#api-graphdatadependencies), [GraphDataNbt](#api-graphdatanbt), [GraphStructuredFields](#api-graphstructuredfields). |
| Commands | [CommandGraphNode](#api-commandgraphnode), [CommandExecutionPolicy](#api-commandexecutionpolicy), [CommandSubmission](#api-commandsubmission). |
| Presentation/input | [HudInteractionPorts](#api-hudinteractionports), [GraphTextInputs](#api-graphtextinputs), [HudTextInputReset](#api-hudtextinputreset), [GraphSoundPlayback](#api-graphsoundplayback). |

<a id="api-mathgraphnodes"></a>
<details>
<summary>MathGraphNodes — usage and parameters</summary>

Use your host’s paired GraphNodeRegistry/GraphRuntimeRegistry. The namespace supplies IDs owned by your mod. Apply each node’s defaults/presentation when constructing authored data; do not register a second family under IDs another host owns.

```java
for (var node : MathGraphNodes.nodes("yourmod")) {
    definitions.register(node.definition());
    runtimes.register(node.definition().id(), node.executor());
}
```

Calls and parameter types (`graph.math`):

```text
static List<Node> nodes(String namespace)
static GraphNodePresentationRegistry.Presentation presentation(String id)
static Node rotationNode(String id)
public static final String DEGREES_AXIS
public static final List<String> DEGREES_AXES
record Node(GraphNodeDefinition definition, GraphNodeExecutor executor, Map<String, GraphValue> defaults, String title, String summary)
```

[Source: MathGraphNodes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/math/MathGraphNodes.java)

</details>

<a id="api-mathgraphvalues"></a>
<details>
<summary>MathGraphValues — usage and parameters</summary>

Inputs are typed GraphValue structures in the math family’s declared schema. The returned control.math values are detached calculations; validate the incoming port/type and use the matching constructor/encoding for outputs.

```java
var direction = MathGraphValues.vector(input);
var rotation = MathGraphValues.quaternion(rotationInput);
```

Calls and parameter types (`graph.math`):

```text
static Vector3 vector(GraphValue val)
static Quaternion quaternion(GraphValue val)
static Matrix3 matrix(GraphValue val)
static GraphValue vector(Vector3 val)
static GraphValue quaternion(Quaternion val)
static GraphValue matrix(Matrix3 val)
static GraphValue euler(Vector3 val)
static GraphValue taitBryan(Vector3 val)
static GraphValue yawPitchRoll(Vector3 val)
static Vector3 yawPitchRoll(GraphValue val)
static GraphValue rotationAngles(GraphValue val, AngleUnit unit)
static GraphValue rotationAngles(GraphValue val, AngleUnit unit, String convention)
static Quaternion rotation(GraphValue val, String fallbackConvention, AngleUnit fallbackUnit)
static Vector3 euler(GraphValue val)
static Vector3 taitBryan(GraphValue val)
static GraphValue convertAngle(double angle, boolean toRadians)
static GraphValue convertAngles(GraphValue val, boolean toRadians)
static double component(GraphValue val, String key, double fallback)
static GraphValue number(double val)
```

[Source: MathGraphValues.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/math/MathGraphValues.java)

</details>

<a id="api-angleconversionnode"></a>
<details>
<summary>AngleConversionNode — usage and parameters</summary>

The enums explicitly select source/destination representation; inputs map exact port names to GraphValues. Use `inputs(format)`/`outputs(format)` for the matching schema and register `node(namespace)` when adopting the complete family.

```java
var output = AngleConversionNode.execute(AngleConversionNode.Format.DEGREES,
        AngleConversionNode.Format.RADIANS, inputs);
```

Calls and parameter types (`graph.math`):

```text
static MathGraphNodes.Node node(String namespace)
static Map<String, String> inputs(Format format)
static Map<String, String> outputs(Format format)
static Map<String, GraphValue> defaults()
static String outputLabel(Format format, String port)
static Map<String, GraphValue> execute(Format from, Format to, Map<String, GraphValue> supplied)
static boolean supersedes(String type)
public static final String INPUT_TYPE
public static final String OUTPUT_TYPE
Format: RADIANS, DEGREES, TURNS, GRADIANS, AXIS_ANGLE, EULER, TAIT_BRYAN, QUATERNION, CARDINAL
```

[Source: AngleConversionNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/math/AngleConversionNode.java)

</details>

<a id="api-unitconversionnode"></a>
<details>
<summary>UnitConversionNode — usage and parameters</summary>

Inputs follow the unit node schema. The boolean enables electrical conversions and the double is the host FE-per-watt-per-tick convention. Register the provided node definition/executor when adopting it; do not guess units from numeric magnitude.

```java
var output = UnitConversionNode.execute(inputs, electricalAvailable, fePerWatt);
```

Calls and parameter types (`graph.math`):

```text
static MathGraphNodes.Node node(String namespace)
static Map<String, GraphValue> execute(Map<String, GraphValue> in)
static Map<String, GraphValue> execute(Map<String, GraphValue> in, boolean powerAvailable, double fePerWatt)
static String defaultInput(Category category)
static String defaultOutput(Category category)
static List<Category> categories(boolean powerAvailable)
static Map<String, String> inputs(CompoundTag data)
static Map<String, String> inputs(Category category)
static void addWebMetadata(JsonObject node)
static void addWebMetadata(JsonObject node, boolean powerAvailable, double fePerWatt)
static List<String> inputOptions(CompoundTag data, String port)
static List<String> inputOptions(CompoundTag data, String port, boolean powerAvailable)
static void synchronize(CompoundTag data)
static void synchronize(CompoundTag data, boolean powerAvailable)
public static final String UNIT_TYPE
public static final String INPUT_UNIT
public static final String OUTPUT_UNIT
public static final String VOLTAGE
public static final String DURATION
```

[Source: UnitConversionNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/math/UnitConversionNode.java)

</details>

<a id="api-manualpulsenode"></a>
<details>
<summary>ManualPulseNode — usage and parameters</summary>

Register the returned namespaced definition in the host and use eventId for that specific node’s manual execution request. The server verifies the player/node before scheduling the pulse; a Boolean value alone is not an execution event.

```java
var definition = ManualPulseNode.definition("yourmod");
String eventId = ManualPulseNode.event(nodeId);
```

Calls and parameter types (`graph`):

```text
static GraphNodeDefinition definition(String namespace)
static String event(String nodeId)
```

[Source: ManualPulseNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/ManualPulseNode.java)

</details>

<a id="api-graphlogic"></a>
<details>
<summary>GraphLogic — usage and parameters</summary>

The arguments are actual Boolean operands. xor/nor/nand implement reusable pure logic; the caller determines missing-input defaults and publishes the resulting Boolean port.

```java
boolean exclusive = GraphLogic.xor(first, second);
```

Calls and parameter types (`graph`):

```text
static boolean xor(boolean a, boolean b)
static boolean nor(boolean a, boolean b)
static boolean nand(boolean a, boolean b)
static boolean xnor(boolean a, boolean b)
static boolean srLatch(boolean current, boolean set, boolean reset)
```

[Source: GraphLogic.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphLogic.java)

</details>

<a id="api-graphcomparison"></a>
<details>
<summary>GraphComparison — usage and parameters</summary>

Use numeric operands and a supported operator string from the authored comparison setting. Normalize the operator/type with the shared helpers; this does not compare strings by converting their labels to numbers.

```java
boolean matches = GraphComparison.numbers(left, right, operator);
```

Calls and parameter types (`graph`):

```text
static String operandType(String connectedType, String literalType)
static String normalizeOperator(String operator)
static boolean numbers(double a, double b, String operator)
static boolean matches(String operator, boolean equal, int ordering)
```

[Source: GraphComparison.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphComparison.java)

</details>

<a id="api-graphboundedloop"></a>
<details>
<summary>GraphBoundedLoop — usage and parameters</summary>

Retain state per node, requestedCount is numeric iterations, and maximum bounds execution. Schedule one iteration/complete event according to returned flags; do not run an unbounded while loop on the game thread.

```java
var state = GraphBoundedLoop.start(GraphBoundedLoop.State.idle(), requestedCount, 256);
var step = GraphBoundedLoop.advance(state);
state = step.state();
```

Calls and parameter types (`graph`):

```text
static State start(State previous, double iterations, int maximum)
static Step advance(State previous)
record State(int iterations, int completed, boolean running)
record Step(State state, int index, boolean iteration, boolean complete)
```

[Source: GraphBoundedLoop.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphBoundedLoop.java)

</details>

<a id="api-graphcounters"></a>
<details>
<summary>GraphCounters — usage and parameters</summary>

Count/limit are whole counters and reset is explicit control intent. Use its returned count/allowed state for the node’s retained state and pulse policy; `wholeCount` safely normalizes numeric input.

```java
var pulse = GraphCounters.limitedPulse(previousCount, limit, reset);
```

Calls and parameter types (`graph`):

```text
static int wholeCount(double val)
static LimitedPulse limitedPulse(int count, int limit, boolean reset)
static double step(double value, double amount, Direction direction)
static double step(double value, double amount, Direction direction, boolean reset)
static double step(double value, double amount, boolean decrement, boolean reset)
static FlipPulse flipPulse(boolean value, int skipped, FlipMode mode, double requestedSkip)
record LimitedPulse(int count, boolean passed)
FlipMode: EVERY_PULSE, EVERY_SECOND_PULSE, EVERY_NTH_PULSE
record FlipPulse(boolean value, int skipped, boolean flipped)
Direction: INCREMENT, DECREMENT
```

[Source: GraphCounters.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphCounters.java)

</details>

<a id="api-graphintervals"></a>
<details>
<summary>GraphIntervals — usage and parameters</summary>

The long is the owning game tick and period is a requested number of ticks. The helper bounds/normalizes its period; it is not a wall-clock timer.

```java
if (GraphIntervals.due(gameTick, requestedPeriod)) trigger.run();
```

Calls and parameter types (`graph`):

```text
static int period(double requested)
static boolean due(long tick, double requested)
public static final int MIN_PERIOD_TICKS
```

[Source: GraphIntervals.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphIntervals.java)

</details>

<a id="api-graphtransitions"></a>
<details>
<summary>GraphTransitions — usage and parameters</summary>

Keep previous/current state per node. The second call moves a scalar by a bounded step in the same units as value/target; tick cadence belongs to the host.

```java
boolean pressed = GraphTransitions.risingEdge(previous, current);
double next = GraphTransitions.approach(value, target, maximumStep);
```

Calls and parameter types (`graph`):

```text
static boolean risingEdge(boolean prev, boolean current)
static double approach(double current, double target, double step)
static double interpolate(double start, double target, double progress)
```

[Source: GraphTransitions.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphTransitions.java)

</details>

<a id="api-graphcollectionnodes"></a>
<details>
<summary>GraphCollectionNodes — usage and parameters</summary>

Use your host’s paired GraphNodeRegistry/GraphRuntimeRegistry. The namespace supplies IDs owned by your mod. Apply each node’s defaults/presentation when constructing authored data; do not register a second family under IDs another host owns.

```java
for (var node : GraphCollectionNodes.nodes("yourmod")) {
    definitions.register(node.definition());
    runtimes.register(node.definition().id(), node.executor());
}
```

Calls and parameter types (`graph`):

```text
static List<Node> nodes(String namespace)
record Node(GraphNodeDefinition definition, GraphNodeExecutor executor, Map<String, GraphValue> defaults)
```

[Source: GraphCollectionNodes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphCollectionNodes.java)

</details>

<a id="api-graphcollectionoperations"></a>
<details>
<summary>GraphCollectionOperations — usage and parameters</summary>

Values are GraphValue collections/items. Key selects a map entry and requestedIndex selects a list position according to the shared schema. Use returned collections/results; immutable inputs are not edited in place.

```java
var next = GraphCollectionOperations.push(collection, entry, "speed");
var removed = GraphCollectionOperations.pop(next, requestedIndex);
```

Calls and parameter types (`graph`):

```text
static GraphValue push(GraphValue collection, GraphValue value, String key)
static Pop pop(GraphValue collection, double requestedIndex)
static boolean contains(GraphValue collection, GraphValue value)
static int indexOf(GraphValue collection, GraphValue value)
record Pop(GraphValue result, GraphValue value, boolean removed)
```

[Source: GraphCollectionOperations.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphCollectionOperations.java)

</details>

<a id="api-graphstringoperations"></a>
<details>
<summary>GraphStringOperations — usage and parameters</summary>

The delimiter is literal; false rejects empty-delimiter splitting in this call. Choose explicit SplitMode for the general split helper rather than accidentally interpreting player text as a regular expression.

```java
List<String> lines = GraphStringOperations.splitLines(text);
List<String> fields = GraphStringOperations.splitLiteral(text, ",", false);
```

Calls and parameter types (`graph`):

```text
static List<String> split(String input, String separator, SplitMode mode)
static List<String> splitLines(String input)
static List<String> splitLiteral(String input, String delimiter, boolean splitEmptyDelimiter)
static List<String> regexMatches(String input, String pattern, boolean includeGroups)
SplitMode: DELIMITER, REGEX, LINE_FEED
```

[Source: GraphStringOperations.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphStringOperations.java)

</details>

<a id="api-graphnbtcollections"></a>
<details>
<summary>GraphNbtCollections — usage and parameters</summary>

Payload is the shared serialized collection shape, not arbitrary root NBT. Use its ordered keys and copy/freeze callback for mutations so collection edits retain typed structure.

```java
int count = GraphNbtCollections.length(payload);
List<String> keys = GraphNbtCollections.listKeys(payload);
```

Calls and parameter types (`graph`):

```text
static List<String> listKeys(CompoundTag payload)
static int length(CompoundTag payload)
static <V> V append(CompoundTag first, CompoundTag second, Function<CompoundTag, V> freeze)
static <V> V add(CompoundTag source, CompoundTag item, boolean unique, Function<CompoundTag, V> freeze)
static <V> V insert(CompoundTag source, CompoundTag item, double requested, Function<CompoundTag, V> freeze)
static <V> V remove(CompoundTag source, double requested, Function<CompoundTag, V> freeze)
static <V> V slice(CompoundTag source, double start, double end, Function<CompoundTag, V> freeze)
static <V> V merge(CompoundTag first, CompoundTag second, Function<CompoundTag, V> freeze)
```

[Source: GraphNbtCollections.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphNbtCollections.java)

</details>

<a id="api-curvegraphnode"></a>
<details>
<summary>CurveGraphNode — usage and parameters</summary>

Definition uses the full owned node ID. Data is a new authored node tag; initialization supplies curve settings. Reconcile modes and use the provided execution/sample operations with that saved schema.

```java
var definition = CurveGraphNode.definition("yourmod:curve");
CurveGraphNode.initialize(data);
```

Calls and parameter types (`graph`):

```text
static GraphNodeDefinition definition(String id)
static void initialize(CompoundTag data)
static String synchronizeModes(CompoundTag data, String enabledPort)
static Playback pulse(Playback previous, double target, boolean resetOnPulse, boolean reverse)
static Playback advance(Playback playback, double speed)
static double evaluate(CompoundTag data, double pos)
static double sample(CompoundTag data, double pos, double minimum, double maximum)
static double mapValue(CompoundTag data, double pos, double val, double minimum, double maximum)
public static final double DEFAULT_MINIMUM
public static final double DEFAULT_MAXIMUM
public static final double DEFAULT_SPEED
public static final String RESET_ON_PULSE
public static final String REVERSE
public static final Playback IDLE
record Playback(double progress, double target, boolean reverse, boolean forward)
```

[Source: CurveGraphNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/CurveGraphNode.java)

</details>

<a id="api-gradientgraphnode"></a>
<details>
<summary>GradientGraphNode — usage and parameters</summary>

Data contains the authored gradient/preset and progress is normalized input. Retain the compiled representation while data is unchanged for repeated samples; publish the returned named GraphValues.

```java
var compiled = GradientGraphNode.compile(data);
var outputs = GradientGraphNode.execute(data, progress);
```

Calls and parameter types (`graph`):

```text
static Map<String, GraphValue> samples(ColorEffectPreset preset)
static Map<String, GraphValue> execute(CompoundTag data, double value)
static Compiled compile(CompoundTag data)
static ColorEffectPreset preset(CompoundTag data)
public static final String PRESET
public static final int RESOLUTION
Compiled.int color(double value)
Compiled.GraphValue gradient()
Compiled.Map<String, GraphValue> execute(double value)
```

[Source: GradientGraphNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GradientGraphNode.java)

</details>

<a id="api-colorgraphnode"></a>
<details>
<summary>ColorGraphNode — usage and parameters</summary>

The integer is the node’s packed colour value. Returned named outputs use its declared channel/schema representation; retain that schema on both editor and executor.

```java
var outputs = ColorGraphNode.execute(0x40A0FF);
```

Calls and parameter types (`graph`):

```text
static Map<String, GraphValue> execute(int color)
public static final Map<String, String> OUTPUTS
```

[Source: ColorGraphNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/ColorGraphNode.java)

</details>

<a id="api-graphcolorvalue"></a>
<details>
<summary>GraphColorValue — usage and parameters</summary>

Element is the authored widget tag; property names the paint role. The GraphValue must use the supported gradient shape. Handle an empty Optional rather than interpreting an arbitrary map as valid colour stops.

```java
GraphColorValue.bindGradient(element, "background", gradientValue);
var ramp = GraphColorValue.gradient(gradientValue);
```

Calls and parameter types (`graph`):

```text
static Optional<ColorRamp> gradient(GraphValue val)
static Map<String, ColorRamp> gradients(CompoundTag elm)
static void bindGradient(CompoundTag elm, String property, GraphValue val)
static Optional<ColorRamp> gradient(CompoundTag elm, String property)
public static final String GRADIENTS
public static final List<String> PROPERTIES
```

[Source: GraphColorValue.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphColorValue.java)

</details>

<a id="api-targetgraphnodes"></a>
<details>
<summary>TargetGraphNodes — usage and parameters</summary>

Data is the authored target-node tag and selectedTarget is a validated ControllerDiscoveryNode or null. Register its provided definitions when adopting the built-ins; preserve side/scope identity when selecting.

```java
TargetGraphNodes.select(data, selectedTarget);
```

Calls and parameter types (`graph`):

```text
static GraphNodeDefinition targetDefinition(String namespace)
static GraphNodeDefinition getTargetsDefinition(String namespace)
static void select(CompoundTag data, @Nullable ControllerDiscoveryNode target)
static GraphValue reference(CompoundTag data)
static CompoundTag payload(GraphValue reference)
static Map<String, GraphValue> target(GraphExecutionContext ctx, Map<String, GraphValue> inputs)
static Map<String, GraphValue> getTargets(GraphExecutionContext ctx, Map<String, GraphValue> inputs)
public static final String TARGET_DATA
```

[Source: TargetGraphNodes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/TargetGraphNodes.java)

</details>

<a id="api-playergraphvalue"></a>
<details>
<summary>PlayerGraphValue — usage and parameters</summary>

Capture reads the current server player into detached typed data; reference carries only identity. Do not retain the live Player in saved node values, and do not treat a UUID supplied by the client as authenticated actor identity.

```java
GraphValue actor = PlayerGraphValue.capture(player);
GraphValue reference = PlayerGraphValue.reference(playerId);
```

Calls and parameter types (`graph`):

```text
static boolean isMapType(String type)
static GraphValue reference(@Nullable UUID id)
static GraphValue capture(@Nullable ServerPlayer player)
static GraphValue capture(@Nullable ServerPlayer player, boolean remote)
static GraphValue capture(@Nullable LivingEntity entity)
static @Nullable UUID id(GraphValue value)
static @Nullable ServerPlayer resolve(@Nullable MinecraftServer server, GraphValue value)
public static final String TYPE
```

[Source: PlayerGraphValue.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/PlayerGraphValue.java)

</details>

<a id="api-timegraphnode"></a>
<details>
<summary>TimeGraphNode — usage and parameters</summary>

`definitions` is the host’s node registry and the namespace owns the resulting type ID. This registers the schema; also wire the family’s execution/host services and dynamic ports listed below. Register once, then keep authored data/runtime state per node.

```java
definitions.register(TimeGraphNode.definition("yourmod"));
```

Calls and parameter types (`graph`):

```text
static GraphNodeDefinition definition(String namespace)
static Map<String, String> inputs(CompoundTag data)
static GraphNodePresentationRegistry.Presentation presentation()
static void initializeTimezone(CompoundTag data, String timezone)
static Map<String, GraphValue> execute(GraphExecutionContext ctx, Map<String, GraphValue> inputs)
public static final Set<String> RETIRED_INPUTS
```

[Source: TimeGraphNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/TimeGraphNode.java)

</details>

<a id="api-dimensionpressuregraphnode"></a>
<details>
<summary>DimensionPressureGraphNode — usage and parameters</summary>

`definitions` is the host’s node registry and the namespace owns the resulting type ID. This registers the schema; also wire the family’s execution/host services and dynamic ports listed below. Register once, then keep authored data/runtime state per node.

```java
definitions.register(DimensionPressureGraphNode.definition("yourmod"));
```

Calls and parameter types (`graph`):

```text
static GraphNodeDefinition definition(String namespace)
static GraphNodePresentationRegistry.Presentation presentation()
static List<String> dimensionOptions(Collection<ResourceKey<Level>> dimensions)
static Map<String, GraphValue> execute(GraphExecutionContext ctx, Map<String, GraphValue> inputs)
public static final String CURRENT_DIMENSION
```

[Source: DimensionPressureGraphNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/DimensionPressureGraphNode.java)

</details>

<a id="api-luagraphnode"></a>
<details>
<summary>LuaGraphNode — usage and parameters</summary>

`definitions` is the host’s node registry and the namespace owns the resulting type ID. This registers the schema; also wire the family’s execution/host services and dynamic ports listed below. Register once, then keep authored data/runtime state per node.

```java
definitions.register(LuaGraphNode.definition("yourmod"));
```

Calls and parameter types (`graph`):

```text
static GraphNodeDefinition definition(String namespace)
static Map<String, String> ports(CompoundTag data, boolean output)
static String validation(CompoundTag data)
public static final String SOURCE
public static final String INSTANCE
public static final String DEFAULT_SOURCE
ValidationCache.String validate(CompoundTag data)
```

[Source: LuaGraphNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/LuaGraphNode.java)

</details>

<a id="api-scriptnodeports"></a>
<details>
<summary>ScriptNodePorts — usage and parameters</summary>

Data is the authored script node, true selects output, type is its schema string, and existingPorts prevents ID collisions. Reconcile connected wires through the host when adding/removing ports; source declarations have a separate reconciliation path.

```java
String port = ScriptNodePorts.add(data, true, "number", existingPorts);
```

Calls and parameter types (`graph`):

```text
static String add(CompoundTag data, boolean output, Set<String> existing)
static CompoundTag inferred(CompoundTag ports)
static String add(CompoundTag data, boolean output, String type, Set<String> existing)
static boolean rename(CompoundTag data, String port, String requested, boolean output, Set<String> existing)
public static final List<String> TYPES
```

[Source: ScriptNodePorts.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/ScriptNodePorts.java)

</details>

<a id="api-computeclustergraphnodes"></a>
<details>
<summary>ComputeClusterGraphNodes — usage and parameters</summary>

Call from the host executor with its GraphExecutionContext and resolved input map. The host must supply the intended compute/module services; unavailable hardware should remain unavailable rather than being fabricated from the client readout.

```java
Map<String, GraphValue> outputs = ComputeClusterGraphNodes.execute(ctx, inputs);
```

Calls and parameter types (`graph`):

```text
static Map<String, GraphValue> execute(GraphExecutionContext context, Map<String, GraphValue> inputs)
```

[Source: ComputeClusterGraphNodes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/ComputeClusterGraphNodes.java)

</details>

<a id="api-computethermalnodes"></a>
<details>
<summary>ComputeThermalNodes — usage and parameters</summary>

Call from the host executor with its GraphExecutionContext and resolved input map. The host must supply the intended compute/module services; unavailable hardware should remain unavailable rather than being fabricated from the client readout.

```java
Map<String, GraphValue> outputs = ComputeThermalNodes.execute(ctx, inputs);
```

Calls and parameter types (`graph`):

```text
static Map<String, GraphValue> execute(GraphExecutionContext context, Map<String, GraphValue> inputs)
public static final GraphServiceKey<Source> SERVICE
Source.Map<String, Object> computeThermalTelemetry()
```

[Source: ComputeThermalNodes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/ComputeThermalNodes.java)

</details>

<a id="api-graphblockposition"></a>
<details>
<summary>GraphBlockPosition — usage and parameters</summary>

The BlockPos uses the target’s recorded local space. Scope/dimension are separate binding metadata; a numeric position by itself does not identify a unique world target.

```java
GraphValue value = GraphBlockPosition.value(pos);
BlockPos restored = GraphBlockPosition.read(value);
```

Calls and parameter types (`graph`):

```text
static GraphValue value(BlockPos pos)
static BlockPos read(GraphValue val)
```

[Source: GraphBlockPosition.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphBlockPosition.java)

</details>

<a id="api-graphblocksettings"></a>
<details>
<summary>GraphBlockSettings — usage and parameters</summary>

Retain settings per bound host. The maps describe graph-authored, physical-block, and default values; wiredPorts marks graph-driven settings. Apply the returned change decisions through normal setters rather than overwriting an active graph binding blindly.

```java
var changes = settings.reconcile(graphValues, blockValues, defaults, wiredPorts);
```

Calls and parameter types (`graph`):

```text
Changes reconcile(Map<String, GraphValue> graph, Map<String, GraphValue> block, Map<String, GraphValue> defaults, Set<String> wired)
record Changes(Map<String, GraphValue> graphUpdates, Map<String, GraphValue> blockUpdates)
```

[Source: GraphBlockSettings.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphBlockSettings.java)

</details>

<a id="api-graphfrequencydata"></a>
<details>
<summary>GraphFrequencyData — usage and parameters</summary>

The property identifies one frequency template in authored data. The registry provider encodes item components. These are choices, not physical transferred inventory stacks.

```java
GraphFrequencyData.write(data, "Frequency", stack, registries);
ItemStack template = GraphFrequencyData.read(data, "Frequency", registries);
```

Calls and parameter types (`graph`):

```text
static boolean hasSelection(CompoundTag data)
static ItemStack read(CompoundTag data, String property, HolderLookup.Provider registries)
static void write(CompoundTag data, String property, ItemStack stack, HolderLookup.Provider registries)
static boolean inherit(CompoundTag data, ItemStack first, ItemStack second, HolderLookup.Provider registries)
```

[Source: GraphFrequencyData.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphFrequencyData.java)

</details>

<a id="api-graphimagevalue"></a>
<details>
<summary>GraphImageValue — usage and parameters</summary>

Source is the image’s supported resource/address string. Optional metadata can accompany it, while fetch/upload remains the host’s approved service; a GraphValue is not an unrestricted network request.

```java
GraphValue image = GraphImageValue.of(sourceUrl);
String source = GraphImageValue.source(image);
```

Calls and parameter types (`graph`):

```text
static GraphValue of(String source)
static GraphValue of(String source, Map<String, ?> metadata)
static String source(GraphValue value)
```

[Source: GraphImageValue.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphImageValue.java)

</details>

<a id="api-graphwidgetvalue"></a>
<details>
<summary>GraphWidgetValue — usage and parameters</summary>

Pass detached authored canvas NBT. `capture` additionally resolves bound values using the supplied resolver. Keep presentation values separate from graph execution state and use the same encoding in WidgetCanvasRenderer.

```java
GraphValue widget = GraphWidgetValue.of(canvasData);
```

Calls and parameter types (`graph`):

```text
static boolean isGeneratedOutput(Map<String, String> outputs, String port)
static GraphValue of(CompoundTag canvas)
static GraphValue capture(CompoundTag data, CompoundTag values, UnaryOperator<CompoundTag> resolve)
static GraphValue capture(CompoundTag data, CompoundTag values, boolean constrain, UnaryOperator<CompoundTag> resolve)
static CompoundTag payload(GraphValue val)
static String summary(GraphValue val)
public static final String TYPE
public static final String VALUES
public static final String APPEARANCE
```

[Source: GraphWidgetValue.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphWidgetValue.java)

</details>

<a id="api-graphdataoperations"></a>
<details>
<summary>GraphDataOperations — usage and parameters</summary>

Length reads a typed GraphValue, while stripJson normalizes the supported text wrapper before parsing. It does not validate an arbitrary document or authorize mutation of real block data.

```java
int entries = GraphDataOperations.length(value);
String clean = GraphDataOperations.stripJson(text);
```

Calls and parameter types (`graph`):

```text
static int length(GraphValue val)
static String stripJson(String text)
```

[Source: GraphDataOperations.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphDataOperations.java)

</details>

<a id="api-graphdatadependencies"></a>
<details>
<summary>GraphDataDependencies — usage and parameters</summary>

Model is the current graph topology and the predicate identifies data-carrying edges. Recompile when topology changes; use affected nodes to invalidate dependent values after that exact source port changes.

```java
var dependencies = GraphDataDependencies.compile(model, isDataEdge);
Set<String> affected = dependencies.affectedNodes(nodeId, portId);
```

Calls and parameter types (`graph`):

```text
static GraphDataDependencies empty()
static <N extends GraphModel.Node, E extends GraphModel.Edge> GraphDataDependencies compile( GraphModel<N, E> graph, Predicate<E> dataEdge)
Set<String> affectedNodes(String nodeId, String port)
```

[Source: GraphDataDependencies.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphDataDependencies.java)

</details>

<a id="api-graphdatanbt"></a>
<details>
<summary>GraphDataNbt — usage and parameters</summary>

Use the structured authored-data representation, not GraphValue runtime values. Conversion preserves compound/list/scalar types; retain a detached tag before cross-thread use.

```java
GraphDataValue value = GraphDataNbt.fromTag(tag);
Tag restored = GraphDataNbt.toTag(value);
```

Calls and parameter types (`graph`):

```text
static GraphDataValue fromTag(Tag tag)
static Tag toTag(GraphDataValue value)
static GraphDataValue.CompoundValue fromCompound(CompoundTag tag)
static CompoundTag toCompound(GraphDataValue.CompoundValue value)
```

[Source: GraphDataNbt.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphDataNbt.java)

</details>

<a id="api-graphstructuredfields"></a>
<details>
<summary>GraphStructuredFields — usage and parameters</summary>

Payload is the structured NBT, keys is its accepted ordered field set, decode maps a selected Tag to your value, and missing supplies the intended fallback. Validate field selection instead of exposing unrelated NBT paths.

```java
var selected = GraphStructuredFields.select(payload, orderedKeys, requestedKey,
        decode, missing);
```

Calls and parameter types (`graph`):

```text
static <V> V select(CompoundTag payload, Collection<String> keys, String key, Function<Tag, V> decoder, Supplier<V> missing)
static <V> V selectJson(String text, String key, Function<JsonElement, V> decoder, Supplier<V> missing)
```

[Source: GraphStructuredFields.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphStructuredFields.java)

</details>

<a id="api-commandgraphnode"></a>
<details>
<summary>CommandGraphNode — usage and parameters</summary>

Call only with a server context carrying the intended command policy and actor. Inputs follow the provided node definition; registration does not enable operator authority. Return host validation failures rather than executing commands from a preview.

```java
var outputs = CommandGraphNode.execute(ctx, inputs);
```

Calls and parameter types (`graph`):

```text
static GraphNodeDefinition definition(String namespace)
static Map<String, GraphValue> execute(GraphExecutionContext ctx, Map<String, GraphValue> inputs)
```

[Source: CommandGraphNode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/CommandGraphNode.java)

</details>

<a id="api-commandexecutionpolicy"></a>
<details>
<summary>CommandExecutionPolicy — usage and parameters</summary>

Expose this typed policy in the host’s graph services. It controls availability, not player permission: the server still uses the validated command source and target rules before executing a pulse.

```java
CommandExecutionPolicy policy = () -> commandsEnabled;
```

Calls and parameter types (`graph`):

```text
@FunctionalInterface public interface CommandExecutionPolicy
boolean isEnabled()
```

[Source: CommandExecutionPolicy.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/CommandExecutionPolicy.java)

</details>

<a id="api-commandsubmission"></a>
<details>
<summary>CommandSubmission — usage and parameters</summary>

The booleans describe the current retained command. REFRESH updates live input without restarting the same completed request; PULSE expresses an explicit new execution intent.

```java
boolean keep = CommandSubmission.REFRESH.retainsExisting(sameRequest, active, completed);
```

Calls and parameter types (`graph`):

```text
PULSE
REFRESH
boolean retainsExisting(boolean sameRequest, boolean active, boolean completed)
```

[Source: CommandSubmission.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/CommandSubmission.java)

</details>

<a id="api-hudinteractionports"></a>
<details>
<summary>HudInteractionPorts — usage and parameters</summary>

Data is the authored HUD node and declaredPorts is the current schema. Use the returned order on both editor and executor; typed interaction ports still require authenticated server dispatch.

```java
HudInteractionPorts.synchronize(data);
var ordered = HudInteractionPorts.ordered(data, declaredPorts);
```

Calls and parameter types (`graph`):

```text
static boolean isValueType(CompoundTag data, String port, String type)
static void synchronize(CompoundTag data)
static Map<String, String> ordered(CompoundTag data, Map<String, String> ports)
static boolean changed(CompoundTag previous, CompoundTag next)
```

[Source: HudInteractionPorts.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/HudInteractionPorts.java)

</details>

<a id="api-graphtextinputs"></a>
<details>
<summary>GraphTextInputs — usage and parameters</summary>

The authored node tag owns its text-input fields. Persist the returned stable port ID and reconcile wires when removing it. `remove(data, port)` reports whether a field was removed.

```java
String port = GraphTextInputs.add(data);
Map<String, String> schema = GraphTextInputs.inputs(data);
```

Calls and parameter types (`graph`):

```text
static Map<String, String> inputs(CompoundTag data)
static String add(CompoundTag data)
static boolean remove(CompoundTag data, String port)
static String join(CompoundTag data, Function<String, String> values)
static CompiledJoin compileJoin(CompoundTag data)
public static final String CONFIGURED_TAG
public static final int MAX_INPUTS
record CompiledJoin(List<String> ports)
```

[Source: GraphTextInputs.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphTextInputs.java)

</details>

<a id="api-hudtextinputreset"></a>
<details>
<summary>HudTextInputReset — usage and parameters</summary>

Call when initializing an authored text-input element. The tag receives the shared reset/default settings; running timers belong to a retained host reset instance rather than the renderer.

```java
HudTextInputReset.applyDefaults(element);
```

Calls and parameter types (`graph`):

```text
static void applyDefaults(CompoundTag element)
boolean isEmpty()
boolean hasRunning()
void submitted(String key, long tick)
boolean update(String key, boolean enabled, double seconds, long tick)
void retainKeys(Predicate<String> valid)
void clear()
CompoundTag save()
void load(CompoundTag data)
public static final String RESET
public static final String RESET_TIME
public static final double DEFAULT_SECONDS
```

[Source: HudTextInputReset.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/HudTextInputReset.java)

</details>

<a id="api-graphsoundplayback"></a>
<details>
<summary>GraphSoundPlayback — usage and parameters</summary>

Retain playback per execution owner. Stable node ID identifies one sound; Settings carries sound ID, world/relative position, volume, pitch, and loop. Start on execution pulse, update ordinary control inputs, and stop on release/removal.

```java
playback.start(nodeId, settings);
playback.update(nodeId, liveSettings);
playback.stop(nodeId);
```

Calls and parameter types (`graph`):

```text
void start(String id, Settings settings)
boolean stop(String id)
Settings settings(String id)
boolean isEmpty()
Set<String> ids()
void clear()
Settings update(String id, Settings controls)
record Settings(String sound, boolean world, double x, double y, double z, float volume, float pitch, boolean loop)
```

[Source: GraphSoundPlayback.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphSoundPlayback.java)

</details>

Command execution needs the host's explicit policy and server authority. `CommandSubmission.PULSE` starts an explicit request; `REFRESH` updates a retained request. Repeatedly refreshing the same completed command should not restart its side effects.

## Runtime Observation and Streaming

Keep live values and execution pulses separate from the graph document. [GraphRuntimeJournal](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphRuntimeJournal.java) records ordered value changes and every pulse:

```java
journal.value(GraphRuntimeJournal.Channel.OUTPUT, "engine:speed",
        GraphValue.number(speed), tick, graphRevision, playerId);
journal.pulse("engine:done", tick, graphRevision, playerId);
```

`journal` is your retained `GraphRuntimeJournal<GraphValue>` and the remaining values describe the current host execution. Read changes using the subscriber's stream UUID and last sequence. A reset requires rebuilding that consumer's baseline; pulses are events and must not be collapsed into the newest numeric value.

| API | Host responsibility |
| --- | --- |
| [GraphRuntimeReplica](#api-graphruntimereplica) | Accept ordered changes against the correct base, applying values and delivering pulses separately. |
| [GraphRuntimeProjection](#api-graphruntimeprojection) | Add personal overrides while retaining the source stream's ordering. |
| [GraphRuntimeValueStream.Encoder](#api-graphruntimevaluestream.encoder) | `prepare` a structured publication, then `commit` only after its ordered transfer is accepted. |
| [GraphRuntimeValueStream.Decoder](#api-graphruntimevaluestream.decoder) | Decode against the matching retained value baseline; clear on stream reset. |
| [GraphRuntimeNbt](#api-graphruntimenbt), [GraphValuePayload](#api-graphvaluepayload) | Encode bounded runtime/value data without replacing the graph document. |
| [GraphTelemetryDemand](#api-graphtelemetrydemand) | Subscribe only the node/port keys visible consumers need; unsubscribe when a consumer closes. |
| [GraphObservation](#api-graphobservation) | Mark changed producers, invalidate dependencies, then `flush` demanded previews on the owner thread. |
| [GraphValueMirrors](#api-graphvaluemirrors), [GraphValueSelection](#api-graphvalueselection) | Maintain/select existing runtime keys without rescanning the graph for every value. |

<a id="api-graphruntimereplica"></a>
<details>
<summary>GraphRuntimeReplica — usage and parameters</summary>

Retain a GraphRuntimeReplica<V> on the receiving side. Base sequence must match its accepted stream; update is GraphRuntimeJournal.Update<V>. The callback receives every pulse independently; request a reset baseline after a rejected update.

```java
boolean accepted = replica.accept(baseSequence, update, receivePulse);
```

Calls and parameter types (`graph`):

```text
GraphRuntimeReplica()
boolean accept(long base, GraphRuntimeJournal.Update<V> update, Consumer<GraphRuntimeJournal.Event<V>> pulses)
Map<String, V> values(GraphRuntimeJournal.Channel channel)
UUID streamId()
long sequence()
void clear()
```

[Source: GraphRuntimeReplica.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphRuntimeReplica.java)

</details>

<a id="api-graphruntimeprojection"></a>
<details>
<summary>GraphRuntimeProjection — usage and parameters</summary>

Retain per viewer. Personal values map Channel to keyed values, lookup reads the shared current value, and the flag reports changed metadata. Preserve source stream/sequence when building the viewer’s ordered publication.

```java
var projected = projection.project(sourceUpdate, personalValues, lookup, metadataChanged);
```

Calls and parameter types (`graph`):

```text
UUID sourceStream()
long sourceSequence()
long sequence()
GraphRuntimeJournal.Update<V> project(GraphRuntimeJournal.Update<V> source, Map<GraphRuntimeJournal.Channel, Map<String, V>> next, BiFunction<GraphRuntimeJournal.Channel, String, V> lookup, boolean metadataChanged)
```

[Source: GraphRuntimeProjection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphRuntimeProjection.java)

</details>

<a id="api-graphruntimevaluestream"></a>
<details>
<summary>GraphRuntimeValueStream — usage and parameters</summary>

Encoder is a retained GraphRuntimeValueStream.Encoder<V> created with your value-to-CompoundTag function. Prepare does not commit the transmission baseline; commit only after ordered transport accepts it. The receiver’s Decoder<V> uses the matching decode function.

```java
CompoundTag payload = encoder.prepare(update);
if (send.test(payload)) encoder.commit();
```

Calls and parameter types (`graph`):

```text
static <V> GraphRuntimeJournal.Update<CompoundTag> snapshot(GraphRuntimeJournal.Update<V> update, Function<V, CompoundTag> encode)
EncodingCache.EncodingCache(Function<V, CompoundTag> encode, long byteLimit)
EncodingCache.CompoundTag encode(V value, long epoch)
EncodingCache.void clear()
Encoder.Encoder(Function<V, CompoundTag> encode)
Encoder.CompoundTag prepare(GraphRuntimeJournal.Update<V> update)
Encoder.void commit()
Encoder.void clear()
Decoder.Decoder(Function<CompoundTag, V> decode)
Decoder.GraphRuntimeJournal.Update<V> read(CompoundTag root)
Decoder.void clear()
```

[Source: GraphRuntimeValueStream.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphRuntimeValueStream.java)

</details>

<a id="api-graphruntimenbt"></a>
<details>
<summary>GraphRuntimeNbt — usage and parameters</summary>

Update carries journal stream/sequence/events. Encoder/decoder functions convert one V to/from its typed CompoundTag. Transport ordering, authorization, and reset handling remain with the host.

```java
CompoundTag payload = GraphRuntimeNbt.write(update, encodeValue);
var restored = GraphRuntimeNbt.read(payload, decodeValue);
```

Calls and parameter types (`graph`):

```text
static <V> CompoundTag write(GraphRuntimeJournal.Update<V> update, Function<V, CompoundTag> encode)
static <V> GraphRuntimeJournal.Update<V> read(CompoundTag root, Function<CompoundTag, V> decode)
```

[Source: GraphRuntimeNbt.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphRuntimeNbt.java)

</details>

<a id="api-graphvaluepayload"></a>
<details>
<summary>GraphValuePayload — usage and parameters</summary>

Capture creates the owned value snapshot. Read without mutation through readTag, or request a detached mutable copy as shown. Do not mutate a borrowed shared payload to edit another consumer’s value.

```java
var owned = GraphValuePayload.capture(tag);
CompoundTag editable = owned.copyTag();
```

Calls and parameter types (`graph`):

```text
static GraphValuePayload capture(CompoundTag tag)
static GraphValuePayload text(String text)
GraphValuePayload copy()
CompoundTag readTag()
CompoundTag mutableTag()
CompoundTag copyTag()
boolean mutable()
String text()
int sizeInBytes()
int hashCode()
boolean equals(Object other)
```

[Source: GraphValuePayload.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValuePayload.java)

</details>

<a id="api-graphtelemetrydemand"></a>
<details>
<summary>GraphTelemetryDemand — usage and parameters</summary>

Retain demand per host. Reader is a stable owner identity and keys use the host’s node:port encoding. Unsubscribe when that consumer hides/closes; the union controls sampling, not permission to read every port.

```java
demand.subscribe(readerId, Set.of("engine:speed"));
boolean wanted = demand.requested("engine:speed");
```

Calls and parameter types (`graph`):

```text
void subscribe(Object reader, Collection<K> ports)
void unsubscribe(Object reader)
boolean requested(K port)
Set<K> ports()
long revision()
void clear()
```

[Source: GraphTelemetryDemand.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphTelemetryDemand.java)

</details>

<a id="api-graphobservation"></a>
<details>
<summary>GraphObservation — usage and parameters</summary>

Dependencies map produced keys to sources; polled lists sources without change notifications, and refresh observes one key. All methods run on the owner thread. Unsubscribe removed readers and notify producer changes rather than polling everything.

```java
var observation = new GraphObservation<String>(dependencies, polled, refresh);
observation.subscribe(readerId, requestedKeys);
observation.changed("engine:speed");
observation.flush(gameTick);
```

Calls and parameter types (`graph`):

```text
GraphObservation(Map<K, ? extends Collection<K>> dependencies, Collection<K> polled, Consumer<K> refresh)
void subscribe(Object reader, Set<K> requested)
void unsubscribe(Object reader)
boolean isEmpty()
long refreshCount()
void changed(K source)
void invalidate(K key)
void produced(K key, long tick)
void flush(long tick)
```

[Source: GraphObservation.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphObservation.java)

</details>

<a id="api-graphvaluemirrors"></a>
<details>
<summary>GraphValueMirrors — usage and parameters</summary>

Live is the current keyed value map, predicate marks keys whose retained value is authoritative, and fallback samples an unavailable/non-authoritative source. This preserves a real produced output rather than replacing it during a diagnostic read.

```java
GraphValue value = GraphValueMirrors.sample(live, key, authoritative, fallback);
```

Calls and parameter types (`graph`):

```text
static <V> V sample(Map<String, V> live, String key, Predicate<String> authoritative, Supplier<V> fallback)
static <V> Map<String, V> merge(Map<String, V> live, Map<String, V> sampled, Predicate<String> authoritative)
```

[Source: GraphValueMirrors.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValueMirrors.java)

</details>

<a id="api-graphvalueselection"></a>
<details>
<summary>GraphValueSelection — usage and parameters</summary>

Constructor values are selected node IDs; test receives an existing node:port key. Use for filtering runtime updates without scanning topology per value; it does not select a port on an unrelated similarly named node.

```java
var selected = new GraphValueSelection(Set.of("engine", "sensor"));
boolean included = selected.test("engine:speed");
```

Calls and parameter types (`graph`):

```text
GraphValueSelection(Set<String> nodeIds)
boolean test(String key)
```

[Source: GraphValueSelection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValueSelection.java)

</details>

<a id="api-graphruntimevaluestream.encoder"></a>
<details>
<summary>GraphRuntimeValueStream.Encoder — usage and parameters</summary>

Retain one encoder per ordered reader stream. encodeValue produces a detached CompoundTag for one value; update is the journal update. Commit after transport admission, and clear/reset if an admitted asynchronous publication later fails.

```java
var encoder = new GraphRuntimeValueStream.Encoder<GraphValue>(encodeValue);
CompoundTag payload = encoder.prepare(update);
if (send.test(payload)) encoder.commit();
```

Calls and parameter types (`graph`):

```text
Encoder(Function<V, CompoundTag> encode)
CompoundTag prepare(GraphRuntimeJournal.Update<V> update)
void commit()
void clear()
```

[Source: GraphRuntimeValueStream.Encoder.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphRuntimeValueStream.java)

</details>

<a id="api-graphruntimevaluestream.decoder"></a>
<details>
<summary>GraphRuntimeValueStream.Decoder — usage and parameters</summary>

Retain the decoder with that receiving stream. decodeValue converts a value CompoundTag to GraphValue and payload came from the matching encoder. Clear on reset/owner change and enforce journal sequence before applying its values.

```java
var decoder = new GraphRuntimeValueStream.Decoder<GraphValue>(decodeValue);
var update = decoder.read(payload);
```

Calls and parameter types (`graph`):

```text
Decoder(Function<CompoundTag, V> decode)
GraphRuntimeJournal.Update<V> read(CompoundTag root)
void clear()
```

[Source: GraphRuntimeValueStream.Decoder.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphRuntimeValueStream.java)

</details>

For example, retain a display's demand while it is visible:

```java
demand.subscribe(displayOwner, Set.of("engine:speed"));
```

`demand` is your `GraphTelemetryDemand<String>`. Later call `unsubscribe(displayOwner)`. The union of visible subscriptions determines sampling work; one display should not cause every graph port to be observed.

## Evaluation, Profiling, and Editor Tools

`GraphEvaluationState` isolates diagnostic writes from the real runtime state. `GraphEvaluationCache` discards context-sensitive results when the player/evaluation context changes. `GraphIncrementalCache.read` retains pure outputs between frames and tracks dependencies actually read; call `invalidate` after external invalidation. Pulses and effectful/stateful operations remain non-retained.

`GraphProfiler` brackets ticks and compiled node execution, then supplies `GraphProfile` snapshots. `GraphProfileNbt` transports those snapshots and `GraphProfileFormat` formats them. `GraphLoadMeter` reports aggregate load. Profiling measures real elapsed work; compute admission uses the host's gameplay budget as described in [Machines](machines.md#compute-pools-and-thermal-state).

| Editor task | API |
| --- | --- |
| Browse/search categories and named variables/events | [GraphNodeBrowser](#api-graphnodebrowser), [GraphCanvasSearch](#api-graphcanvassearch). |
| Draw node layout and ordered ports | [GraphNodeLayout](#api-graphnodelayout), [GraphTargetPortLayout](#api-graphtargetportlayout), [GraphPortIndex](#api-graphportindex). |
| Pan, zoom, and transform pointer coordinates | [graph.render.GraphViewport](#api-graphviewport), [GraphEdgePan](#api-graphedgepan). |
| Draw/route wires and callouts | [GraphWireGeometry](#api-graphwiregeometry), [GraphWireRouteCache](#api-graphwireroutecache), [GraphCalloutLayout](#api-graphcalloutlayout), [GraphTextLayout](#api-graphtextlayout). |
| Inspect structured values | [GraphValueTree](#api-graphvaluetree), [GraphValueOutline](#api-graphvalueoutline), [GraphValuePreview](#api-graphvaluepreview), [GraphValueText](#api-graphvaluetext), [GraphNumberDisplay](#api-graphnumberdisplay). |
| Pin inspections without changing a graph | [GraphPortInspectorPins](#api-graphportinspectorpins), [GraphPortInspection](#api-graphportinspection). |
| Preserve authored input edits during a live merge | [GraphPortValueEdits](#api-graphportvalueedits), [GraphReconciliation](#api-graphreconciliation). |
| Keep modal callbacks attached after remote record replacement | [graph.edit.GraphDocumentReferences](#api-graphdocumentreferences). |
| Normalize aliases, data tables, and connections | [GraphNodeAlias](#api-graphnodealias), [GraphDataTables](#api-graphdatatables), [GraphConnections](#api-graphconnections). |

<a id="api-graphnodebrowser"></a>
<details>
<summary>GraphNodeBrowser — usage and parameters</summary>

Inputs are the host’s current names and display/search text. Use stable NamedAccess IDs for selection and its label/search text for presentation; do not serialize translated titles as type IDs.

```java
var accesses = GraphNodeBrowser.namedAccesses(variableNames, eventNames);
boolean matches = GraphNodeBrowser.matches(query, title, category);
```

Calls and parameter types (`graph`):

```text
static List<NamedAccess> namedAccesses(Collection<String> variables, Collection<String> events)
static NamedAccess namedAccess(String id)
static boolean matches(String query, String... fields)
static boolean standaloneExecutionSource(Map<String, String> inputs, Map<String, String> outputs)
static List<String> categories(Collection<String> preferred, Collection<String> available, Function<String, String> label)
static <T> List<Group<T>> groups(Collection<T> entries, Function<T, String> category, Collection<String> preferred, Function<String, String> label, Function<T, String> name)
Access: GET, SET, ON, SEND
record NamedAccess(String name, Access action)
record Group<T>(String category, List<T> entries)
```

[Source: GraphNodeBrowser.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphNodeBrowser.java)

</details>

<a id="api-graphcanvassearch"></a>
<details>
<summary>GraphCanvasSearch — usage and parameters</summary>

`nodeLabel` reads a node’s searchable label. False selects the next match; true the previous one. Handle an empty result and pan using the selected node’s actual graph position.

```java
var matches = GraphCanvasSearch.matches(nodes, query, nodeLabel);
var next = GraphCanvasSearch.next(matches, selectedNodeId, false);
```

Calls and parameter types (`graph`):

```text
static <N extends GraphModel.Node> List<N> matches(Collection<N> nodes, String query, Function<N, String> label)
static <N extends GraphModel.Node> N next(List<N> matches, String current, boolean previous)
```

[Source: GraphCanvasSearch.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphCanvasSearch.java)

</details>

<a id="api-graphnodelayout"></a>
<details>
<summary>GraphNodeLayout — usage and parameters</summary>

Port IDs are in authored order and row height is graph-canvas units. Use this returned layout in both painting and port hit-testing so collapsed/sectioned rows remain aligned.

```java
var rows = GraphNodeLayout.portRows(portIds, 18);
```

Calls and parameter types (`graph`):

```text
static Frame frame(int height, double scale, int titleSourceHeight, int footerSourceHeight)
static PortRows portRows(Collection<String> ports, int rowHeight)
static PortRows rows(Collection<Row> rows)
static int width(Collection<String> labels, ToIntFunction<String> measure, int minimum, int maximum, int padding)
record Frame(int titleHeight, int bodyHeight, int footerHeight)
record Row(String port, int height)
record PortRows(Map<String, Integer> offsets, int height)
```

[Source: GraphNodeLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphNodeLayout.java)

</details>

<a id="api-graphtargetportlayout"></a>
<details>
<summary>GraphTargetPortLayout — usage and parameters</summary>

Each Target contains its stable ID/label and Port declarations. True merges like ports and returns dispatch bindings back to each target/port; use those bindings instead of guessing a physical target from the displayed merged name.

```java
var layout = GraphTargetPortLayout.compose(targetSchemas, true);
```

Calls and parameter types (`graph`):

```text
static Layout compose(Collection<Target> targets, boolean mergeLikePorts)
static Layout compose(Collection<Target> targets, boolean mergeLikePorts, Map<String, String> stableTargetIds)
static Layout compose(Collection<Target> targets, boolean mergeLikePorts, Map<String, String> stableTargetIds, Set<String> targetSpecificPorts)
record Target(String id, String label, Collection<Port> ports)
record Port(String id, String label, String type, List<String> options)
record Binding(String targetId, String portId)
record Section(String id, String label, List<String> ports)
record Layout(Map<String, String> ports, Map<String, String> labels, Map<String, List<String>> options, Map<String, List<Binding>> bindings, List<Section> sections)
```

[Source: GraphTargetPortLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphTargetPortLayout.java)

</details>

<a id="api-graphportindex"></a>
<details>
<summary>GraphPortIndex — usage and parameters</summary>

Order is the port-ID sequence, sections are your grouped records, and sectionPorts extracts each group’s IDs. Rebuild after schema changes; the index accelerates lookup without replacing authored grouping.

```java
var index = GraphPortIndex.of(order, sections, sectionPorts);
var section = index.section(portId);
```

Calls and parameter types (`graph`):

```text
static <S> GraphPortIndex<S> of(Collection<String> order, Collection<S> sections, Function<S, ? extends Collection<String>> members)
S section(String port)
S startingAt(String port)
```

[Source: GraphPortIndex.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphPortIndex.java)

</details>

<a id="api-graphviewport"></a>
<details>
<summary>GraphViewport — usage and parameters</summary>

Origin/pan are screen/canvas offsets and zoom is the positive scale. Use inverse conversion for input and forward conversion for drawing; zoomAt preserves the point under the pointer.

```java
var viewport = new GraphViewport(left, top, panX, panY, zoom);
double graphX = viewport.graphX(mouseX);
double screenX = viewport.screenX(nodeX);
```

Calls and parameter types (`graph.render`):

```text
record GraphViewport(double originX, double originY, double panX, double panY, double zoom)
double screenX(double graphX)
double screenY(double graphY)
double graphX(double screenX)
double graphY(double screenY)
GraphViewport centerOn(double graphX, double graphY, double canvasWidth, double canvasHeight)
double graphDistance(double screenPixels)
GraphViewport zoomAt(double screenX, double screenY, double nextZoom)
GraphViewport panBy(double screenX, double screenY)
static double snapCoordinate(double coordinate, double step)
```

[Source: GraphViewport.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/render/GraphViewport.java)

</details>

<a id="api-graphedgepan"></a>
<details>
<summary>GraphEdgePan — usage and parameters</summary>

Create with margin pixels and pixels-per-second speed, then retain during the drag. Bounds are screen pixels and the long clock is monotonic nanoseconds. Apply returned x/y through the current viewport.

```java
var delta = edgePan.sample(dragging, mouseX, mouseY,
        left, top, right, bottom, System.nanoTime());
```

Calls and parameter types (`graph.render`):

```text
GraphEdgePan(double margin, double pixelsPerSecond)
Offset sample(boolean active, double mouseX, double mouseY, double left, double top, double right, double bottom, long nowNanos)
record Offset(double x, double y)
```

[Source: GraphEdgePan.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/render/GraphEdgePan.java)

</details>

<a id="api-graphwiregeometry"></a>
<details>
<summary>GraphWireGeometry — usage and parameters</summary>

All coordinates share the graph or screen frame chosen by the caller. Use the same geometry for drawing and squared hit-distance testing, converting the pointer tolerance into that frame.

```java
var segments = GraphWireGeometry.segments(fromX, fromY, toX, toY);
double distance = GraphWireGeometry.distanceSquaredToWire(mouseX, mouseY, fromX, fromY, toX, toY);
```

Calls and parameter types (`graph.render`):

```text
static List<Segment> segments(double x1, double y1, double x2, double y2)
static Point pointAt(double x1, double y1, double x2, double y2, double amount)
static double distanceSquaredToWire(double x, double y, double x1, double y1, double x2, double y2)
static Path route(Endpoint source, Endpoint target, List<Bounds> obstacles, Mode mode, double clearance, boolean avoidNodes)
static Path route(Endpoint source, Endpoint target, List<Bounds> obstacles, Mode mode, double clearance)
static Point rerouteDirection(Point center, List<Point> upstream, List<Point> downstream)
Mode: STRAIGHT, SMOOTH, BEZIER, ROUNDED
record Point(double x, double y)
record Segment(Point start, Point end)
record Bounds(double left, double top, double right, double bottom)
record Endpoint(Point position, Point outward, Bounds owner)
record Bezier(Point start, Point control1, Point control2, Point end)
Path.Path(List<Point> points)
Path.List<Point> points()
Path.List<Segment> segments()
Path.double length()
Path.Bounds bounds()
Path.List<Bezier> beziers()
Path.boolean intersects(Bounds rect)
Path.static Path fromBeziers(List<Bezier> curves)
Path.Point pointAt(double amount)
Path.double distanceSquared(double x, double y)
```

[Source: GraphWireGeometry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/render/GraphWireGeometry.java)

</details>

<a id="api-graphwireroutecache"></a>
<details>
<summary>GraphWireRouteCache — usage and parameters</summary>

Retain one cache per editor. Maps contain node Bounds and wire Connections by stable IDs; mode selects routing, clearance is in graph units, and true avoids nodes. Read paths() after updating changed topology/layout.

```java
routes.update(nodeBounds, connections, mode, clearance, true);
```

Calls and parameter types (`graph.render`):

```text
Map<String, Path> paths()
Work lastUpdate()
void update(Map<String, Bounds> bounds, Map<String, Connection> connections, Mode mode, double clearance, boolean avoiding)
Path preview(Endpoint source, Endpoint target)
void clear()
record Connection(Endpoint source, Endpoint target)
record Work(int updated, int detours)
```

[Source: GraphWireRouteCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/render/GraphWireRouteCache.java)

</details>

<a id="api-graphcalloutlayout"></a>
<details>
<summary>GraphCalloutLayout — usage and parameters</summary>

Node coordinates/width use graph units, while the layout supplies consistent bubble geometry. The viewport maps screen pointer input into that same frame.

```java
var bubble = GraphCalloutLayout.above(nodeX, nodeY, nodeWidth, 160, 60);
boolean hovered = bubble.contains(viewport, mouseX, mouseY);
```

Calls and parameter types (`graph.render`):

```text
record GraphCalloutLayout(double x, double y, int width, int height)
static GraphCalloutLayout above(double x, double y, double nodeWidth, int width, int height)
boolean contains(GraphViewport viewport, double screenX, double screenY)
boolean intersects(GraphViewport viewport, double left, double top, double right, double bottom)
GraphCalloutLayout fitWithin(GraphViewport viewport, double left, double top, double right, double bottom)
```

[Source: GraphCalloutLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/render/GraphCalloutLayout.java)

</details>

<a id="api-graphtextlayout"></a>
<details>
<summary>GraphTextLayout — usage and parameters</summary>

The measuring function returns text width and the integer is the available width in matching units. Use the same font/scale when drawing the result.

```java
String shown = GraphTextLayout.ellipsize(label, font::width, 120);
```

Calls and parameter types (`graph.render`):

```text
static String ellipsize(String val, ToIntFunction<String> measure, int width)
```

[Source: GraphTextLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/render/GraphTextLayout.java)

</details>

<a id="api-graphvaluetree"></a>
<details>
<summary>GraphValueTree — usage and parameters</summary>

Retain the browser state while root values update. Key names remain intact and 32 bounds the page. Use back/scroll/reset for navigation; do not retain obsolete child values independently of the current root.

```java
tree.enter(root, "engine");
var rows = tree.entries(root, 32);
```

Calls and parameter types (`graph`):

```text
List<String> path()
int offset()
GraphValue current(GraphValue root)
GraphValue parent(GraphValue root)
List<Entry> entries(GraphValue root, int pageSize)
boolean enter(GraphValue root, String key)
boolean back()
void reset()
void scroll(GraphValue root, int amount, int pageSize)
static int size(GraphValue val)
record Entry(String key, GraphValue value)
```

[Source: GraphValueTree.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValueTree.java)

</details>

<a id="api-graphvalueoutline"></a>
<details>
<summary>GraphValueOutline — usage and parameters</summary>

Retain the outline’s expanded paths with the inspector. Root is the current GraphValue and maximumRows bounds rendering; handle the truncated flag instead of expanding an unbounded live map.

```java
outline.toggle(root, List.of("engine"));
var visible = outline.snapshot(root, 100);
```

Calls and parameter types (`graph`):

```text
GraphValueOutline()
List<String> selected()
GraphValue selectedValue(GraphValue root)
void select(GraphValue root, List<String> path)
boolean toggle(GraphValue root, List<String> path)
Snapshot snapshot(GraphValue root, int maximumRows)
static boolean isCollection(GraphValue val)
static GraphValue resolve(GraphValue root, List<String> path)
record Row(List<String> path, String key, GraphValue value, int depth, boolean collection, boolean expanded)
record Snapshot(List<Row> rows, boolean truncated)
```

[Source: GraphValueOutline.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValueOutline.java)

</details>

<a id="api-graphvaluepreview"></a>
<details>
<summary>GraphValuePreview — usage and parameters</summary>

Pass serialized typed-value NBT and a character limit. Use for bounded hover text, not a save/export of the complete value; the original data remains available to a dedicated inspector.

```java
String text = GraphValuePreview.text(tag, 160);
```

Calls and parameter types (`graph`):

```text
static String text(Tag tag, int limit)
static Map<String, String> entryTypes(CompoundTag payload, Collection<String> keys, int limit)
```

[Source: GraphValuePreview.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValuePreview.java)

</details>

<a id="api-graphvaluetext"></a>
<details>
<summary>GraphValueText — usage and parameters</summary>

Type is the declared port type and text is the local edit. Handle parse failure before sending/applying a value. The shared formatter keeps a supported value readable without changing its runtime type.

```java
GraphValue value = GraphValueText.parse("number", typedText);
String text = GraphValueText.format(value);
```

Calls and parameter types (`graph`):

```text
static GraphValue parse(String type, String text)
static String format(GraphValue value)
```

[Source: GraphValueText.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphValueText.java)

</details>

<a id="api-graphnumberdisplay"></a>
<details>
<summary>GraphNumberDisplay — usage and parameters</summary>

The tag owns the display preference; it does not change numeric execution precision. Save the setting through the normal authored edit path and use numericType before applying it to nonnumeric content.

```java
GraphNumberDisplay.setPrecise(elementData, true);
boolean precise = GraphNumberDisplay.precise(elementData);
```

Calls and parameter types (`graph`):

```text
static boolean precise(CompoundTag data)
static void setPrecise(CompoundTag data, boolean precise)
static boolean numericType(String type)
static String format(double value, boolean precise)
static boolean supportsNumericPorts(Map<String, String> inputs, Map<String, String> outputs)
static boolean hasNumericPorts(Map<String, String> inputs, Map<String, String> outputs, BiFunction<String, Boolean, String> resolvedType)
public static final String PRECISE_VALUES_TAG
public static final String PRECISE_WIDTH_SAMPLE
```

[Source: GraphNumberDisplay.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphNumberDisplay.java)

</details>

<a id="api-graphportinspectorpins"></a>
<details>
<summary>GraphPortInspectorPins — usage and parameters</summary>

Scope identifies the graph/view and the booleans select output and pinned state. Retain locally; the Path constructor persists pins and can throw IOException. Pins are UI preferences, not graph topology edits.

```java
var pins = GraphPortInspectorPins.inMemory();
pins.setPinned(scope, new GraphPortInspectorPins.Port(nodeId, portId, true), true);
```

Calls and parameter types (`graph`):

```text
GraphPortInspectorPins(Path file) throws IOException
static GraphPortInspectorPins inMemory()
Set<Port> ports(String scope)
void setPinned(String scope, Port port, boolean pinned) throws IOException
State state(String scope, Port port)
void setState(String scope, Port port, State state) throws IOException
record Port(String nodeId, String name, boolean output)
Mode: SIMPLE, ADVANCED, GUI
record State(double x, double y, Mode mode, int width, int height)
```

[Source: GraphPortInspectorPins.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphPortInspectorPins.java)

</details>

<a id="api-graphportinspection"></a>
<details>
<summary>GraphPortInspection — usage and parameters</summary>

Label/type/output describe the exact hovered port; value is its current detached GraphValue and preview supplies supported typed preview information. Do not evaluate effects just to construct this view.

```java
var inspection = new GraphPortInspection(label, "number", true, value, preview);
```

Calls and parameter types (`graph`):

```text
record GraphPortInspection(String label, String declaredType, boolean output, String source, GraphValue value, Preview preview, GraphValue gui)
GraphPortInspection(String label, String declaredType, boolean output, String source, GraphValue value, Preview preview)
GraphPortInspection(String label, String declaredType, boolean output, GraphValue value, Preview preview)
String resolvedType()
static String primaryOutput(Map<String, String> outputs)
GraphValue displayValue()
static Preview preview(String type, GraphValue val)
String summary()
List<Row> rows()
static int color(GraphValue val)
List<Integer> colors()
Preview: NONE, COLOR, IMAGE, GRADIENT, WIDGET, CODE
record Row(String path, String type, String text, GraphValue value)
```

[Source: GraphPortInspection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphPortInspection.java)

</details>

<a id="api-graphportvalueedits"></a>
<details>
<summary>GraphPortValueEdits — usage and parameters</summary>

Mark after an explicit authored value edit. The host merge uses that key to distinguish user intent from an older live snapshot. Clear the markers at the appropriate accepted-save boundary.

```java
GraphPortValueEdits.mark(nodeData, portId);
```

Calls and parameter types (`graph`):

```text
static void mark(CompoundTag data, String key)
static boolean contains(CompoundTag data, String key)
static void clear(CompoundTag data)
public static final String TAG
```

[Source: GraphPortValueEdits.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphPortValueEdits.java)

</details>

<a id="api-graphreconciliation"></a>
<details>
<summary>GraphReconciliation — usage and parameters</summary>

The predicate selects actual host node records. The helper reconciles connected edges along with removal; validate the edit and report the returned removed nodes rather than mutating a detached list and assuming the live graph changed.

```java
var removed = GraphReconciliation.removeNodes(model, shouldRemove);
```

Calls and parameter types (`graph`):

```text
static <N extends GraphModel.Node, E extends GraphModel.Edge> List<N> removeNodes( GraphModel<N, E> graph, Predicate<? super N> removed)
```

[Source: GraphReconciliation.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphReconciliation.java)

</details>

<a id="api-graphdocumentreferences"></a>
<details>
<summary>GraphDocumentReferences — usage and parameters</summary>

Retain the weak reference manager per editor. Bind as a remote revision replaces a record, then capture before serializing local modal edits. Deleted records discard callbacks rather than being resurrected by an old dialog.

```java
references.bind(recordId, oldData, replacementData);
references.capture(currentRecords);
```

Calls and parameter types (`graph.edit`):

```text
void bind(String key, CompoundTag previous, CompoundTag next)
void capture(Map<String, CompoundTag> current)
void clear()
```

[Source: GraphDocumentReferences.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/edit/GraphDocumentReferences.java)

</details>

<a id="api-graphnodealias"></a>
<details>
<summary>GraphNodeAlias — usage and parameters</summary>

Alias is readable authored text with the shared length/normalization policy. Validate before saving under DATA_KEY; it is separate from the node’s stable ID and type.

```java
String alias = GraphNodeAlias.normalize(typedAlias);
boolean valid = GraphNodeAlias.isValid(alias);
```

Calls and parameter types (`graph.edit`):

```text
static String normalize(String alias)
static boolean isValid(String alias)
public static final String DATA_KEY
public static final int MAX_LENGTH
```

[Source: GraphNodeAlias.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/edit/GraphNodeAlias.java)

</details>

<a id="api-graphdatatables"></a>
<details>
<summary>GraphDataTables — usage and parameters</summary>

Use the authored structured GraphDataValue, not a live block object. The ordinary map/list/scalar table is suitable for a validated scripting/transport boundary; preserve the matching decoder and error handling.

```java
Object table = GraphDataTables.encode(dataValue);
GraphDataValue restored = GraphDataTables.decode(table);
```

Calls and parameter types (`graph.edit`):

```text
static Object encode(GraphDataValue val)
static GraphDataValue decode(Object val)
```

[Source: GraphDataTables.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/edit/GraphDataTables.java)

</details>

<a id="api-graphconnections"></a>
<details>
<summary>GraphConnections — usage and parameters</summary>

Nodes/edges are the host’s mutable draft collections. The BiPredicate receives target node/input port and permits intentional fan-in; other conflicting connections are normalized in server order before validation/apply.

```java
GraphConnections.prune(nodes, edges, allowFanIn);
```

Calls and parameter types (`graph.edit`):

```text
static <N extends GraphModel.Node, E extends GraphModel.Edge> void prune(Collection<N> nodes, List<E> edges, BiPredicate<N, String> allowFanIn)
```

[Source: GraphConnections.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/edit/GraphConnections.java)

</details>

`client.graph.GraphCollaborationEditor` supplies the screen-side collaboration lifecycle over a host's document/transport. Capture local edits, tick its ordered stream, receive server changes, and wait for acknowledgements before an action which depends on the saved draft. `GraphCollaboratorCursor` draws peer presence in the same graph-to-screen transform.

`GraphDraftSession` runs an unsaved draft through a host's reconcile/tick/close callbacks. The host still decides whether that draft can perform effects. A diagnostic or preview graph must not silently acquire live actuator access.

## Portable Functions and Exporters

Capture the root function and its dependency closure before writing it to a script volume:

```java
var bundle = PortableFunctionLibrary.capture(rootFunctionId, resolveFunction, context);
String path = PortableFunctionLibrary.save(files, "functions", bundle);
```

`resolveFunction` returns a `PortableFunctionLibrary.Definition` for an ID, including its dependency IDs. `context` is detached host metadata and `files` is an authorized [ScriptFileStorage](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptFileStorage.java). `read` loads a bundle; `catalog` lists stored bundles. Handle `IOException` and validate imported definitions through the host's normal graph editor before applying them.

`SourcedGraphCatalog.merge` keeps local/server graph IDs distinct in one list. `GraphWebCatalog` emits a host's node/port schema for external editors without exporting live authority.

For a host-owned code exporter, register an emitter in its existing `graph.export.GraphCodeEmitterRegistry<C>`:

```java
emitters.register("lua", "yourmod:gain", emitGain);
```

`C` is that exporter's context and `emitGain` writes the node through it. A registered node does not automatically have equivalent code in every export target. Return a clear unsupported-node result when an emitter is absent.

`graph.explain.GraphSemanticProvider` describes saved node meaning without executing it. `GraphSelectionAnalyser.analyse(graph, selection, provider)` reports behaviours, dependencies, paths, boundaries, and notices. Supply accurate meanings for custom nodes; unresolved or opaque operations must remain visible in the analysis rather than being presented as proven behaviour.

## Host Topology and External Inputs

`GraphModel` adapts the host's own node/edge collections. `GraphNodeDefinition` describes a registered node type and `GraphNodeExecutor` performs its operation. `GraphNodeRegistry`/`GraphRuntimeRegistry` retain the paired type/executor catalogues described above.

Compile an existing model after its topology changes:

```java
var compiled = GraphCompiler.compile(model);
```

`model` is your `GraphModel<N, E>`. The returned `CompiledGraph` retains reusable topology/lookups; the live host still controls event scheduling, context, and effects. `GraphReadView.of(model)` borrows an ordered read-only observer view until its source identity/revision changes; its nodes/edges are not detached copies.

`GraphServiceKey<T>` identifies an explicit host service. `GraphNodeOutputs.snapshot(nodeId)` supplies host-owned node output snapshots without exposing mutable services. `GraphInputSnapshot.refresh` converts only changed inputs and reuses the current immutable snapshot.

`GraphInputEvents<V>` delivers external input events to independent execution sessions:

```java
var subscription = inputs.subscribe(event -> receive.accept(event));
inputs.publish("alarm", value, playerId);
```

`inputs` is a retained `GraphInputEvents<GraphValue>`, and `receive` belongs to the current execution owner. Publish on the owner thread and close the subscription when that session ends. Carry the authenticated player ID when the event has one.

`GraphPreviewPlan.compile` identifies retained values which still describe the current draft, based on supplied node equivalence. `GraphSharedState.mergeLegacy` only recovers unambiguous old overlays while preserving authoritative shared values; it is a migration helper rather than a replacement for normal live-variable writes.

[Wiki Home](README.md)
