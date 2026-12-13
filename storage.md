# Gadgets & Gizmos Library Storage

Use the storage APIs to make existing inventories available to compatible library systems or transfer resources through their real handlers.
Physical storage and network access are separate views of the same contents.

The examples use `inventory`, `power`, `nbt`, and `network`.

## Contents

- [Storage Adapters](#storage-adapters)
- [Resource Transfers](#resource-transfers)
- [Fluid Views](#fluid-views)
- [Connected Storage](#connected-storage)
- [FE and Charging](#fe-and-charging)
- [Snapshots and Saved Data](#snapshots-and-saved-data)
- [Synchronization](#synchronization)
- [Item Handlers and Safe Inventory Actions](#item-handlers-and-safe-inventory-actions)
- [Transfer Rates and Balancing](#transfer-rates-and-balancing)
- [Storage Catalogues and Stock Targets](#storage-catalogues-and-stock-targets)
- [FE Networks and Electrical Contracts](#fe-networks-and-electrical-contracts)
- [Filter Menus and Item-Owned Data](#filter-menus-and-item-owned-data)
- [Ordered Documents and Long Text](#ordered-documents-and-long-text)
- [Saved Documents and Databases](#saved-documents-and-databases)
- [Additional Storage Boundaries](#additional-storage-boundaries)

## Storage Adapters

Implement [LocalResourceStorage](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/LocalResourceStorage.java) on an existing storage block to expose its actual item/fluid/FE handlers:

```java
@Override public ResourceRouting.Pool localResources() {
    return new ResourceRouting.Pool(List.of(items), List.of(fluids), List.of(energy));
}
```

Here `items`, `fluids`, and `energy` are that block's physical handlers. Use an empty list for unsupported resource types.

If you are adapting a block you cannot change, register a provider during common setup:

```java
LocalResourceStorages.register(target ->
        supported.test(target) ? () -> localPools.apply(target) : null);
```

`supported` is your block-entity predicate and `localPools` resolves its real handlers. Return null outside your integration. The provider is retained, so keep it independent of any one loaded world.

Do not return a network-routing capability as local physical storage. That can duplicate totals or route an operation back through itself.

## Resource Transfers

Use bounded transfers between actual resource pools on the server:

```java
int itemsMoved = ResourceRouting.moveItems(source, destination,
        stack -> stack.is(Items.IRON_INGOT), 16);
int fluidMoved = ResourceRouting.moveFluids(source, destination,
        fluid -> fluid.getFluid() == Fluids.WATER, 250);
int energyMoved = ResourceRouting.moveEnergy(source, destination, 1000);
```

`source` and `destination` are existing `ResourceRouting.Pool` values. The returned amount is what actually moved, which can be less than the limit.

The insertion/extraction helpers also support simulation. A simulated operation must leave contents unchanged. Item insertion returns the unaccepted remainder; fluid and FE insertion return the accepted amount.

`ResourceRouting.access(blockEntity, face)` resolves normal capability access. Use a block's local pool when counting physical storage and its approved routing view when intentionally accessing a network.

## Fluid Views

`FluidSelectionStorage` exposes fuel/pump/bucket choices. `FluidExtractionPolicy` controls which fluids a routing view may extract. Use the selected fuel view for fuel consumers instead of changing general cargo extraction.

To change the fuel selection on a supported existing target:

```java
var selection = FluidSelectionStorage.find(target);
if (selection != null) {
    selection.selectFluid(true, FluidSelectionStorage.registeredFluid("minecraft:lava"));
}
```

The boolean selects fuel (`true`) or pump (`false`). Call on the server after the host's target/access checks. `registeredFluid` rejects invalid fluid IDs; an empty ID clears the restriction.

To wrap an existing handler with a fluid filter:

```java
var waterOnly = new FilteredFluidHandler(() -> fluidHandler,
        stack -> stack.getFluid() == Fluids.WATER);
```

This filters both insertion and extraction. Pass `false` as the third argument for a view that filters extraction but still accepts other incoming fluids. Keep the supplier connected to the current handler.

For a new multi-fluid store, `SharedCapacityFluidTank` shares one capacity between fluid types. It extends Create's tank base, so this particular implementation needs Create:

```java
var tank = new SharedCapacityFluidTank(16000, fluid -> changed.run());
```

`changed` is the owner's save/update callback. Save the tank with its registry-aware NBT methods. Consumers can enumerate fluid rows through `IFluidHandler` and read the total with `SharedFluidCapacity.capacity(handler)` so shared capacity is not counted once per row.

## Connected Storage

Register a live network controller with its loaded links:

```java
ContainerStorageNetworks.track(controller, source -> linkedStorage.apply(source));
```

`controller` is the live block entity and `linkedStorage` resolves its loaded physical members. Invalidate after explicit links or multiblock membership change, then untrack on removal/unload:

```java
ContainerStorageNetworks.invalidate();
ContainerStorageNetworks.untrack(controller);
```

`connected(entry, viewer)` applies viewer access for a player-facing operation. The automation overload follows the explicit network without requiring an online player.

`ContainerNetworkAccess` exposes live routed item/fluid/FE access from an entry. `ContainerStorageIdentity` normalizes shared chests and multiblocks so the same storage is not counted twice.

Use `ContainerContentsSnapshot` for bounded details and `ContainerNetworkSnapshot` for paged catalogues. `ContainerAutomationStore` retains desired stock and ownership against the actual target rather than a movable tablet.

## FE and Charging

`LongEnergyStorage` keeps exact totals above NeoForge's integer range. Expose it to ordinary automation through an integer view:

```java
IEnergyStorage automation = new IntegerEnergyStorageView(exactStorage);
```

`exactStorage` is your existing long store. Both views must use the same contents. `EnergyStorageProbe` reads exact telemetry when available.

For energy saved on individual multiblock members, use `DistributedEnergyStorage`. Supply the live member list, read/write functions, and a capacity function receiving member count. Invalidate its cached view when membership changes; the owner still persists each member's value.

`EnergyItemInventory` supplies discharge and charge rows:

```java
var charging = new EnergyItemInventory(changed);
long transferred = charging.tick(machineEnergy);
```

Create the inventory once for its owner, tick on the server, and serialize it with that owner. `changed` marks slot changes for saving. Implement `EnergyItemStorage` to expose the rows, or use attached-inventory support for foreign block entities.

`EnergyTransfer` respects receiver demand and transfer limits. `EnergyOutputRouter` coordinates the external outputs of a shared multiblock store.

## Snapshots and Saved Data

Use detached snapshots when publishing mutable NBT. For a field-level difference:

```java
CompoundTag patch = CompoundTagDelta.between(previous, current);
CompoundTag received = previous.copy();
CompoundTagDelta.apply(received, patch);
```

Keep `previous` unchanged until the next baseline is accepted. `DocumentHistory<T>` adds reversible editor history using your existing encode/decode functions.

Use the host's store for domain data: [tablet app data](tablet.md#app-data) and [script files](scripting.md#files-and-media) have their own update paths.

## Synchronization

For an existing block entity with a valid update packet, queue its newest live data:

```java
blockEntity.setChanged();
BlockEntityDataSync.enqueue(blockEntity);
```

The library coalesces packets at the end of the server tick. This avoids a mesh update for data-only changes; use the normal block update path when the visual block state needs rebuilding. Queueing a packet does not replace `setChanged()` for saved data.

[PayloadTransferChannel](../src/main/java/com/rieno/gadgetsandgizmos/lib/network/PayloadTransferChannel.java) handles bounded larger payloads through your existing typed NeoForge messages. Keep one channel instance for the protocol:

```java
var channel = new PayloadTransferChannel(
        ResourceLocation.fromNamespaceAndPath("yourmod", "data_transfer"));
```

In your payload registration listener, with `type`, `codec`, and `handler` already defined:

```java
var registrar = event.registrar("1");
channel.register(registrar);
channel.playToServer(registrar, type, codec, handler);
```

Register a channel once and validate target/access/revision in server handlers. For a server-to-player message, register its route with `playToClient`, then use `sendToPlayer(player, payload)`.

For a stream which should wait until its previous large publication clears:

```java
boolean queued = channel.trySendToPlayer(player, streamKey, () -> payload);
```

`streamKey` identifies that target's stream and `payload` is its current typed message. A false result means it was not sent; retain the need to publish a fresh value later. Capture live state on its owning thread before using asynchronous encoding overloads.

## Item Handlers and Safe Inventory Actions

These APIs operate on existing physical handlers. None of their displayed stacks is a substitute for the owning inventory.

| API in `inventory` | Use |
| --- | --- |
| [IndexedItemHandler](#api-indexeditemhandler) and its [Cache](#api-indexeditemhandler.cache) | Combine modifiable inventories with indexed slot lookup; refresh the cached view after membership changes. |
| [RoutedItemHandler](#api-routeditemhandler) | Resolve each visible slot to its current physical owner. |
| [SingleItemSlotInventory](#api-singleitemslotinventory) | One item per slot, caller-owned acceptance rules, and hand insertion/extraction. |
| [ItemInventoryCapacity.insertable](#api-iteminventorycapacity) | Simulate how many of a template fit, using a long result. |
| [ItemInventoryCapacity.compact](#api-iteminventorycapacity) | Compact eligible real slots without inventing or deleting items. |
| [ItemTransfers.move/count](#api-itemtransfers) | Bounded movement and component-aware counting through actual handlers. |
| [ItemStorageGrid](#api-itemstoragegrid) | Filter/page/group real slots, then perform simulate/extract/insert/exchange against their physical owners. |
| [ItemSlotActions](#api-itemslotactions) | Run an explicit input-to-output action only when the output can receive it. |
| [TimedItemSlotAction](#api-timeditemslotaction) | Retain a delayed action while requiring the same input and available output. |

<a id="api-indexeditemhandler"></a>
<details>
<summary>IndexedItemHandler — usage and parameters</summary>

Both inputs are real `IItemHandlerModifiable` instances. Combined slot indices traverse them in the supplied order. Treat `shown` as a borrowed stack; perform edits through insert/extract/set methods. Its `Cache.get(handlers)` reuses a view until member identities change.

```java
var combined = new IndexedItemHandler(firstInventory, secondInventory);
ItemStack shown = combined.getStackInSlot(0);
```

Calls and parameter types (`inventory`):

```text
IndexedItemHandler(IItemHandlerModifiable... handlers)
int getIndexForSlot(int slot)
Cache.IndexedItemHandler get(List<? extends IItemHandlerModifiable> handlers)
```

[Source: IndexedItemHandler.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/IndexedItemHandler.java)

</details>

<a id="api-routeditemhandler"></a>
<details>
<summary>RoutedItemHandler — usage and parameters</summary>

`slotCount` is the visible number of slots. The `IntFunction<IItemHandlerModifiable>` returns the current handler for that same slot index; the index is forwarded to that handler. Use owners whose slot layouts match, rather than assuming this wrapper translates local indices.

```java
var routed = new RoutedItemHandler(slotCount, slot -> inventories.get(slot));
```

Calls and parameter types (`inventory`):

```text
record RoutedItemHandler(int slots, IntFunction<IItemHandlerModifiable> owner) implements IItemHandlerModifiable
int getSlots()
ItemStack getStackInSlot(int slot)
ItemStack insertItem(int slot, ItemStack stack, boolean simulate)
ItemStack extractItem(int slot, int amount, boolean simulate)
int getSlotLimit(int slot)
boolean isItemValid(int slot, ItemStack stack)
void setStackInSlot(int slot, ItemStack stack)
```

[Source: RoutedItemHandler.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/RoutedItemHandler.java)

</details>

<a id="api-singleitemslotinventory"></a>
<details>
<summary>SingleItemSlotInventory — usage and parameters</summary>

`allowed` is a `BiPredicate<Integer, ItemStack>` checking the slot and stack; `changed` is an `IntConsumer` marking the affected slot for save/sync. Slots hold one item. Pass the real held stack and logical-side flag; apply the operation through the normal server interaction flow.

```java
var slots = new SingleItemSlotInventory(4, allowed, changed);
boolean inserted = slots.insertFromHand(player, held, level.isClientSide);
```

Calls and parameter types (`inventory`):

```text
SingleItemSlotInventory(int slots, BiPredicate<Integer, ItemStack> allowed, IntConsumer changed)
int getSlotLimit(int slot)
boolean isItemValid(int slot, ItemStack stack)
void onContentsChanged(int slot)
void setStackInSlot(int slot, ItemStack stack)
void deserializeNBT(HolderLookup.Provider provider, CompoundTag tag)
int matchingSlot(ItemStack stack)
boolean insertFromHand(Player player, ItemStack stack, boolean client)
boolean extractToPlayer(int slot, Player player, boolean client)
```

[Source: SingleItemSlotInventory.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/SingleItemSlotInventory.java)

</details>

<a id="api-iteminventorycapacity"></a>
<details>
<summary>ItemInventoryCapacity — usage and parameters</summary>

`handler` is physical storage; `template` includes the desired item components and the long limit bounds the capacity query. The first call simulates room. `compact` changes eligible real slots, so run it on the server and mark the owner dirty through its normal handler callbacks.

```java
long room = ItemInventoryCapacity.insertable(handler, template, 64);
ItemInventoryCapacity.compact(modifiableHandler, stack -> stack.is(Items.IRON_INGOT));
```

Calls and parameter types (`inventory`):

```text
static long insertable(IItemHandler inventory, ItemStack template, long maximum)
static void compact(IItemHandlerModifiable inventory, Predicate<ItemStack> eligible)
```

[Source: ItemInventoryCapacity.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/ItemInventoryCapacity.java)

</details>

<a id="api-itemtransfers"></a>
<details>
<summary>ItemTransfers — usage and parameters</summary>

Source/destination are real `IItemHandler` values, the predicate chooses eligible stacks, and the integer limit bounds this operation. `recover` is a `Consumer<ItemStack>` returning any extracted remainder to safe storage. The result is the actual moved count, which can be smaller than 16.

```java
int moved = ItemTransfers.move(source, destination,
        stack -> stack.is(Items.IRON_INGOT), 16, recover);
```

Calls and parameter types (`inventory`):

```text
static int move(IItemHandler source, IItemHandler target, Predicate<ItemStack> filter, int limit)
static int move(IItemHandler source, IItemHandler target, Predicate<ItemStack> filter, int limit, Consumer<ItemStack> recovery)
static long count(IItemHandler handler, ItemStack item)
TransferRecoveryException.ItemStack remainder()
```

[Source: ItemTransfers.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/ItemTransfers.java)

</details>

<a id="api-itemstoragegrid"></a>
<details>
<summary>ItemStorageGrid — usage and parameters</summary>

Retain `grid`. `handlers` are the real physical sources, `search` filters their rows, and pagination is in rows with nine columns. `visibleSlot` identifies the current displayed slot; `exchange` performs real transfer and returns the new carried stack. Apply the return and recover remainders; never edit `grid.stack()` as an inventory copy.

```java
grid.refreshGrouped(handlers, search, firstRow, visibleRows, 9);
ItemStack cursor = grid.exchange(visibleSlot, carried, recover);
```

Calls and parameter types (`inventory`):

```text
void refresh(Collection<? extends IItemHandler> sources, String search, int row, int rows)
void refresh(Collection<? extends IItemHandler> sources, String search, int row, int rows, int columns)
void refreshGrouped(Collection<? extends IItemHandler> sources, String search, int row, int rows, int columns)
int rows()
int row()
ItemStack stack(int slot)
long count(int slot)
ItemStack extract(int slot, int amount)
ItemStack simulateExtract(int slot, int amount)
ItemStack exchange(int slot, ItemStack offered, java.util.function.Consumer<ItemStack> recover)
ItemStack insert(ItemStack stack, int preferredSlot, boolean simulate)
```

[Source: ItemStorageGrid.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/ItemStorageGrid.java)

</details>

<a id="api-itemslotactions"></a>
<details>
<summary>ItemSlotActions — usage and parameters</summary>

The integers are input/output slot indices in a real `Container`. The predicate accepts the input; `transform` is a `UnaryOperator<ItemStack>` producing the intended result. The helper checks output space before consuming input. Mark the owner changed after a successful operation.

```java
boolean changed = ItemSlotActions.apply(container, 0, 1,
        stack -> stack.is(Items.IRON_INGOT), transform);
```

Calls and parameter types (`inventory`):

```text
static boolean apply(Container container, int inputSlot, int outputSlot, Predicate<ItemStack> allowed, UnaryOperator<ItemStack> action)
```

[Source: ItemSlotActions.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/ItemSlotActions.java)

</details>

<a id="api-timeditemslotaction"></a>
<details>
<summary>TimedItemSlotAction — usage and parameters</summary>

Retain `action` once per pending operation. Slot 0 is input, slot 1 output, `actionId` identifies your operation, and duration is in game ticks. Tick on the server; only perform the final transformation on `READY`. A changed input/blocked output can cancel it.

```java
boolean started = action.start(container, 0, 1, actionId, 40);
var state = action.tick(container);
```

Calls and parameter types (`inventory`):

```text
boolean start(Container container, int inputSlot, int outputSlot, int action, int duration)
State tick(Container container)
boolean isActive()
int action()
int progress()
int duration()
void cancel()
State: IDLE, RUNNING, READY, CANCELLED
```

[Source: TimedItemSlotAction.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/TimedItemSlotAction.java)

</details>

<a id="api-indexeditemhandler.cache"></a>
<details>
<summary>IndexedItemHandler.Cache — usage and parameters</summary>

Retain the cache with the inventory owner rather than creating it on every query. `memberHandlers` is the current ordered list of `IItemHandlerModifiable` members. The cache reuses the combined handler while the member identities and ordering remain the same; query it again after membership changes.

```java
var cache = new IndexedItemHandler.Cache();
IndexedItemHandler combined = cache.get(memberHandlers);
```

Calls and parameter types (`inventory`):

```text
IndexedItemHandler get(List<? extends IItemHandlerModifiable> handlers)
```

[Source: IndexedItemHandler.Cache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/IndexedItemHandler.java)

</details>

For example, check room before scheduling a transfer:

```java
long room = ItemInventoryCapacity.insertable(destination, template, 64);
```

`destination` is the real handler and `template` is the requested item/components. This is a capacity observation; revalidate during the actual operation because another transfer can change the inventory.

Use the recovery callback on `ItemTransfers.move` when a destination can reject an already-extracted remainder. `TransferRecoveryException.remainder()` reports material which still needs recovery. A failed insertion must not turn that remainder into a discarded display copy.

`FluidContainerTransfers.transfer` and `transferBucket` exchange the carried container against a real tank and return the new carried stack. The caller applies that return value; surplus containers are returned to the player through the helper's normal path.

## Transfer Rates and Balancing

`TransferMeter` records gross input/output over twenty completed ticks. Record accepted transfers, including execution but excluding simulation:

```java
meter.record(acceptedInput, acceptedOutput);
var perTick = meter.rates();
double perSecond = TransferRateUnit.SECOND.convert(perTick.input());
```

`meter` is retained by the storage owner and uses its game-time supplier. `TransferTrackedResources` wraps adapted physical handlers with stable identities; `TransferItemStackHandler` also tracks direct slot changes. `TransferTrackedStorage.find` lets a consumer ask for the common rate contract.

`ResourceBalancer.balance` equalizes compatible pools within `Limits(items, fluids, energy)`. Supply the intended item/fluid predicates and use its returned `Result` to see actual moved totals and changed pools. Counting a store twice in the input list is still an identity error; normalize shared storage first.

## Storage Catalogues and Stock Targets

`ContainerDataSource` supplies the physical containers and optional side represented by a display/network entry. `ContainerContentsSnapshot.capture` produces bounded detailed rows for one target. `ContainerNetworkSnapshot.capture/captureSplit` pages totals for a collection; `capturePool` selects one resource category/filter against an existing pool.

For a page of an already validated network:

```java
var page = ContainerNetworkSnapshot.capture(members, 0, 54);
```

`members` is the loaded, access-filtered collection. Offset and limit belong to the query, not the saved contents. Refresh the page after a transfer rather than mutating its serialized totals to pretend a transfer happened.

`ContainerAutomation` stores owner, controller reference, and desired `StockTarget` values. `StockTarget.deficit(stored, pending)` subtracts both current stock and work already on the way.

Use the target's saved-data store when editing desired stock:

```java
var store = ContainerAutomationStore.get(level);
var settings = store.configure(playerId, scope, pos);
if (playerId.equals(settings.owner()) && settings.setTarget(template, 64, "Restock")) store.setDirty();
```

The host validates the player and target before this edit. `ContainerAutomationRuntime` performs bounded loaded-container work; a host selecting its transfer limit uses `setTransferLimit`. Do not run a second independent replenisher for the same settings each render tick.

## FE Networks and Electrical Contracts

[EnergyNetwork](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/EnergyNetwork.java) shares loaded conductor topology between simulation, receiving, and passive distribution. Its `Connections` describes which of your block states are conductors and which sides connect.

```java
var network = EnergyNetwork.get(level, conductorPos, connections);
int accepted = network.receive(conductorPos, inputFace, offeredFe, false);
```

`connections` is your retained topology policy. The amount is FE accepted, not the offered amount. Call `tick` from the network's server lifecycle for passive distribution. Invalidate after a conductor's connectivity changes so later operations do not use stale topology.

| Energy API | Supply/use |
| --- | --- |
| [CombinedEnergyStorage](#api-combinedenergystorage) | Live member stores sharing exact long totals; normalize duplicate members. `adapt` wraps an ordinary FE handler. |
| [DistributedEnergyStorage](#api-distributedenergystorage) | Live members plus per-member read/write functions; energy stays saved on those members. |
| [EnergyOutputRouter](#api-energyoutputrouter) | A retained external-output view for a multiblock; invalidate when its neighbours/membership change. |
| [EnergyTransfer](#api-energytransfer) | Real bounded source-to-receiver movement respecting receiver demand. |
| [EnergyStorageProbe](#api-energystorageprobe) | Exact telemetry when a store supplies it, with ordinary FE fallback. |
| [AttachedEnergyInventory](#api-attachedenergyinventory) | Persistent charging rows attached to an existing owner, with an active predicate and current storage supplier. |
| [ElectricalConsumer](#api-electricalconsumer) | Nominal voltage and watt demand backed by the same FE input buffer the machine actually uses. |
| [ElectricalStorage](#api-electricalstorage) | Exact shared store, physical members, connector limits, and an electrical-change callback. |
| [ConnectorOutputLimits](#api-connectoroutputlimits) | Independent per-face watts, volts, and polarity with NBT persistence. |
| [EnergyUnitConversion](#api-energyunitconversion) | Shared FE-per-watt-per-tick conversion and watt-hour reporting. |

<a id="api-combinedenergystorage"></a>
<details>
<summary>CombinedEnergyStorage — usage and parameters</summary>

`memberStores` is the current list of `LongEnergyStorage` physical members. Retain the combined view, refresh membership through the supplier, and avoid duplicate stores. Amounts/results are long FE; `true` simulates without changing contents.

```java
var combined = new CombinedEnergyStorage(() -> memberStores);
long accepted = combined.receiveEnergy(1000, false);
```

Calls and parameter types (`power`):

```text
CombinedEnergyStorage(Supplier<List<LongEnergyStorage>> members)
static CombinedEnergyStorage indexed(Supplier<List<LongEnergyStorage>> members)
static LongEnergyStorage adapt(IEnergyStorage storage)
long receiveEnergy(long amount, boolean simulate)
long extractEnergy(long amount, boolean simulate)
long getEnergyStored()
long getMaxEnergyStored()
boolean canExtract()
boolean canReceive()
```

[Source: CombinedEnergyStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/CombinedEnergyStorage.java)

</details>

<a id="api-distributedenergystorage"></a>
<details>
<summary>DistributedEnergyStorage — usage and parameters</summary>

`members` supplies the current physical `List<Member>`, `readFe` is a `ToLongFunction<Member>`, and `writeFe` is an `ObjLongConsumer<Member>` saving each member value. Capacity receives the member count. Persist through the member setter and call `invalidate()` after membership changes.

```java
var storage = new DistributedEnergyStorage<Member>(members, readFe, writeFe,
        count -> count * 1_000_000L);
```

Calls and parameter types (`power`):

```text
DistributedEnergyStorage(Supplier<List<T>> members, ToLongFunction<T> read, ObjLongConsumer<T> write, LongUnaryOperator capacity)
void invalidate()
long getEnergyStored()
long getMaxEnergyStored()
boolean canExtract()
boolean canReceive()
long receiveEnergy(long amount, boolean simulate)
long extractEnergy(long amount, boolean simulate)
```

[Source: DistributedEnergyStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/DistributedEnergyStorage.java)

</details>

<a id="api-energyoutputrouter"></a>
<details>
<summary>EnergyOutputRouter — usage and parameters</summary>

Retain `router` per shared store. `members` is its current physical block-entity list and `source` is the same `IEnergyStorage` exposed elsewhere. The result is actual FE sent this tick. `invalidate()` after membership/neighbour changes refreshes its external output view.

```java
long moved = router.tick(level, members, source);
```

Calls and parameter types (`power`):

```text
void invalidate()
long tick(Level current, List<? extends BlockEntity> currentMembers, IEnergyStorage source)
```

[Source: EnergyOutputRouter.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/EnergyOutputRouter.java)

</details>

<a id="api-energytransfer"></a>
<details>
<summary>EnergyTransfer — usage and parameters</summary>

Both lists contain real `IEnergyStorage` handlers. The operation respects their extraction/insertion demand and returns accepted FE. Run on the owning server thread; do not count offered energy as moved when the receiver accepts less.

```java
long moved = EnergyTransfer.transfer(List.of(source), List.of(receiver));
```

Calls and parameter types (`power`):

```text
static long supplyAdjacent(Level level, BlockPos pos, IEnergyStorage source)
static long transfer(List<? extends IEnergyStorage> sources, List<? extends IEnergyStorage> targets)
static long route(List<? extends IEnergyStorage> sources, List<? extends IEnergyStorage> targets)
static int transfer(IEnergyStorage source, IEnergyStorage target)
static int balance(IEnergyStorage source, IEnergyStorage target, int limit)
static boolean canRoute(IEnergyStorage source, IEnergyStorage target)
static boolean isBidirectional(IEnergyStorage storage)
```

[Source: EnergyTransfer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/EnergyTransfer.java)

</details>

<a id="api-energystorageprobe"></a>
<details>
<summary>EnergyStorageProbe — usage and parameters</summary>

The first call resolves an optional long-FE store at a loaded target. Supply its ordinary `IEnergyStorage` capability as fallback to `read`; use `reading.stored()` and `capacity()` as long totals. An integer capability maximum is not proof of the physical long capacity.

```java
var exact = EnergyStorageProbe.findExact(level, pos);
var reading = EnergyStorageProbe.read(standardCapability, exact);
```

Calls and parameter types (`power`):

```text
static @Nullable LongEnergyStorage findExact(@Nullable Level level, @Nullable BlockPos pos)
static Reading read(@Nullable IEnergyStorage standard, @Nullable LongEnergyStorage exact)
record Reading(long stored, long capacity)
```

[Source: EnergyStorageProbe.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/EnergyStorageProbe.java)

</details>

<a id="api-attachedenergyinventory"></a>
<details>
<summary>AttachedEnergyInventory — usage and parameters</summary>

`owner` is the existing block entity, the supplier resolves its current FE store, and the predicate enables charging. Retain the attachment; its event path ticks the slots. `drop()` releases contents on the intended removal path, while `mergeInto` moves them into a native charging inventory.

```java
var attached = new AttachedEnergyInventory(owner, () -> storage, () -> active);
EnergyItemInventory slots = attached.inventory();
```

Calls and parameter types (`power`):

```text
AttachedEnergyInventory(BlockEntity owner, Supplier<IEnergyStorage> storage, BooleanSupplier active)
EnergyItemInventory inventory()
void drop()
void mergeInto(EnergyItemInventory target)
@SubscribeEvent public static void tick(ServerTickEvent.Post event)
@SubscribeEvent(priority = net.neoforged.bus.api.EventPriority.LOWEST) public static void drops(BlockDropsEvent event)
@SubscribeEvent(priority = net.neoforged.bus.api.EventPriority.LOWEST) public static void creativeBreak(BlockEvent.BreakEvent event)
```

[Source: AttachedEnergyInventory.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/AttachedEnergyInventory.java)

</details>

<a id="api-electricalconsumer"></a>
<details>
<summary>ElectricalConsumer — usage and parameters</summary>

These are methods on your existing `ElectricalConsumer` implementation. `energy` is the same real FE input buffer used by ordinary automation. Also supply `electricalMembers()` for the physical attachments. Voltage is volts and demand is watts; the host converter applies its configured FE conversion.

```java
@Override public IEnergyStorage electricalInput() { return energy; }
@Override public double requiredVoltage() { return 240; }
@Override public double demandWatts() { return running ? 500 : 0; }
```

Calls and parameter types (`power`):

```text
public interface ElectricalConsumer
IEnergyStorage electricalInput()
List<? extends BlockEntity> electricalMembers()
double requiredVoltage()
double demandWatts()
static ElectricalConsumer find(BlockEntity entity)
```

[Source: ElectricalConsumer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/ElectricalConsumer.java)

</details>

<a id="api-electricalstorage"></a>
<details>
<summary>ElectricalStorage — usage and parameters</summary>

Implement these on the existing store and supply `electricalMembers()` for its physical blocks. Both objects are retained owner state; save the limits and member energy normally. `electricalChanged()` is the notification hook after settings change.

```java
@Override public LongEnergyStorage electricalStorage() { return storage; }
@Override public ConnectorOutputLimits connectorOutputLimits() { return limits; }
```

Calls and parameter types (`power`):

```text
public interface ElectricalStorage
LongEnergyStorage electricalStorage()
List<? extends BlockEntity> electricalMembers()
ConnectorOutputLimits connectorOutputLimits()
static ElectricalStorage find(BlockEntity target)
default void electricalChanged()
```

[Source: ElectricalStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/ElectricalStorage.java)

</details>

<a id="api-connectoroutputlimits"></a>
<details>
<summary>ConnectorOutputLimits — usage and parameters</summary>

Retain limits per physical store. The face selects an independent attachment; watts bounds power, volts is nominal voltage, and polarity is a sign. Check setter results for a rejected/unchanged edit, then save/sync. `read(saved)` restores them.

```java
limits.setWatts(Direction.NORTH, 1000);
limits.setVolts(Direction.NORTH, 240);
limits.setPolarity(Direction.NORTH, -1);
CompoundTag saved = limits.write();
```

Calls and parameter types (`power`):

```text
double watts(Direction face)
double volts(Direction face)
int polarity(Direction face)
double signedVolts(Direction face)
boolean setPolarity(Direction face, int sign)
boolean setWatts(Direction face, double watts)
boolean setVolts(Direction face, double volts)
void read(CompoundTag tag)
CompoundTag write()
public static final double DEFAULT_WATTS
public static final double MAX_WATTS
public static final double DEFAULT_VOLTS
public static final double MAX_VOLTS
```

[Source: ConnectorOutputLimits.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/ConnectorOutputLimits.java)

</details>

<a id="api-energyunitconversion"></a>
<details>
<summary>EnergyUnitConversion — usage and parameters</summary>

`fePerWatt` is FE per watt per tick. Positive watts receives FE into the store; negative watts extracts it, and the signed return reports actual accepted movement. `maxFe` bounds the absolute transfer. `wattHours` converts stored FE using the same convention.

```java
double wattHours = EnergyUnitConversion.wattHours(storedFe, fePerWatt);
long moved = EnergyUnitConversion.transfer(storage, watts, fePerWatt, maxFe);
```

Calls and parameter types (`power`):

```text
static long transfer(LongEnergyStorage storage, double watts, double fePerWatt, long limit)
static double wattHours(long energy, double fePerWatt)
```

[Source: EnergyUnitConversion.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/power/EnergyUnitConversion.java)

</details>

These electrical contracts describe the library's devices. Converters for another mod's electrical network are separate integrations. Do not create a second energy balance just for a second capability view.

## Filter Menus and Item-Owned Data

`GhostInventoryMenu` is a menu base for filter/template slots. Implement its ghost inventory and save callbacks around your existing content; player slots remain real inventory slots. `GhostSlotSelection.contains/accept` lets an existing selector place a template only in supported ghost slots:

```java
boolean selected = GhostSlotSelection.accept(menu, slot, chosenStack);
```

`menu`, `slot`, and the chosen stack come from the current menu interaction. This selects a template; it is not an item transfer or item grant.

`item.ItemBindingData.read/write/clear` edits a binding under your chosen root while preserving unrelated components and player naming. `ItemSelectionConfig` registers item-owned option IDs and allowed equipment slots, then validates an edit against the exact stack opened by the server. Its `begin` token and `apply` operation prevent an old screen from editing a different replacement item.

`TimedTransformingItem` supplies a saved finish-tick transformation for an existing item type. `TimedItemTransformations` observes/ticks passive containers and item handlers, including fluid-triggered variants, so moving a stack does not restart its timer. Use the returned transformed stack in the real slot.

## Ordered Documents and Long Text

`CompoundTagDelta` is a difference against a known baseline. When a host needs ordered transfer and reset handling, use [CompoundTagPublication](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/CompoundTagPublication.java) and `CompoundTagReplica` instead of applying arbitrary patches:

```java
var update = publication.publish(currentDocument);
if (update != null) {
    boolean accepted = replica.accept(update);
}
```

These are two ends of the same host protocol: `publication` belongs to the publisher and `replica` to one receiving stream. An unchanged document returns null. Transport a non-null `update.toTag()` and reconstruct with `Update.fromTag`. A rejected/missing base requires a fresh baseline. Send prepared publications in order; if an update is discarded, reset the publication and send a new baseline. Clear publisher/replica state when switching owners/streams.

| NBT helper | Use |
| --- | --- |
| [CompoundTagCopies](#api-compoundtagcopies) | Copy/compare selected fields while omitting heavy unrelated payloads. |
| [CompoundTagHistory](#api-compoundtaghistory), [DocumentHistory](#api-documenthistory) | Bounded reversible editor history rather than a full independent save per frame. |
| [CompoundTagTraversal](#api-compoundtagtraversal) | Visit nested compounds before modifying their own keys. |
| [TextTagAccess](#api-texttagaccess) | Retain long text beyond an ordinary NBT string's encoding limit; always read through the matching helper. |
| [UuidStringTags](#api-uuidstringtags) | UUID-keyed labels with malformed stored identifiers skipped on read. |
| [BlockStateSnapshots](#api-blockstatesnapshots) | Resolve portable block states with explicit fallback IDs instead of silently treating missing registrations as air. |
| [BlockEntitySnapshots](#api-blockentitysnapshots) | Create detached previews only for compatible state/type data. They are not live authoritative block entities. |
| [ChunkedTagPayload](#api-chunkedtagpayload) | Bounded compressed NBT in transferable chunks. |

<a id="api-compoundtagcopies"></a>
<details>
<summary>CompoundTagCopies — usage and parameters</summary>

The set contains top-level keys to omit, such as a large source field transmitted separately. Results are detached copies/comparisons; omitting a field for one publication does not delete it from the authoritative document.

```java
CompoundTag light = CompoundTagCopies.copyExcept(document, Set.of("Source"));
boolean same = CompoundTagCopies.equalsExcept(previous, current, Set.of("Source"));
```

Calls and parameter types (`nbt`):

```text
static CompoundTag copyExcept(CompoundTag src, Set<String> omitted)
static CompoundTag copyReplacing(CompoundTag src, CompoundTag replacements, Set<String> keys)
static boolean equalsExcept(CompoundTag first, CompoundTag second, Set<String> omitted)
```

[Source: CompoundTagCopies.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/CompoundTagCopies.java)

</details>

<a id="api-compoundtaghistory"></a>
<details>
<summary>CompoundTagHistory — usage and parameters</summary>

Retain one history per editor. Capacity bounds retained documents; `push` adds the current state and `get` reconstructs an indexed retained document. Use `append/remove/clear` according to the owner’s undo policy rather than saving a frame every render call.

```java
var history = new CompoundTagHistory(32);
history.push(document);
CompoundTag previous = history.get(0);
```

Calls and parameter types (`nbt`):

```text
CompoundTagHistory(int capacity)
int size()
void push(CompoundTag tag)
void append(CompoundTag tag)
CompoundTag get(int idx)
void remove(int idx)
void clear()
```

[Source: CompoundTagHistory.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/CompoundTagHistory.java)

</details>

<a id="api-documenthistory"></a>
<details>
<summary>DocumentHistory — usage and parameters</summary>

`encode` converts your document to detached `CompoundTag`; `decode` reconstructs it. Retain history per editor and handle an empty history before `pop`. Restoring an undo document still uses the host’s validated save/apply path.

```java
var history = new DocumentHistory<Document>(32, encode, decode);
history.push(document);
Document restored = history.pop();
```

Calls and parameter types (`nbt`):

```text
DocumentHistory(int capacity, Function<T, CompoundTag> encode, Function<CompoundTag, T> decode)
void push(T val)
T pop()
T pollFirst()
T removeLast()
boolean add(T val)
int size()
void clear()
Iterator<T> iterator()
```

[Source: DocumentHistory.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/DocumentHistory.java)

</details>

<a id="api-compoundtagtraversal"></a>
<details>
<summary>CompoundTagTraversal — usage and parameters</summary>

The visitor receives each nested compound after its descendants and returns whether it changed that compound. This example removes one legacy key without retaining mutable traversal state. Apply to an authorized/detached document; the optional descend predicate can skip unrelated payloads.

```java
int changed = CompoundTagTraversal.visitPostOrder(data, compound -> {
    if (!compound.contains("LegacyName")) return false;
    compound.remove("LegacyName");
    return true;
});
```

Calls and parameter types (`nbt`):

```text
static int visitPostOrder(Tag root, Predicate<CompoundTag> visitor)
static int visitPostOrder(Tag root, Predicate<CompoundTag> visitor, BiPredicate<CompoundTag, String> descend)
```

[Source: CompoundTagTraversal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/CompoundTagTraversal.java)

</details>

<a id="api-texttagaccess"></a>
<details>
<summary>TextTagAccess — usage and parameters</summary>

`data` owns the field, the string key identifies it, and `source` is the possibly long text. Always use matching `get/contains`; an ordinary `getString` does not read the helper’s alternative long-text representation.

```java
TextTagAccess.put(data, "Source", source);
String restored = TextTagAccess.get(data, "Source");
```

Calls and parameter types (`nbt`):

```text
static void put(CompoundTag tag, String key, String text)
static String get(CompoundTag tag, String key)
static boolean contains(CompoundTag tag, String key)
```

[Source: TextTagAccess.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/TextTagAccess.java)

</details>

<a id="api-uuidstringtags"></a>
<details>
<summary>UuidStringTags — usage and parameters</summary>

`labels` is your UUID-to-label map. Reading skips malformed UUID keys rather than inventing identities. Keep the returned labels separate from access/ownership decisions.

```java
CompoundTag saved = UuidStringTags.write(labels);
Map<UUID, String> loaded = UuidStringTags.read(saved);
```

Calls and parameter types (`nbt`):

```text
static CompoundTag write(Map<UUID, String> entries)
static Map<UUID, String> read(CompoundTag data)
```

[Source: UuidStringTags.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/UuidStringTags.java)

</details>

<a id="api-blockstatesnapshots"></a>
<details>
<summary>BlockStateSnapshots — usage and parameters</summary>

`blockLookup` is a `HolderGetter<Block>` from the current registry provider, `tag` is portable state NBT, and `fallbacks` maps unavailable block IDs to intended substitutes. A missing state stays unavailable; do not silently replace it with air.

```java
BlockState state = BlockStateSnapshots.read(blockLookup, tag, fallbacks);
if (state == null) return;
```

Calls and parameter types (`nbt`):

```text
static @Nullable BlockState read(HolderGetter<Block> registry, CompoundTag data, Map<ResourceLocation, ResourceLocation> fallbacks)
```

[Source: BlockStateSnapshots.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/BlockStateSnapshots.java)

</details>

<a id="api-blockentitysnapshots"></a>
<details>
<summary>BlockEntitySnapshots — usage and parameters</summary>

Supply the preview level/position, compatible block state, and detached block-entity NBT. The result is for presentation, not a registered live machine or authoritative world object. Handle unavailable registrations/types; do not tick it into real inventories.

```java
BlockEntity preview = BlockEntitySnapshots.create(level, pos, state, data);
if (preview == null) return;
```

Calls and parameter types (`nbt`):

```text
static boolean isInitializing(BlockEntity entity)
static void initializeClientSnapshot(BlockEntity entity, CompoundTag data, net.minecraft.core.HolderLookup.Provider provider)
static @Nullable BlockEntity create(Level level, BlockPos pos, BlockState state, CompoundTag data)
```

[Source: BlockEntitySnapshots.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/BlockEntitySnapshots.java)

</details>

<a id="api-chunkedtagpayload"></a>
<details>
<summary>ChunkedTagPayload — usage and parameters</summary>

Use the envelope as transport data; encode/decode enforce the helper’s compressed size/chunk bounds. Catch malformed/oversized input through the host failure path. A chunked document still needs ordered authorized delivery.

```java
CompoundTag envelope = ChunkedTagPayload.encode(document);
CompoundTag restored = ChunkedTagPayload.decode(envelope);
```

Calls and parameter types (`nbt`):

```text
static CompoundTag encode(CompoundTag data)
static CompoundTag decode(CompoundTag envelope)
public static final int CHUNK_BYTES
public static final int MAX_COMPRESSED_BYTES
```

[Source: ChunkedTagPayload.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/nbt/ChunkedTagPayload.java)

</details>

For long source/text fields:

```java
TextTagAccess.put(data, "Source", source);
String restored = TextTagAccess.get(data, "Source");
```

Use the same encoding on readers and writers. Do not read a potentially chunked long-text field with `getString` and assume an empty result means the user saved nothing.

## Saved Documents and Databases

`storage.JsonFileOperations` keeps named JSON operations inside an approved directory. `read`, `upsert`, `update`, and `delete` distinguish creation, editing, and removal. The caller handles `IOException` and decides which server-owned directory the user is allowed to edit.

`SharedDocumentMetadata.apply` adds author/application/version attribution to a shared document; `copy` preserves it independently of renaming the file.

For a database-backed feature, `database.SqliteConnections.connect(url)` selects the library's available SQLite provider:

```java
try (var connection = SqliteConnections.connect(databaseUrl)) {
    saveDocument.accept(connection);
}
```

`databaseUrl` is the host's chosen JDBC URL and `saveDocument` is your database operation. Handle SQL/I/O failures, use transactions for related writes, and keep the connection's lifetime with its owner. The helper opens a connection; it does not define a graph/tablet schema for your mod.

## Additional Storage Boundaries

`LocalResourcePool` retains a pool while the physical item/fluid/FE handler identities remain unchanged. `FuelResourceStorage` exposes a selected fuel pool separately from general cargo. `FluidSelection.resolve` converts graph text into a stable registered selection before editing that fuel/pump configuration.

`ItemCountData` synchronizes nonnegative long item totals across vanilla menu data's small values. `ItemStackNbtSanitizer.withoutUnavailableItems` removes unavailable item references before inventory/config codecs read old data; keep unrelated content intact.

`item.BlockEntityItemDrops` carries approved block-entity data into normal drops. `BlockPickup.pickup` grants pickup loot only after its supplied removal operation succeeds. Never create the retained drop first and leave the original live block in place after a failed removal.

`NearbyWorkerOrchestrators.find` resolves an accessible loaded manager for a target without requiring a saved tablet binding. It is still a server query with an owner/range; it does not grant access to the nearest manager regardless of policy.

`network.BlockEntitySnapshotChannel` fetches large client-only data after a small deferred chunk tag. A host supplies the typed transport, server resolver, client sender/handler, and `Source.clientSnapshot`. Register once, request only for the actual dimension/target, and keep authorization in the server resolver.

`CompressedTagCodec` independently bounds compressed bytes and expanded NBT allocation. `PayloadTransferBuffer` owns chunk assembly and `PayloadTransferBudget` reserves bytes/publication keys until released. Most hosts should use `PayloadTransferChannel` so those limits and lifecycle are coordinated rather than implementing a second unchecked large-payload path.

[Wiki Home](README.md)
