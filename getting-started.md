# Gadgets & Gizmos Library Getting Started

You can use the library in your own NeoForge mod or register extensions for a mod that already uses it.
Start with the API for the functionality you want to add.

## Contents

- [Adding the Library](#adding-the-library)
- [Choosing an API](#choosing-an-api)
- [Registering Extensions](#registering-extensions)
- [Working With a Host](#working-with-a-host)
- [Reading the Examples](#reading-the-examples)
- [API Packages and Ownership](#api-packages-and-ownership)
- [Server Resources and Deferred Work](#server-resources-and-deferred-work)
- [Revisions, Cached Views, and Changes](#revisions-cached-views-and-changes)
- [Messages and Time](#messages-and-time)

## Adding the Library

Add the library jar to your existing project's dependencies. For a local jar in `libs`:

```groovy
dependencies {
    implementation files('libs/gadgets-and-gizmos-lib-V2.2.2.jar')
}
```

Declare the runtime dependency in `META-INF/neoforge.mods.toml`, using your mod ID in the section name:

```toml
[[dependencies.yourmod]]
modId="gadgetsngizmos"
type="required"
versionRange="[2.2.2,)"
ordering="AFTER"
side="BOTH"
```

Create, Sable, and Simulated are not required for the library itself. If your extension imports a native API from one of them, give that feature the matching dependency and keep it outside startup when unavailable.

## Choosing an API

| I want to... | Start with |
| --- | --- |
| Add an app to a compatible tablet | [TabletAppRegistry](#api-tabletappregistry) and [TabletAppClientRegistry](#api-tabletappclientregistry) in [Tablet](tablet.md). |
| Let an app select world targets | [TabletReaderApps](#api-tabletreaderapps) and `beginReader` in [Reader Mode](tablet.md#reader-mode). |
| Add a graph node | [GraphApi.nodes()](#api-graphapi) and [GraphApi.runtimes()](#api-graphapi) in [Graphs](graphs.md). |
| Expose my machine's settings to controllers | [BlockEntityDataProvider](#api-blockentitydataprovider) or a typed adapter in [Machines](machines.md#data-ports). |
| Expose a device to Lua hosts | [ScriptPeripheralRegistry](#api-scriptperipheralregistry) in [Scripting](scripting.md#device-bindings). |
| Show my block on a compatible display | [AccDisplaySourceRegistry](#api-accdisplaysourceregistry) in [UI](ui.md#display-sources). |
| Make foreign storage usable through the library | [LocalResourceStorages](#api-localresourcestorages) in [Storage](storage.md#storage-adapters). |
| Add propulsion or a navigation mode | The registries in [World](world.md#ship-control-extensions). |
| Add guided lessons to my screen | [TutorialHost](#api-tutorialhost) in [UI](ui.md#guided-tutorials). |
| Expose a worker manager or processor | [WorkerOrchestrator](#api-workerorchestrator) and [WorkerMachine](#api-workermachine) in [Machines](machines.md#worker-requests-and-endpoints). |

<a id="api-tabletappregistry"></a>
<details>
<summary>TabletAppRegistry — usage and parameters</summary>

Register once during common setup. `appDefinition` supplies the namespaced ID, title, tabs/actions, and presentation; `actionHandler` implements `TabletActionHandler` on the server. See App Registration in `tablet.md` for a small complete definition/action pair.

```java
TabletAppRegistry.register(appDefinition, actionHandler);
```

Calls and parameter types (`tablet`):

```text
static void register(TabletAppDefinition definition, TabletActionHandler handler)
static boolean registerIfAbsent(TabletAppDefinition definition, TabletActionHandler handler)
static @Nullable TabletAppDefinition registerOrReplace(TabletAppDefinition definition, TabletActionHandler handler)
static boolean unregister(ResourceLocation id)
static List<TabletAppDefinition> apps()
static Snapshot snapshot()
static long revision()
static @Nullable TabletAppDefinition definition(ResourceLocation id)
static @Nullable TabletActionHandler handler(ResourceLocation id)
record Snapshot(long revision, List<TabletAppDefinition> apps)
```

[Source: TabletAppRegistry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletAppRegistry.java)

</details>

<a id="api-tabletappclientregistry"></a>
<details>
<summary>TabletAppClientRegistry — usage and parameters</summary>

Run during client setup after registering the common app. `appId` must match its definition; `renderer` is your `TabletAppClientRenderer`, which creates per-screen state. Keep client classes out of the dedicated-server initialization path.

```java
TabletAppClientRegistry.register(appId, renderer);
```

Calls and parameter types (`client.tablet`):

```text
static synchronized void register(ResourceLocation appId, TabletAppClientRenderer renderer)
static synchronized boolean registerIfAbsent(ResourceLocation appId, TabletAppClientRenderer renderer)
static synchronized boolean unregister(ResourceLocation appId)
static synchronized @Nullable TabletAppClientRenderer renderer(ResourceLocation appId)
```

[Source: TabletAppClientRegistry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRegistry.java)

</details>

<a id="api-tabletreaderapps"></a>
<details>
<summary>TabletReaderApps — usage and parameters</summary>

The app ID/action identify the registered reader callback. `true` saves a binding on success. The server supplies the validated selection context. Add `pair` to the app tab’s actions and start it through `ctx.ui().beginReader("pair")`; the full dispatch/identity requirements are in Tablet’s Reader Mode section.

```java
TabletReaderApps.register(appId, "pair", true, selection -> {
    if (selection.blockEntity() == null) return TabletReaderApps.Result.rejected(
            Component.literal("Select a machine"));
    return TabletReaderApps.Result.accepted();
});
```

Calls and parameter types (`tablet`):

```text
static synchronized void register(ResourceLocation app, String action, boolean saveBinding, Handler handler)
static void registerBinding(ResourceLocation app, String action)
static void register(ResourceLocation app, String action, Handler handler)
static @Nullable TabletBinding lastTarget(net.minecraft.nbt.CompoundTag data)
static synchronized boolean usesReaderMode(ResourceLocation app)
static synchronized boolean readerAction(ResourceLocation app, String action)
static synchronized String defaultAction(ResourceLocation app)
static Result selected(ResourceLocation app, Context ctx)
Handler.Result selected(Context ctx)
record Context(TabletActionContext source, ResourceLocation app, String action, TabletBinding target, ResourceLocation dimension, BlockState state, @Nullable BlockEntity blockEntity, Direction face)
record Result(boolean success, boolean repeat, Component message)
```

[Source: TabletReaderApps.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletReaderApps.java)

</details>

<a id="api-graphapi"></a>
<details>
<summary>GraphApi — usage and parameters</summary>

Use the shared pair to contribute nodes to compatible hosts. The string overload, such as `nodes("yourmod")`, selects an owner’s registry with shared fallback; use the same owner for both registries. Register each type and its executor during setup.

```java
var definitions = GraphApi.nodes();
var executors = GraphApi.runtimes();
```

Calls and parameter types (`graph`):

```text
static GraphNodeRegistry nodes()
static GraphRuntimeRegistry runtimes()
static synchronized GraphNodeRegistry nodes(String owner)
static synchronized GraphRuntimeRegistry runtimes(String owner)
```

[Source: GraphApi.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/graph/GraphApi.java)

</details>

<a id="api-blockentitydataprovider"></a>
<details>
<summary>BlockEntityDataProvider — usage and parameters</summary>

Implement this on your existing block entity and declare the matching readable/writable schemas. `speed` is its current `DoubleSupplier`. Return null for an unsupported read, validate field/type/range before a write, and use the machine’s normal setter; Machines contains the matching write example.

```java
@Override public GraphValue readGraphValue(String field) {
    return "speed".equals(field) ? GraphValue.number(speed.getAsDouble()) : null;
}
```

Calls and parameter types (`probe`):

```text
public interface BlockEntityDataProvider
Map<String, String> graphReadableData()
Map<String, String> graphWritableData()
default Map<String, com.rieno.gadgetsandgizmos.lib.graph.GraphInputVisibility.Condition> graphWritableInputConditions()
default Map<String, List<String>> graphWritableOptions()
default Map<String, Map<String, String>> graphReadableDataPortGroups()
default Map<String, Map<String, String>> graphWritableDataPortGroups()
default boolean isGraphDataSchemaReady()
default long graphDataSchemaRevision()
GraphValue readGraphValue(String field)
boolean writeGraphValue(String field, GraphValue val)
default boolean writeGraphValues(Map<String, GraphValue> values)
```

[Source: BlockEntityDataProvider.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/probe/BlockEntityDataProvider.java)

</details>

<a id="api-scriptperipheralregistry"></a>
<details>
<summary>ScriptPeripheralRegistry — usage and parameters</summary>

Register a namespaced binding ID during common setup. Higher priority is considered first; the factory receives a loaded block entity and optional side. Return a `ScriptPeripheralBinding` for supported targets and null otherwise. The host publishes that binding’s declared type/method catalogue.

```java
ScriptPeripheralRegistry.register(bindingId, 100,
        (target, side) -> factory.apply(target));
```

Calls and parameter types (`script`):

```text
static synchronized void register(ResourceLocation id, int priority, Factory factory)
static ScriptPeripheralBinding resolve(BlockEntity target, Direction side)
Factory.ScriptPeripheralBinding resolve(BlockEntity target, Direction side)
```

[Source: ScriptPeripheralRegistry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/script/ScriptPeripheralRegistry.java)

</details>

<a id="api-accdisplaysourceregistry"></a>
<details>
<summary>AccDisplaySourceRegistry — usage and parameters</summary>

Register during common setup. `sourceId` is your namespaced type, `block` is the resolved registered block, and `frameProducer` is an `AccDisplaySource` receiving the live source and requested pixel dimensions. Return a `DisplayFrameEnvelope`; interactive input must use the server’s validated source path.

```java
AccDisplaySourceRegistry.register(sourceId, block, frameProducer);
```

Calls and parameter types (`display`):

```text
static synchronized void register(ResourceLocation id, Block block, AccDisplaySource source)
static synchronized boolean registerIfAbsent(ResourceLocation id, Block block, AccDisplaySource source)
static synchronized boolean unregister(Block block)
static boolean isSource(@Nullable BlockEntity blockEntity)
static boolean isSourceBlockId(String blockId)
static @Nullable AccDisplaySource source(@Nullable BlockEntity blockEntity)
static @Nullable ResourceLocation id(@Nullable BlockEntity blockEntity)
```

[Source: AccDisplaySourceRegistry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/AccDisplaySourceRegistry.java)

</details>

<a id="api-localresourcestorages"></a>
<details>
<summary>LocalResourceStorages — usage and parameters</summary>

The predicate recognizes your block family; `physicalPool` returns its actual item/fluid/FE handlers as a `ResourceRouting.Pool`. Register the provider once. Return null outside the integration and avoid exposing a network-routing capability as duplicate physical storage.

```java
LocalResourceStorages.register(target ->
        supported.test(target) ? () -> physicalPool.apply(target) : null);
```

Calls and parameter types (`inventory`):

```text
static void register(Function<BlockEntity, LocalResourceStorage> provider)
static LocalResourceStorage find(BlockEntity target)
static boolean has(BlockEntity target)
```

[Source: LocalResourceStorages.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/LocalResourceStorages.java)

</details>

<a id="api-tutorialhost"></a>
<details>
<summary>TutorialHost — usage and parameters</summary>

Implement on an existing screen or register an adapter. Coordinates are current GUI pixels in the practice screen. Also supply a stable screen ID and a detached `createTutorialSandbox` for interactive lessons; UI’s Guided Tutorials section shows both contracts and matching JSON.

```java
@Override public Map<String, TutorialRegion> tutorialTargets() {
    return Map.of("settings", new TutorialRegion(left + 8, top + 8, 100, 20));
}
```

Calls and parameter types (`client.tutorial`):

```text
public interface TutorialHost
ResourceLocation tutorialScreenId()
default ResourceLocation tutorialBlockId()
default java.util.Set<ResourceLocation> tutorialScreenIds()
default Screen createTutorialSandbox(JsonObject settings)
default Map<String, TutorialRegion> tutorialTargets()
default List<String> tutorialActionTypes()
default boolean testTutorialAction(GuidedTutorial.Requirement action)
default JsonObject captureTutorialState()
default void restoreTutorialState(JsonObject state)
default List<String> tutorialSetupTypes()
default boolean applyTutorialSetup(GuidedTutorial.Setup setup)
default List<TutorialChoice> tutorialChoices(String field, String type)
default List<TutorialChoice> tutorialChoices(String field, String type, String target)
default String tutorialHelp(String field, String type)
default List<String> tutorialDemoKeys()
default boolean applyTutorialDemo(String key, com.google.gson.JsonArray entries)
default Map<String, String> tutorialTextFields()
default List<TutorialChoice> tutorialCounters()
default int tutorialCount(String counter)
default List<TutorialChoice> tutorialSchematicRenderers()
default boolean applyTutorialSchematic(com.rieno.gadgetsandgizmos.lib.tutorial.TutorialSchematic schematic, String option)
default void tutorialSuspended()
default void tutorialResumed()
```

[Source: TutorialHost.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-workerorchestrator"></a>
<details>
<summary>WorkerOrchestrator — usage and parameters</summary>

`orchestrator` is the accessible existing manager and `request` is a validated `WorkerTaskRequest` with request ID, task name, selected worker IDs, priority, interrupt policy, resume policy, and parameters. Inspect its failure reason before reporting acceptance; retain the request ID for cancellation.

```java
WorkerFailureReason result = orchestrator.requestWorkerTask(request);
```

Calls and parameter types (`worker`):

```text
public interface WorkerOrchestrator
default List<net.minecraft.world.level.block.entity.BlockEntity> linkedStorage()
List<WorkerStatusSnapshot> managedWorkers()
List<String> workerTaskNames()
WorkerFailureReason requestWorkerTask(WorkerTaskRequest request)
WorkerFailureReason requestItems(WorkerItemRequest request)
boolean cancelWorkerTask(UUID requestId)
boolean setWorkerEnabled(UUID workerId, boolean enabled)
```

[Source: WorkerOrchestrator.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerOrchestrator.java)

</details>

<a id="api-workermachine"></a>
<details>
<summary>WorkerMachine — usage and parameters</summary>

Implement around an existing processor’s actual capabilities and native recipe lifecycle. Plan selects the operation; expose real receiving/output handlers, not copied stacks. Only start after the host has delivered/reserved the required inputs.

```java
if (machine.supports(plan)) {
    var inputs = machine.itemInputs(plan);
}
```

Calls and parameter types (`worker`):

```text
public interface WorkerMachine
boolean supports(WorkerRecipePlan plan)
default boolean maySupportProcessor(ResourceLocation processorType)
default boolean maySupportRecipe(ResourceLocation recipeId, ResourceLocation processorType)
default java.util.Set<ResourceLocation> supportedProcessorTypes()
default boolean supports(WorkerRecipePlan plan, WorkerArea area)
default boolean supportsAt(WorkerRecipePlan plan, WorkerMachineSite site)
default List<String> routeDiagnostics(WorkerRecipePlan plan, WorkerMachineSite site)
default boolean supports(WorkerRecipeDefinition recipe)
default boolean supports(WorkerRecipeDefinition recipe, WorkerArea area)
default boolean supportsAt(WorkerRecipeDefinition recipe, WorkerMachineSite site)
default boolean virtualCrafting()
default List<BlockPos> members()
default List<IItemHandler> itemInputs(WorkerRecipePlan plan)
default List<IItemHandler> itemOutputs(WorkerRecipePlan plan)
default List<IItemHandler> itemInputs(WorkerRecipePlan plan, WorkerArea area)
default List<IItemHandler> stagedItemInputs(WorkerRecipePlan plan, WorkerArea area)
default List<IItemHandler> stagedItemInputsAt(WorkerRecipePlan plan, WorkerMachineSite site)
default List<IItemHandler> itemOutputs(WorkerRecipePlan plan, WorkerArea area)
default List<IItemHandler> itemInputsAt(WorkerRecipePlan plan, WorkerMachineSite site)
default boolean mayHavePreloadedInputs(WorkerRecipeDefinition recipe)
default boolean mayProbePreloadedInputsBeforeSupport()
default List<Long> preloadedInputs(WorkerRecipePlan plan, WorkerArea area)
default List<Long> preloadedInputs(WorkerRecipePlan plan, WorkerArea area, long batches)
default List<Long> preloadedInputsAt(WorkerRecipePlan plan, WorkerMachineSite site, long batches)
default List<Long> preloadedInputs(WorkerRecipeDefinition recipe, WorkerArea area)
default List<Long> preloadedInputsAt(WorkerRecipeDefinition recipe, WorkerMachineSite site)
default List<BlockPos> areaOutputs(WorkerRecipePlan plan, WorkerArea area, List<BlockPos> candidates)
default List<IItemHandler> recirculationOutputs(WorkerRecipePlan plan)
default List<IItemHandler> recirculationOutputs(WorkerRecipePlan plan, WorkerArea area)
default List<BlockPos> conflictingTransport(WorkerRecipePlan plan, WorkerArea area)
default int routingPenalty(WorkerRecipePlan plan, WorkerArea area)
default List<IFluidHandler> fluidInputs(WorkerRecipePlan plan)
default List<IFluidHandler> fluidOutputs(WorkerRecipePlan plan)
default boolean prepare(WorkerRecipePlan plan)
default void start(WorkerRecipePlan plan)
default Supply supply(WorkerRecipePlan plan, Map<WorkerResourceKey, Long> available)
default Supply supply(WorkerRecipePlan plan, Map<WorkerResourceKey, Long> available, long batches)
record Supply(WorkerResourceKey resource, long amount, String status, boolean withdrawal)
```

[Source: WorkerMachine.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

Registration gives a compatible host the information it needs to use your extension. It does not create a tablet item, controller screen, or machine for you.

## Registering Extensions

Register common definitions and adapters during common setup. Use the owning mod's namespace for IDs:

```java
event.enqueueWork(() -> {
    ControllerDiscoveryRegistry.register(
            ResourceLocation.fromNamespaceAndPath("yourmod", "machine"),
            ControllerDiscoveryKind.MACHINE);
});
```

Here `event` is your `FMLCommonSetupEvent`. The block is already registered by your mod.
Register client renderers during client setup, after their common definitions exist.

Keep registration separate from per-world state. Register a node type once; keep each running node's state with its host. Close sessions/listeners when that host is removed.

## Working With a Host

A host is the tablet, controller, screen, or machine using the API. It supplies the live world, saved data, transport, and lifecycle that the extension needs.

For example, a tablet app registers its definition and actions, while the tablet host supplies its screen and server requests. A graph node reads the services supplied by its controller. A storage adapter exposes real existing handlers.

Use the host's access checks before applying a world change. Client controls send requests; the server accepts or rejects them. Keep world reads and writes on their owning game thread.

## Reading the Examples

Examples use your existing objects, such as `machine`, `editor`, `tabletId`, or `graphics`. The text immediately above a block explains what those are.

Where an interface is required, the example shows the relevant implementation method. Add it to your existing implementation with the remaining methods that interface requires. Whole-mod setup and ordinary block registration are left to your project.

API classes are under `com.rieno.gadgetsandgizmos.lib`. Each guide identifies the package used by its examples so the imports can be resolved in your IDE.

## API Packages and Ownership

The feature pages cover the library's own extension contracts and reusable feature APIs. Registries let an addon participate in an existing host. Interfaces let your own host provide the same behaviour. Value/layout APIs let both sides agree on data without depending on each other's implementation classes.

| Feature | Common packages | Client packages |
| --- | --- | --- |
| Tablet apps and devices | `tablet`, `device` | `client.tablet` |
| Controller graphs | `graph`, `graph.edit`, `graph.export`, `graph.explain`, `namedevents` | `client.graph`, `graph.render` |
| Computers and files | `script` | Script workspaces and terminal views in `client.ui` |
| Display and visual features | `display`, `color`, `hologram`, `plot`, `geometry`, `media`, `sound` | `client.ui`, `client.render`, `client.model`, `client.sound` |
| Machines and workers | `control`, `control.hardware`, `probe`, `discovery`, `worker`, `multiblock`, `blockentity` | `client.control`, `client.input` |
| Resources and saved state | `inventory`, `power`, `nbt`, `network`, `storage`, `database` | Inventory controls in `client.ui` |
| World-facing features | `view`, `scm`, `navigation`, `shipping`, `access`, `interaction`, `chat`, `seat` | `client.view` |

Names in these tables are relative to `com.rieno.gadgetsandgizmos.lib`. Native adapters for other mods, mixins, loader entry points, and documentation infrastructure are implementation/support code rather than addon extension contracts covered here.

An implementation using an optional backend can still expose a library-owned contract. Register against that contract rather than copying the adapter or calling its internal hooks. This keeps the addon independent of which mod supplies the host.

## Server Resources and Deferred Work

Use `lifecycle.ServerResources` for a long-lived resource belonging to a server. For example, register your existing closeable session collection:

```java
ServerResources.register(server, sessions);
```

Unregister it when closing it yourself. The registry closes remaining resources during server shutdown on the server thread. `AsyncResourceClose.submit(resource)` is for detached shutdown work which can finish away from that thread; world cleanup must already be complete.

`blockentity.BlockEntityThreadTasks.execute(level, task)` runs on the level's owning game thread, while `enqueue` always queues the task. `util.ServerTickEndTasks` coalesces repeated observations for one owner:

```java
ServerTickEndTasks.schedule(server, owner, publishSnapshot);
```

`owner` is your stable identity object and `publishSnapshot` reads the latest state. Cancel that owner's task when it is removed. Scheduling is useful when several producers change during the same tick and readers need one final observation.

For a longer job, `DeferredWorkScheduler.forServer(server)` supplies a bounded workflow which can return to the owner thread for live queries. Its `submit` returns a future, `onOwnerThread` performs an owning-thread query, and `checkpoint` yields work through the scheduler's protocol. `queryTogether` groups live queries; `parallel` and `ParallelTasks.evaluate` are for independent detached calculations. Do not retain a live block entity as a worker's data model.

`util.ResourceLease` retains an idle client resource using elapsed nanoseconds. Renew on real demand and use `isExpired` to decide when to close it. Its time value is separate from Minecraft game ticks.

## Revisions, Cached Views, and Changes

These helpers are useful when your feature publishes live data to several screens or devices:

| API in `util` | Contract |
| --- | --- |
| [TickSnapshotCache](#api-ticksnapshotcache), [RevisionSnapshotCache](#api-revisionsnapshotcache) | Reuse a snapshot while its owning tick/revision is unchanged. Choose a key which includes the world/owner. |
| [ValueChangeJournal](#api-valuechangejournal) | Record changed keys so consumers can request changes after a revision rather than rescan the whole map. |
| [ValueDelta](#api-valuedelta), [ValueProjection](#api-valueprojection), [ValueUpdateSequence](#api-valueupdatesequence) | Describe and order value replacements/removals and consumer-specific projections. |
| [VersionedValueOverlay](#api-versionedvalueoverlay) | Retain a consumer's overlay against a changing shared value source. |
| [MappedValueView](#api-mappedvalueview) | Convert a borrowed source map on demand. It remains a view, not a detached background snapshot. |
| [IdentityScopedCache](#api-identityscopedcache), [KeyedCache](#api-keyedcache) | Bound cached values by owner identity or an explicit key. Release stale entries with the owning feature. |
| [ThreadContextStack](#api-threadcontextstack) | Scope synchronous context with restoration after the operation. Do not use it to transfer context to another thread. |
| [TickInterpolation](#api-tickinterpolation), [ProgressValues](#api-progressvalues) | Keep rendering interpolation and bounded progress conversion consistent. |
| [DeferredLookup](#api-deferredlookup) | Delay resolving a registered value until the relevant registration is available. |

<a id="api-ticksnapshotcache"></a>
<details>
<summary>TickSnapshotCache — usage and parameters</summary>

Retain `cache` with the observer. `machine` is the input/owner key, the long value is the current game tick, and the supplier captures a detached tag only when that key/tick changes. Call `invalidate()` after an out-of-band change which must be visible in the same tick.

```java
var cache = new TickSnapshotCache<CompoundTag>();
var data = cache.get(machine, level.getGameTime(), machine::captureSnapshot);
```

Calls and parameter types (`util`):

```text
T get(Object key, long tick, Supplier<? extends T> loader)
void invalidate()
```

[Source: TickSnapshotCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/TickSnapshotCache.java)

</details>

<a id="api-revisionsnapshotcache"></a>
<details>
<summary>RevisionSnapshotCache — usage and parameters</summary>

`machine` is the source identity, `machineRevision` changes when its data changes, and `capture` is a `Supplier<CompoundTag>` producing detached data. Retain the cache; `invalidate()` forces another capture.

```java
var cache = new RevisionSnapshotCache<CompoundTag>();
var data = cache.get(machine, machineRevision, capture);
```

Calls and parameter types (`util`):

```text
T get(Object source, long revision, Supplier<? extends T> loader)
void invalidate()
```

[Source: RevisionSnapshotCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/RevisionSnapshotCache.java)

</details>

<a id="api-valuechangejournal"></a>
<details>
<summary>ValueChangeJournal — usage and parameters</summary>

Create once with a maximum number of retained change keys. Record a key after its value changes. A reader stores the returned revision; if `update.full()` is true, send the complete current state because the requested history is no longer retained.

```java
var changes = new ValueChangeJournal<String>(256);
changes.record("speed");
var update = changes.changesSince(readerRevision);
```

Calls and parameter types (`util`):

```text
ValueChangeJournal(int capacity)
void record(K key)
void reset()
long revision()
Changes<K> changesSince(long prev)
record Changes<K>(long revision, boolean full, Set<K> keys)
```

[Source: ValueChangeJournal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/ValueChangeJournal.java)

</details>

<a id="api-valuedelta"></a>
<details>
<summary>ValueDelta — usage and parameters</summary>

The maps share a key/value type; values must already be safe to publish. `previous` is the accepted baseline, `current` its replacement, and `received` is the receiver-owned mutable map. Check `isEmpty` before transport; ordering and source identity belong to the host protocol.

```java
var delta = ValueDelta.between(previous, current);
delta.applyTo(received);
```

Calls and parameter types (`util`):

```text
record ValueDelta<K, V>(boolean full, Map<K, V> values, Set<K> removed)
static <K, V> ValueDelta<K, V> between(Map<K, V> prev, Map<K, V> next)
boolean isEmpty()
void applyTo(Map<K, V> target)
```

[Source: ValueDelta.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/ValueDelta.java)

</details>

<a id="api-valueprojection"></a>
<details>
<summary>ValueProjection — usage and parameters</summary>

Retain the projection per consumer. The predicate chooses keys; `owner` identifies the source and the journal supplies full/changed-key metadata. Store its returned revision for the next observation and transport the delta rather than copying unrelated values.

```java
var projection = new ValueProjection<String, GraphValue>(key -> key.startsWith("engine:"));
var delta = projection.update(owner, journal.changesSince(lastRevision), currentValues);
```

Calls and parameter types (`util`):

```text
ValueProjection(Predicate<K> included)
long revision()
Map<K, V> values()
ValueDelta<K, V> update(Object source, ValueChangeJournal.Changes<K> changes, Map<K, V> current)
```

[Source: ValueProjection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/ValueProjection.java)

</details>

<a id="api-valueupdatesequence"></a>
<details>
<summary>ValueUpdateSequence — usage and parameters</summary>

Retain `sequence` with the receiving state. UUID identifies a publication stream, `baseRevision` is the expected previous sequence, `nextRevision` is the incoming sequence, and `full` marks a complete baseline. Reject/refresh after a missing base rather than applying a partial document.

```java
boolean accepted = sequence.accept(streamId, baseRevision, nextRevision, full);
if (accepted) applyUpdate.run();
```

Calls and parameter types (`util`):

```text
boolean accept(UUID streamId, long base, long next, boolean full)
void reset()
```

[Source: ValueUpdateSequence.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/ValueUpdateSequence.java)

</details>

<a id="api-versionedvalueoverlay"></a>
<details>
<summary>VersionedValueOverlay — usage and parameters</summary>

`owner` identifies the source; revisions are its monotonically ordered publication revisions. `changedValues` replaces keys and `removedKeys` removes them. Merge when an older full baseline arrives so it cannot overwrite newer values already received. Clear when changing owner.

```java
var overlay = new VersionedValueOverlay<String, GraphValue>();
overlay.record(owner, revision, changedValues, removedKeys);
var values = overlay.merge(owner, baselineRevision, baseline);
```

Calls and parameter types (`util`):

```text
void record(Object source, long revision, Map<K, V> values, Set<K> removed)
Map<K, V> merge(Object source, long revision, Map<K, V> baseline)
void clear()
```

[Source: VersionedValueOverlay.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/VersionedValueOverlay.java)

</details>

<a id="api-mappedvalueview"></a>
<details>
<summary>MappedValueView — usage and parameters</summary>

`values` is a borrowed source map and `decode` converts one tag to your value type. Keep access on the source owner’s thread. This avoids eagerly converting the entire map; it does not make its mutable source a background snapshot.

```java
var view = new MappedValueView<String, CompoundTag, GraphValue>(values, decode);
GraphValue speed = view.get("speed");
```

Calls and parameter types (`util`):

```text
MappedValueView(Map<K, V> source, Function<V, R> convert)
R get(Object key)
int size()
Set<Entry<K, R>> entrySet()
```

[Source: MappedValueView.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/MappedValueView.java)

</details>

<a id="api-identityscopedcache"></a>
<details>
<summary>IdentityScopedCache — usage and parameters</summary>

The source `document` is compared by identity, `"preview"` selects an independent scope, and `revision` describes its dependencies. `capture` loads that scope on a miss. Keep the maximum entry count bounded and invalidate the source when it is discarded.

```java
var cache = new IdentityScopedCache<Object, String, Long, CompoundTag>(16);
var preview = cache.get(document, "preview", revision, capture);
```

Calls and parameter types (`util`):

```text
IdentityScopedCache(int maximumEntries)
V get(S source, K scope, D dependencies, Supplier<? extends V> loader)
void invalidate(S source)
void clear()
```

[Source: IdentityScopedCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/IdentityScopedCache.java)

</details>

<a id="api-keyedcache"></a>
<details>
<summary>KeyedCache — usage and parameters</summary>

`revision` is an immutable dependency key and `capture` is the loader. Include every dependency in the key if a result depends on more than one input. `invalidate()` discards the retained result.

```java
var cache = new KeyedCache<Long, CompoundTag>();
var data = cache.get(revision, capture);
```

Calls and parameter types (`util`):

```text
V get(K key, Supplier<? extends V> loader)
void invalidate()
```

[Source: KeyedCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/KeyedCache.java)

</details>

<a id="api-threadcontextstack"></a>
<details>
<summary>ThreadContextStack — usage and parameters</summary>

Retain a `ThreadContextStack<InteractionOrigin>` created with its default-value supplier. Push the temporary context only for a synchronous operation and always pop in `finally`; `current()` reads the active value on that thread. Queued work needs an explicitly captured origin.

```java
context.push(origin);
try {
    applyWrites.run();
} finally {
    context.pop();
}
```

Calls and parameter types (`util`):

```text
ThreadContextStack(Supplier<? extends T> initial)
T current()
void push(T val)
void pop()
```

[Source: ThreadContextStack.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/ThreadContextStack.java)

</details>

<a id="api-tickinterpolation"></a>
<details>
<summary>TickInterpolation — usage and parameters</summary>

Retain one interpolator per changing value. The long tick identifies the received update and `teleported` marks a discontinuity which should not animate across the gap. `partialTick` is the render fraction; reset when changing source.

```java
interpolation.update(receivedValue, gameTick, teleported);
double shown = interpolation.sample(gameTick, partialTick);
```

Calls and parameter types (`util`):

```text
void reset(double value, long tick)
void update(double value, long tick, boolean discontinuity)
double sample(long tick, float partialTicks)
```

[Source: TickInterpolation.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/TickInterpolation.java)

</details>

<a id="api-progressvalues"></a>
<details>
<summary>ProgressValues — usage and parameters</summary>

Pass a normalized fraction, not an existing 0–100 number. The result is a bounded integer percentage suitable for a status packet or UI label. Decide how an empty/zero-total operation should be represented before dividing.

```java
int progress = ProgressValues.percent(completed / (double) total);
```

Calls and parameter types (`util`):

```text
static int percent(double val)
```

[Source: ProgressValues.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/ProgressValues.java)

</details>

<a id="api-deferredlookup"></a>
<details>
<summary>DeferredLookup — usage and parameters</summary>

Retain the lookup per owning feature. Capacity bounds completed entries and lifetime is measured in scheduler ticks. `scheduler` is the server’s `DeferredWorkScheduler`, `queryKey` describes all query inputs, and `search` performs the supported deferred task. Handle a pending result through the scheduler’s retry protocol; it is not a registry supplier.

```java
var lookup = new DeferredLookup<String, Result>(64, 20);
Result result = lookup.get(scheduler, queryKey, search);
```

Calls and parameter types (`util`):

```text
DeferredLookup(int capacity, long lifetime)
DeferredLookup(int capacity, long lifetime, ToLongFunction<V> retention)
V get(DeferredWorkScheduler scheduler, K key, Supplier<V> task)
V getForRequest(DeferredWorkScheduler scheduler, Object requestId, K key, Supplier<V> task)
V refreshForRequest(DeferredWorkScheduler scheduler, Object requestId, K key, Supplier<V> task)
void forgetRequests(Predicate<Object> matching)
void invalidateCompleted()
void clear()
```

[Source: DeferredLookup.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/util/DeferredLookup.java)

</details>

Use a domain-specific publication first when one exists. Graph runtime values, compound documents, tablet apps, and script files each have their own update/acknowledgement rules described in their feature page.

## Messages and Time

`text.LocalizedText.put/read` preserves translatable `Component` values in NBT. Use it when sending a result to a client instead of translating into the server's language before transmission:

```java
LocalizedText.put(reply, "Message", Component.translatable("yourmod.machine.ready"));
```

`LocalizedText.message(error)` extracts a user-facing component. Throw `UserMessageException(component)` when an existing validation path needs to carry one without flattening it to an English string.

`time.TimeSource` combines a world's day-time supplier with an injectable wall clock. `ClockTime.world(dayTime)` reads the Minecraft clock; `ClockTime.real(instant, timezone)` reads a real-world zone. Keep the choice explicit so pausing or changing world time does not unexpectedly affect a real-time display.

[Wiki Home](README.md)
