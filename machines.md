# Gadgets & Gizmos Library Machines

Use these APIs to make your existing machines work with compatible controllers, scripts, upgrade modules, and workers.
The main extension points are in `control`, `probe`, `discovery`, and `worker`.

## Contents

- [Controller Discovery](#controller-discovery)
- [Direct Controls](#direct-controls)
- [Data Ports](#data-ports)
- [Compute Upgrades](#compute-upgrades)
- [Worker Machines](#worker-machines)
- [Analogue Inputs and Hardware Controllers](#analogue-inputs-and-hardware-controllers)
- [Redstone and Control Ownership](#redstone-and-control-ownership)
- [Controller, Display, and Linker Hosts](#controller-display-and-linker-hosts)
- [Data Schema Updates and Block Properties](#data-schema-updates-and-block-properties)
- [Compute Pools and Thermal State](#compute-pools-and-thermal-state)
- [Embedded Components and Portable State](#embedded-components-and-portable-state)
- [Worker Requests and Endpoints](#worker-requests-and-endpoints)
- [Worker Recipes, Processing, and Movement](#worker-recipes-processing-and-movement)
- [Thrust, Direction, and Provider Contracts](#thrust-direction-and-provider-contracts)
- [Wireless and Sided Signal Extensions](#wireless-and-sided-signal-extensions)
- [Discovery Updates and Shared Host Helpers](#discovery-updates-and-shared-host-helpers)

## Controller Discovery

Classify your registered block so compatible controllers can offer it as a target:

```java
ControllerDiscoveryRegistry.register(
        ResourceLocation.fromNamespaceAndPath("yourmod", "machine"),
        ControllerDiscoveryKind.MACHINE);
```

Register once during common setup. Choose the kind matching the contract your block supplies, such as `MACHINE` or `UPGRADE_MODULE`.

For computers, displays, cameras, and ship modules, `ControlDeviceRegistry` also records the actual registered block:

```java
ControlDeviceRegistry.register(cameraBlock, ControlDeviceRegistry.Kind.CAMERA);
```

`cameraBlock` is your resolved block. Classification identifies a device; implement its supported control/view contract as well. A discovery label alone does not make a block a camera or grant access to it.

## Direct Controls

Implement `IDirectControlReceiver` on an existing block entity to accept named controller channels. The relevant method can use your normal setter:

```java
@Override public void applyDirectControllerSignal(String channelId, float value) {
    if (!"throttle".equals(channelId) || !Float.isFinite(value)) return;
    applyThrottle.accept(SignalValueType.SCALAR.toScalar(value));
}
```

Here `applyThrottle` is your callback for the machine's validated server setter, including its usual dirty/update behaviour. The host dispatches a control on its owning server thread.

`SCALAR` retains 0 through 1. `REDSTONE` rounds/clamps to 0 through 15. Choose the type explicitly; a value of `1` is ambiguous without it.

`AnalogueChannel` supplies modes, deadzone, smoothing, rates, and release/repeat behaviour. Tick it while active. For a control pass changing several devices/channels:

```java
try (var batch = ControlChangeBatch.open()) {
    receiver.applyDirectControllerSignal("throttle", 0.5F);
    receiver.applyDirectControllerSignal("steering", 0.25F);
}
```

Receivers using batch publication apply their values immediately and publish once at the end. Clear outputs when control authority ends if your machine needs that stop behaviour.

To participate, use `ControlChangeBatch.publish(this, publishUpdate)` in your setter after changing its live values. `publishUpdate` is your save/sync callback; outside a batch it runs immediately. Keep the same device object as the key for all channels in that pass.

## Data Ports

[BlockEntityDataProvider](../src/main/java/com/rieno/gadgetsandgizmos/lib/probe/BlockEntityDataProvider.java) exposes a block's supported settings and telemetry to graph data operations. Add the schema/read/write methods to your existing implementation.

For example, a machine with one writable speed setting can declare:

```java
@Override public Map<String, String> graphReadableData() {
    return Map.of("speed", "number");
}
@Override public Map<String, String> graphWritableData() {
    return Map.of("speed", "number");
}
```

Read the existing value through the matching method:

```java
@Override public GraphValue readGraphValue(String field) {
    return "speed".equals(field) ? GraphValue.number(speed.getAsDouble()) : null;
}
```

Here `speed` is your `DoubleSupplier` for the current setting. A matching write can enforce a 0 through 256 range:

```java
@Override public boolean writeGraphValue(String field, GraphValue value) {
    if (!"speed".equals(field) || value == null || !"number".equals(value.type())) return false;
    double requested = value.asNumber();
    if (!Double.isFinite(requested) || requested < 0 || requested > 256) return false;
    setSpeed.accept(requested);
    return true;
}
```

`setSpeed` is your normal server setter, including saving and updates. Choose limits which match the actual machine.

If you cannot change the target class, supply a `BlockEntityDataAdapter<T>` and register it:

```java
BlockEntityDataAdapterRegistry.register(100, machineAdapter);
```

`machineAdapter` supplies the target class, supported ports, and read/write behaviour for your integration. Its port declarations use:

```java
List.of(BlockEntityDataPort.readable("temperature", "number"),
        BlockEntityDataPort.readWrite("speed", "number"));
```

Higher-priority adapters are considered first. Return unsupported outside the target family. For dynamic schemas, update `schemaRevision` when available ports change.

Compatible callers can then inspect and use those ports without depending on your machine class:

```java
var fields = BlockEntityDataAdapterRegistry.readableData(target);
var value = BlockEntityDataAdapterRegistry.read(target, "temperature");
boolean accepted = BlockEntityDataAdapterRegistry.write(
        target, "speed", GraphValue.number(32));
```

`target` is the already validated live block entity. Keep real item transfer in inventory capabilities, not a generic writable NBT field.

## Compute Upgrades

`ComputeUpgradeItem` lets compatible module inventories recognize your hardware. Use it in your existing item registration supplier:

```java
new ComputeUpgradeItem(new Item.Properties().stacksTo(1),
        ComputeUpgradeItem.Kind.CPU, 1, 1000, 2, 0x5BA8D9, enabled);
```

This describes a Tier 1, 1000 MHz, two-core CPU; `enabled` is your availability supplier. RAM/SSD/Minidisk capacities are bytes rather than MHz. The host decides accepted slots and gameplay limits.

Implement [UpgradeModule](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/UpgradeModule.java) when your own module should provide physical inventories, connected topology, interactions, and drops. Preserve each disk's real inventory identity. `ComputeResources` gathers the hardware and file volumes from those modules.

If your controller uses budgets, calculate from installed hardware:

```java
var capacity = ComputeBudget.BUILT_IN.plus(ComputeBudget.capacity(hardware));
long ramNeeded = ComputeBudget.ramBytes(nodeCount, wireCount, reservedBytes);
long graphStorage = ComputeBudget.storageBytes(nodeCount);
```

`hardware` is the collected `ComputeResources.Hardware` list. Use `ComputeBudget.Report` for CPU/RAM/storage admission checks and player-facing limits. Count a shared storage reservation once.

`ComputeResourcePool` shares live module demand between controllers. `ComputeExecution.record` reports executed work separately from reservations. The thermal/overclock APIs apply when a host opts into those mechanics; real profiling time and gameplay reference work have separate roles.

For hardware upgrades preserving an item's component patch, register `ComponentCopyShapedRecipe.Serializer` in your own recipe serializer registry. It uses shaped recipe data and copies the centre ingredient's patch onto the result.

## Worker Machines

Use `WorkerMachine` to describe an existing processor's supported recipes and actual input/output handlers. The machine still performs its native recipe operation.

Register an adapter during setup:

```java
WorkerMachineRegistry.register(adapterId, ctx -> machineResolver.apply(ctx));
```

`adapterId` is your namespaced ID. `machineResolver` returns a `WorkerMachine` for a supported loaded target or null. Implement these methods around the machine's existing behaviour:

| Method | Supply |
| --- | --- |
| [supports(plan)](#api-table-0-supports-plan) | Whether this processor can run the requested recipe. |
| [itemInputs](#api-table-0-iteminputs) / [itemOutputs](#api-table-0-itemoutputs) | Its real receiving and produced-item handlers. |
| [fluidInputs](#api-table-0-fluidinputs) / [fluidOutputs](#api-table-0-fluidoutputs) | Real fluid paths when required. |
| [prepare](#api-table-0-prepare) / [start](#api-table-0-start) | The machine's supported preparation/start operation. |
| Site/staging overrides | Area-specific access, preloaded tools, or intermediate outputs when needed. |

<a id="api-table-0-supports-plan"></a>
<details>
<summary>supports(plan) — usage and parameters</summary>

plan is the resolved WorkerRecipePlan. This predicate should reflect actual processor/recipe feasibility, including current supported settings rather than just a matching recipe ID.

```java
if (!machine.supports(plan)) return;
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

<a id="api-table-0-iteminputs"></a>
<details>
<summary>itemInputs — usage and parameters</summary>

Return the actual receiving item handlers for this resolved plan. The worker simulates then performs real transfer; do not return copied ingredients.

```java
List<IItemHandler> inputs = machine.itemInputs(plan);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

<a id="api-table-0-itemoutputs"></a>
<details>
<summary>itemOutputs — usage and parameters</summary>

Return actual produced-item extraction paths. Keep tools and intermediate input outside this view unless the recipe contract explicitly returns them.

```java
List<IItemHandler> outputs = machine.itemOutputs(plan);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

<a id="api-table-0-fluidinputs"></a>
<details>
<summary>fluidInputs — usage and parameters</summary>

Return the physical receiving fluid paths for this plan. Amounts are millibuckets and simulation must not consume or reserve fluid.

```java
List<IFluidHandler> inputs = machine.fluidInputs(plan);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

<a id="api-table-0-fluidoutputs"></a>
<details>
<summary>fluidOutputs — usage and parameters</summary>

Return actual produced-fluid extraction paths; unsupported fluid recipes can return an empty list and reject the plan.

```java
List<IFluidHandler> outputs = machine.fluidOutputs(plan);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

<a id="api-table-0-prepare"></a>
<details>
<summary>prepare — usage and parameters</summary>

Prepare the existing processor through its native supported operation. False means the worker must not assume it can start this plan.

```java
boolean ready = machine.prepare(plan);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

<a id="api-table-0-start"></a>
<details>
<summary>start — usage and parameters</summary>

After validated delivery/preparation, start the actual native operation. The machine performs processing; a worker adapter should not fabricate finished outputs.

```java
if (machine.prepare(plan)) machine.start(plan);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachine.java)

</details>

`WorkerRecipeDefinition` retains ingredient alternatives; `WorkerRecipePlan` describes a resolved operation. Register a recipe adapter in `WorkerRecipeCatalog` when your recipe type needs conversion.

A machine adapter implements the library's worker contract. The worker recipe and orchestration APIs below are separate from adapters for particular external machine types.

## Analogue Inputs and Hardware Controllers

`AnalogueChannel` retains input state independently of a screen or physical controller. Create it once, configure its mode/rates, then tick it on the owning lifecycle:

```java
var throttle = AnalogueChannel.unsigned("throttle");
throttle.setMode(AnalogueChannelMode.DIRECT);
throttle.setDeadzone(0.1);
```

When input arrives, use `setDirectValue`; during the owner's tick, call `tick(gameTick)` and read `getValue` or `getRedstoneStrength`. Do not construct a new channel each tick, because that discards smoothing, held state, debounce, and release timing.

| Input API | Use |
| --- | --- |
| [AnalogueChannelMode](#api-analoguechannelmode) | `MOMENTARY`, `RAMP`, `STEP`, `LATCH`, or `DIRECT`; choose how press/release and repeated input affect the retained value. |
| [AnalogueChannel](#api-analoguechannel) | Signed/unsigned ranges, rise/fall, step amount, deadzone, smoothing, debounce, repeat, reset, and NBT. |
| [AnalogueAxis](#api-analogueaxis) | Combine negative/positive channels into one signed axis with axis-level deadzone/smoothing. |
| [AnalogueControlChannel](#api-analoguecontrolchannel), [ControllerMechanic](#api-controllermechanic) | Stable built-in flight/action IDs and direction mappings. |
| [ActionInputState.sample(previous, current)](#api-actioninputstate) | Separate held, pressed, and released action bitsets. |
| [ActionGroupRouting](#api-actiongrouprouting) | Resolve immutable action groups and explicit bindings for repeated control passes. |
| [InputCaptureState](#api-inputcapturestate) | Retain each source's input-capture request without another source's release cancelling it. |
| [AlternatingValueLoop](#api-alternatingvalueloop), [AlternatingValueSequence](#api-alternatingvaluesequence) | Recognize repeated value reversals with bounded timing/tolerance. |
| [gimbal.CardinalTiltController](#api-cardinaltiltcontroller) | Convert directional demand into four cardinal pulls and resolve them around a facing frame. |
| [kinetics.ServoMotionController](#api-servomotioncontroller) | Plan bounded angle/speed motion from a retained `ServoMotionConfig`, independently of a block implementation. |

<a id="api-analoguechannelmode"></a>
<details>
<summary>AnalogueChannelMode — usage and parameters</summary>

Choose a declared enum mode explicitly. MOMENTARY follows held input; DIRECT accepts continuous values; RAMP/STEP/LATCH retain their documented channel response. Save the mode with the channel rather than guessing from a current numeric value.

```java
channel.setMode(AnalogueChannelMode.MOMENTARY);
```

Calls and parameter types (`control`):

```text
MOMENTARY
RAMP
STEP
LATCH
DIRECT
```

[Source: AnalogueChannelMode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/AnalogueChannelMode.java)

</details>

<a id="api-analoguechannel"></a>
<details>
<summary>AnalogueChannel — usage and parameters</summary>

Retain one channel per owner. ID is stable, unsigned clamps to its nonnegative range, input is the requested scalar, and the long is the server tick. Tick continuously to retain response/release state; serialize through writeToTag/readFromTag.

```java
var channel = AnalogueChannel.unsigned("throttle");
channel.setMode(AnalogueChannelMode.DIRECT);
channel.setDirectValue(input);
channel.tick(gameTick);
double output = channel.getValue();
```

Calls and parameter types (`control`):

```text
AnalogueChannel(String id, boolean signed)
static AnalogueChannel unsigned(String id)
static AnalogueChannel signed(String id)
String id()
boolean isSigned()
AnalogueChannelMode getMode()
void setMode(AnalogueChannelMode mode)
double getMinValue()
void setMinValue(double minValue)
double getMaxValue()
void setMaxValue(double maxValue)
double getRiseRate()
void setRiseRate(double riseRate)
double getFallRate()
void setFallRate(double fallRate)
double getStepAmount()
void setStepAmount(double stepAmount)
double getDeadzone()
void setDeadzone(double deadzone)
double getSmoothing()
void setSmoothing(double smoothing)
int getDebounceTicks()
void setDebounceTicks(int debounceTicks)
boolean isResetToZero()
void setResetToZero(boolean resetToZero)
boolean isRepeatWhileHeld()
void setRepeatWhileHeld(boolean repeatWhileHeld)
int getRepeatIntervalTicks()
void setRepeatIntervalTicks(int repeatIntervalTicks)
boolean isPressed()
double getValue()
double getUnsignedValue()
int getRedstoneStrength()
void setDirectValue(double value)
void setValueInstant(double value)
boolean press(long gameTick)
boolean release(long gameTick)
boolean tap(long gameTick)
boolean stepBy(double amount, long gameTick)
void reset()
boolean tick(long gameTick)
Map<String, Object> describe()
CompoundTag writeToTag()
void readFromTag(CompoundTag tag)
static int toRedstone(double strength)
```

[Source: AnalogueChannel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/AnalogueChannel.java)

</details>

<a id="api-analogueaxis"></a>
<details>
<summary>AnalogueAxis — usage and parameters</summary>

The two retained channels supply negative/positive directions. Tick them through the host lifecycle and tick the combined axis for its own deadzone/smoothing. Use the signed result for direction, not raw redstone magnitude.

```java
var axis = new AnalogueAxis("yaw", leftChannel, rightChannel);
axis.tick();
double signed = axis.getSignedValue();
```

Calls and parameter types (`control`):

```text
AnalogueAxis(String id, AnalogueChannel negativeChannel, AnalogueChannel positiveChannel)
String id()
AnalogueChannel negativeChannel()
AnalogueChannel positiveChannel()
double getDeadzone()
void setDeadzone(double deadzone)
double getSmoothing()
void setSmoothing(double smoothing)
boolean tick()
double getSignedValue()
double getPositiveValue()
double getNegativeValue()
int getPositiveRedstone()
int getNegativeRedstone()
Map<String, Object> describe()
CompoundTag writeToTag()
void readFromTag(CompoundTag tag)
```

[Source: AnalogueAxis.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/AnalogueAxis.java)

</details>

<a id="api-analoguecontrolchannel"></a>
<details>
<summary>AnalogueControlChannel — usage and parameters</summary>

Use these stable IDs/default modes when building built-in flight bindings. Read isPositiveAxis for direction and translationKey for presentation; translated labels are not serialized binding identities.

```java
String id = AnalogueControlChannel.PITCH_UP.id();
String axis = AnalogueControlChannel.PITCH_UP.axisId();
```

Calls and parameter types (`control`):

```text
PITCH_UP
PITCH_DOWN
ROLL_LEFT
ROLL_RIGHT
YAW_LEFT
YAW_RIGHT
THROTTLE_UP
THROTTLE_DOWN
STABILIZE
STRAFE_LEFT
STRAFE_RIGHT
LIFT_UP
LIFT_DOWN
String id()
String axisId()
boolean isPositiveAxis()
String translationKey()
AnalogueChannelMode defaultMode()
static AnalogueControlChannel byId(String id)
```

[Source: AnalogueControlChannel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/AnalogueControlChannel.java)

</details>

<a id="api-controllermechanic"></a>
<details>
<summary>ControllerMechanic — usage and parameters</summary>

The ID selects a supported flight/custom mechanic. Handle unknown saved values explicitly and use id()/translationKey() for stable storage/readable labels.

```java
ControllerMechanic mechanic = ControllerMechanic.byId(savedId);
if (mechanic == null) return;
```

Calls and parameter types (`control`):

```text
PITCH
ROLL
YAW
THROTTLE
STRAFE
LIFT
CUSTOM
String id()
String translationKey()
static @Nullable ControllerMechanic byId(String id)
```

[Source: ControllerMechanic.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControllerMechanic.java)

</details>

<a id="api-actioninputstate"></a>
<details>
<summary>ActionInputState — usage and parameters</summary>

The previous/current integers are held-action bitsets; `action` is a bit mask such as `1 << actionIndex`. Keep currentBits as next tick’s previous sample so a held action does not become a new press every tick.

```java
var input = ActionInputState.sample(previousBits, currentBits);
if (input.wasPressed(action)) trigger.run();
```

Calls and parameter types (`control`):

```text
record ActionInputState(int held, int pressed, int released)
static ActionInputState sample(int previous, int current)
boolean isHeld(int action)
boolean wasPressed(int action)
boolean wasReleased(int action)
public static final ActionInputState EMPTY
```

[Source: ActionInputState.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ActionInputState.java)

</details>

<a id="api-actiongrouprouting"></a>
<details>
<summary>ActionGroupRouting — usage and parameters</summary>

Groups contain stable IDs and units; bindings map the host action/group identifiers. Retain the immutable routing while mapping is unchanged. Explicit-action helpers distinguish a deliberate binding from an implicit default action.

```java
var routing = new ActionGroupRouting<Actuator>(groups, bindings);
Set<Actuator> active = routing.unitsForActions(requestedActions);
```

Calls and parameter types (`control`):

```text
ActionGroupRouting(Collection<Group<T>> values, Map<String, String> bindings)
Set<T> firstUnitsForAction(String action)
boolean hasGroupsFor(Collection<String> actions)
boolean hasBindings()
Set<T> unitsForActions(Collection<String> actions)
Set<T> unitsForExplicitActions(Collection<String> actions, String implicitAction)
record Group<T>(String id, List<T> units)
```

[Source: ActionGroupRouting.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ActionGroupRouting.java)

</details>

<a id="api-inputcapturestate"></a>
<details>
<summary>InputCaptureState — usage and parameters</summary>

The map carries each independent source’s capture request. Retain the state with the player/controller; remove only your source when it releases input. Use write/read for its synchronized representation.

```java
capture.replace(requestsBySource);
boolean blocked = capture.captures("jump");
```

Calls and parameter types (`control`):

```text
Map<String, String> requests()
Set<String> inputs()
boolean captures(String input)
boolean requestedBy(String source)
boolean replace(Map<String, String> val)
CompoundTag write()
boolean read(CompoundTag tag)
```

[Source: InputCaptureState.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/InputCaptureState.java)

</details>

<a id="api-alternatingvalueloop"></a>
<details>
<summary>AlternatingValueLoop — usage and parameters</summary>

Retain per observed control. Constructor arguments require four reversals, allow numeric tolerance, and tolerate tick timing variation. Clear on source/sequence changes; observe actual accepted values, not every render interpolation.

```java
var loop = new AlternatingValueLoop(4, 0.01, 2);
boolean matched = loop.observe(gameTick, value);
```

Calls and parameter types (`control`):

```text
AlternatingValueLoop(int requiredReversals)
AlternatingValueLoop(int requiredReversals, double valueTolerance, long timingTolerance)
boolean observe(long tick, double value)
void clear()
```

[Source: AlternatingValueLoop.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/AlternatingValueLoop.java)

</details>

<a id="api-alternatingvaluesequence"></a>
<details>
<summary>AlternatingValueSequence — usage and parameters</summary>

The fields identify independent written controls, low/high are endpoints, period is ticks, and reversals bounds completion. Values maps fields to actual scalar readings; retain/clear the sequence with that test’s owner.

```java
var sequence = new AlternatingValueSequence(Set.of("left", "right"), 0, 1, 20, 4);
boolean matched = sequence.observe(gameTick, values);
```

Calls and parameter types (`control`):

```text
AlternatingValueSequence(Set<String> fields, double low, double high, long period, int reversals)
boolean observe(long tick, Map<String, Double> values)
boolean complete(long tick)
void clear()
```

[Source: AlternatingValueSequence.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/AlternatingValueSequence.java)

</details>

<a id="api-cardinaltiltcontroller"></a>
<details>
<summary>CardinalTiltController — usage and parameters</summary>

Direction and facing use the actuator’s local frame. Bias/deadzone share its normalized control scale. The Builder can combine several cardinal pulls before resolution.

```java
var pulls = CardinalTiltController.fromDirection(localDirection);
Vec3 demand = CardinalTiltController.resolve(facing, pulls, neutralBias, deadzone);
```

Calls and parameter types (`gimbal`):

```text
static Builder builder()
static CardinalPulls fromDirection(Vec3 direction)
static double positiveComponent(Direction side, Vec3 direction)
static double normalizeMagnitude(double value, double maxValue)
static Vec3 resolve(Direction facing, CardinalPulls pulls, double neutralBias, double deadzone)
record CardinalPulls(double north, double south, double east, double west)
Builder.Builder add(Direction side, double amount)
Builder.Builder add(CardinalPulls pulls)
Builder.CardinalPulls build()
```

[Source: CardinalTiltController.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/gimbal/CardinalTiltController.java)

</details>

<a id="api-servomotioncontroller"></a>
<details>
<summary>ServoMotionController — usage and parameters</summary>

Construct once with ServoMotionConfig(maxRpm, rpmPerDegreeError, degreesPerTickPerRpm, angleTolerance). Target/angle are degrees and output speed is RPM. Tick at its intended cadence; stop/snapTo handles release or discontinuous reset.

```java
servo.update(targetDegrees);
float angle = servo.getCurrentAngle();
float rpm = servo.getGeneratedSpeed();
```

Calls and parameter types (`kinetics`):

```text
ServoMotionController(ServoMotionConfig config)
static double resolveAngleLimit(double configured, double defaultLimit)
float getCurrentAngle()
float getGeneratedSpeed()
boolean isMoving()
void snapTo(float targetAngle)
void stop()
void applySyncedState(float angle, float speed)
void update(float targetAngle)
record ServoMotionConfig(float maxRpm, float rpmPerDegreeError, float degreesPerTickPerRpm, float angleTolerance)
```

[Source: ServoMotionController.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/kinetics/ServoMotionController.java)

</details>

For gamepads/joysticks, `client.control.HardwareControllers.connected/snapshot` samples on the client thread. `control.hardware.HardwareControllerState` is the detached axis/button value. `HardwareControllerBindings` maps stable `hardware:` bindings, per-device selectors, deadzones, and conventional flight channels; `HardwareControllerSnapshot` encodes the bounded shared snapshot.

`client.input.ClientActionKey` supplies configurable action mappings and transition sampling. Register its mapping through the normal client key-registration callback. `ClientInputHandlers.register(id, handler)` routes captured keyboard/mouse/scroll input; return handled only for the source currently owning that input. `ClientBlockInteractions.registerAttack` gives a projected control first refusal on a screen attack.

These client sources send input to a server-owned control session. They do not bypass the server's controller/target permission checks.

## Redstone and Control Ownership

Use a stable source ID for each independent controller output:

```java
BlockSignalOverrides.setBlockSignal(level, scope, targetPos, sourceId, 12);
```

The strength is redstone 0 through 15. `setSignal` targets an optional face/property and `setPlaneSignal` targets one linker plane face. The source ID lets one controller release its own contribution without clearing another controller's signal.

Release the source when the control ends:

```java
BlockSignalOverrides.clearSource(level, sourceId);
ControllerLinkerPlanes.clearSource(level, sourceId);
```

`BlockRedstoneSignals` reads physical source/neighbour/face signals separately from controller overrides. Register a reader for your block entity when its physical source has a custom representation. Return null for unrelated targets so the remaining readers/normal physical query can handle them.

`ControlOwnerReceiver` publishes/releases the readable name of the controller commanding a channel. `ControllerBindingOwner` distinguishes user bindings from graph-owned bindings. `IDirectControlReceiver.applyExclusiveDirectControllerSignal` lets a receiver clear the inactive side when paired outputs are mutually exclusive.

`ControlDataWriteEvent` reports a completed server write with source, target, operation ID, revision, accepted values, and interaction origin. It is an observation after the operation; target-specific validation still belongs to the write path.

## Controller, Display, and Linker Hosts

Implement these library contracts when adding your own compatible host. They let the rest of the library use it without importing your block entity class.

| Contract | Supply |
| --- | --- |
| [ControlComputer](#api-controlcomputer) | Authored/presentation graph, live input/output values and revisions, player interactions, camera resolution, display updates, and portable outputs. |
| [ControlDisplay](#api-controldisplay) | Network root, mode/frame, surface dimensions, validated input, and controller attachment/release callbacks. |
| [ControllerLinkerPlane](#api-controllerlinkerplane) | Per-face mode/input/output, source-specific signal ownership, and face removal. |
| [ControllerLinker](#api-controllerlinker), [ControllerLinkerSurface](#api-controllerlinkersurface) | Marker contracts for compatible linker items and plane blocks. |
| [ControlModuleMount](#api-controlmodulemount), [ComputerMountSurface](#api-computermountsurface) | Supported mounting face/stack geometry. |
| [ControlModuleCarrier](#api-controlmodulecarrier), [ControlModuleIdentity](#api-controlmoduleidentity) | Embedded module presence and placer identity. |
| [ControlComputerMount](#api-controlcomputermount) | Identify controller blocks supported by embedded placement. |

<a id="api-controlcomputer"></a>
<details>
<summary>ControlComputer — usage and parameters</summary>

The existing compatible host implements this interface. Read its graph/presentation and live-value revision on the owner thread; dispatch interactions through controlInteraction with the authenticated player. Do not mutate borrowed tags to bypass its editor.

```java
CompoundTag graph = computer.controlGraph();
CompoundTag value = computer.controlInput(nodeId, portId);
```

Calls and parameter types (`control`):

```text
public interface ControlComputer extends ComputeClusterStats.Source
default Map<String, Object> computeClusterStatistics()
default BlockEntity controlBlockEntity()
BlockPos getBlockPos()
Level getLevel()
boolean isRemoved()
boolean isMountedOnShipControlModule()
String getShipName()
net.minecraft.world.level.block.state.BlockState getEmbeddedBlockState()
int getActiveGraphRevision()
boolean displaysShipInitializationProgress()
int getShipInitializationProgressPercent()
String getShipInitializationProgressStatus()
Map<String, Long> getAccDisplayExecutionPulsesSnapshot()
Map<UUID, String> getGogglesTrackerPairLabels()
boolean unregisterGogglesTrackerPair(UUID pairId)
boolean handleHudButtonInteraction(ServerPlayer player, String nodeId, String interactionId)
boolean handleHudToggleInteraction(ServerPlayer player, String nodeId, String interactionId)
CompoundTag controlGraph()
ListTag controlPresentationNodes()
Map<String, CompoundTag> controlInputs()
Map<String, CompoundTag> controlOutputs()
long controlValueRevision()
ValueChangeJournal.Changes<String> controlInputChanges(long revision)
ValueChangeJournal.Changes<String> controlOutputChanges(long revision)
CompoundTag controlInput(String nodeId, String port)
CompoundTag controlShipValue(String port)
CompoundTag controlShippingData()
boolean controlInteraction(ServerPlayer player, String nodeId, String interactionId, CompoundTag val)
ViewReference controlCamera(CompoundTag node, CompoundTag element, Function<String, CompoundTag> values)
void controlDisplaysDirty()
default String wirelessIdentity()
default ListTag portableDisplayOutputs()
default CompoundTag portableDisplayFrame(String nodeId, int width, int height)
default CompoundTag portableDisplayControl(String nodeId, double x, double y)
default boolean portableDisplayText(ServerPlayer player, String nodeId, double x, double y, String text)
default boolean portableDisplayInput(ServerPlayer player, String nodeId, String action, double x, double y, int value)
```

[Source: ControlComputer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlComputer.java)

</details>

<a id="api-controldisplay"></a>
<details>
<summary>ControlDisplay — usage and parameters</summary>

A physical tile can share another display as its network root. Use root dimensions/mode/frame consistently and releaseController when detaching a sender. Input follows interact/submitPreviewInput with the actual player and validated hit.

```java
ControlDisplay root = display.networkRoot();
CompoundTag frame = root.displayFrame();
```

Calls and parameter types (`control`):

```text
public interface ControlDisplay
net.minecraft.core.BlockPos getBlockPos()
net.minecraft.world.level.Level getLevel()
net.minecraft.world.level.block.state.BlockState getBlockState()
default BlockEntity displayBlockEntity()
ControlDisplay networkRoot()
String displayMode()
void setDisplayMode(String mode)
net.minecraft.nbt.CompoundTag displayFrame()
default int networkWidth()
default int networkHeight()
default int surfacePixelWidth()
default int surfacePixelHeight()
default int contentPixelHeight()
default net.minecraft.nbt.CompoundTag previewFrame()
default boolean submitPreviewInput(net.minecraft.server.level.ServerPlayer player, String action, double x, double y, int val)
boolean interact(net.minecraft.world.entity.player.Player player, net.minecraft.world.phys.BlockHitResult hit, int mouseButton)
boolean isRemoved()
void receiveControllerChanges(ControlComputer sender)
void releaseController(ControlComputer sender)
void invalidateControllerGraph(ControlComputer sender)
```

[Source: ControlDisplay.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlDisplay.java)

</details>

<a id="api-controllerlinkerplane"></a>
<details>
<summary>ControllerLinkerPlane — usage and parameters</summary>

The Direction chooses a real plane face, sourceId identifies this controller’s contribution, and strength is 0–15. Register the live plane through ControllerLinkerPlanes; clear your own source on control release.

```java
plane.setOutputSignal(face, sourceId, 12);
int shown = plane.getOutputSignal(face);
plane.clearSource(sourceId);
```

Calls and parameter types (`control`):

```text
public interface ControllerLinkerPlane
default net.minecraft.world.level.block.entity.BlockEntity planeBlockEntity()
String planeMode(Direction face)
void setPlaneMode(Direction face, String mode)
boolean hasPlane(Direction face)
void removePlane(Direction face)
boolean clearSource(String sourceId)
void tick()
void setOutputSignal(Direction face, String sourceId, int strength)
int getOutputSignal(Direction face)
int sampleInputSignal(Direction face)
```

[Source: ControllerLinkerPlane.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControllerLinkerPlane.java)

</details>

<a id="api-controllerlinker"></a>
<details>
<summary>ControllerLinker — usage and parameters</summary>

This is a marker interface: add it to your existing compatible linker item class. It declares identity only; the actual target selection, persistence, and server interaction remain your item’s supported host flow.

```java
boolean linker = held.getItem() instanceof ControllerLinker;
```

Calls and parameter types (`control`):

```text
public interface ControllerLinker
```

[Source: ControllerLinker.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControllerLinker.java)

</details>

<a id="api-controllerlinkersurface"></a>
<details>
<summary>ControllerLinkerSurface — usage and parameters</summary>

Add the marker to the existing compatible plane block. The corresponding block entity implements ControllerLinkerPlane for real per-face signals. The marker alone does not create that state.

```java
boolean planeBlock = state.getBlock() instanceof ControllerLinkerSurface;
```

Calls and parameter types (`control`):

```text
public interface ControllerLinkerSurface
```

[Source: ControllerLinkerSurface.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControllerLinkerSurface.java)

</details>

<a id="api-controlmodulemount"></a>
<details>
<summary>ControlModuleMount — usage and parameters</summary>

Implement in your existing mount with its actual property. The face describes the controller attachment; supportsComputer also receives the computer normal and direction toward the module to validate placement.

```java
@Override public Direction controlFace(BlockState state) {
    return state.getValue(BlockStateProperties.FACING);
}
```

Calls and parameter types (`control`):

```text
public interface ControlModuleMount
Direction controlFace(BlockState state)
default boolean supportsComputer(BlockState state, Direction computerNormal, Direction towardModule)
```

[Source: ControlModuleMount.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlModuleMount.java)

</details>

<a id="api-computermountsurface"></a>
<details>
<summary>ComputerMountSurface — usage and parameters</summary>

These methods belong to an existing compatible surface. Height follows the contract’s mounting geometry; choose it from the real state. The optional preservation/stack booleans describe actual supported embedded-module behaviour.

```java
@Override public Direction computerFace(BlockState state) { return Direction.UP; }
@Override public int computerMountHeight(BlockState state) { return mountHeight; }
```

Calls and parameter types (`control`):

```text
public interface ComputerMountSurface
Direction computerFace(BlockState state)
int computerMountHeight(BlockState state)
default boolean preservesControlModule(BlockState state)
default boolean connectsComputerStack(BlockState state)
```

[Source: ComputerMountSurface.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputerMountSurface.java)

</details>

<a id="api-controlmodulecarrier"></a>
<details>
<summary>ControlModuleCarrier — usage and parameters</summary>

A containing host supplies actual module presence and its saved placer, which may be null. Preserve that identity through transfers instead of assigning the player currently looking at the block.

```java
if (carrier.hasControlModule()) {
    UUID placer = carrier.controlModulePlacerId();
}
```

Calls and parameter types (`control`):

```text
public interface ControlModuleCarrier
boolean hasControlModule()
@Nullable UUID controlModulePlacerId()
```

[Source: ControlModuleCarrier.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlModuleCarrier.java)

</details>

<a id="api-controlmoduleidentity"></a>
<details>
<summary>ControlModuleIdentity — usage and parameters</summary>

Set only during the authorized creation/restore/ownership flow. Persist the same UUID with the module and preserve null for genuinely unknown legacy ownership; a client-provided UUID is not authenticated.

```java
identity.setPlacerId(player.getUUID());
UUID savedOwner = identity.placerId();
```

Calls and parameter types (`control`):

```text
public interface ControlModuleIdentity
@Nullable UUID placerId()
void setPlacerId(@Nullable UUID id)
```

[Source: ControlModuleIdentity.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlModuleIdentity.java)

</details>

<a id="api-controlcomputermount"></a>
<details>
<summary>ControlComputerMount — usage and parameters</summary>

Add this marker to an existing controller block supported by embedded placement. It does not define a generic block constructor or automatically implement ControlComputer on the block entity.

```java
boolean compatible = block instanceof ControlComputerMount;
```

Calls and parameter types (`control`):

```text
public interface ControlComputerMount
```

[Source: ControlComputerMount.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlComputerMount.java)

</details>

Register a live computer after loading and unregister it on removal:

```java
ControlComputers.register(computer);
```

Use `ControlComputers.displaysChanged(level)` when display topology changes. A linker plane has the corresponding `ControllerLinkerPlanes.register/unregister` lifecycle. These are live-object registries; common-setup registration is for types, not loaded instances.

`ControlRuntimeView` projects a `ControlComputer` into a caller's node/value types using supplied decoders. Its maps are borrowed live views; use their revision/change journals on the owner thread, or make a detached snapshot before background work.

`ControllerDirectTargetReference` retains target identity/type/group/label, optional scope/position, and face. `withLocation` follows a moved target and `withFace` keeps sided targets distinct. Serialize with `toTag/fromTag`; handle an invalid/absent reference rather than falling back to an unrelated block.

## Data Schema Updates and Block Properties

`BlockEntityDataProvider.graphWritableOptions` supplies explicit choices. Group methods expose labelled port groups and `graphWritableInputConditions` restricts writes by selector mode without deleting saved settings. Return `isGraphDataSchemaReady` false while a definitive schema cannot yet be sampled; update `graphDataSchemaRevision` when it changes.

For an adapter, use `schemaRevision(target)` for the same purpose. `isSupplemental` keeps existing direct controls available while adding settings. `BlockEntityDataPortGroups` combines grouped schemas without flattening independent targets into ambiguous names.

Notify data observers after the normal setter changes a live value:

```java
BlockEntityDataChanges.changed(machine);
```

The owning graph/display can compare `revision(machine)` rather than poll every field. Keep the call on the owning thread and retain the normal save/sync behaviour too.

`BlockStateDataAccess` exposes block-state properties under `state_` ports. Explicitly permit a property for writes during setup:

```java
BlockStateDataAccess.registerWritableProperty(block, "powered");
```

`block` is the registered block and `powered` must be an actual property it supports. `data/options/read` describe it; `write` applies a validated value to the loaded target, using `BlockStateControlReceiver` when the block entity needs to own its state transition.

`BlockEntityDataAccessPolicy` identifies item-content mutations which should stay in real inventory APIs. `ConnectedBlockEntityProvider` exposes a mechanism's linked physical components. `LoadedBlockAccess`, `LoadedTerrainAccess`, and `BlockEntityLookupApi` support loaded target observations; they do not authorize a mutation or force a missing chunk into existence.

## Compute Pools and Thermal State

`UpgradeModuleConnections` resolves modules from supported physical stacks and explicit links. `modules`, `clusters`, and `groups` represent the same physical topology at different levels. `ComputeResources.hardware` collects installed hardware and `volumes` resolves the corresponding persistent media.

Publish one live consumer's demand into the shared pool:

```java
ComputeResourcePool.publish(server, controller, modules, demand, builtIn);
ComputeExecution.record(server, controller, executedCpuNanos);
```

`controller` is its stable owner identity. `demand` and `builtIn` are `ComputeBudget.Resources`, while `executedCpuNanos` is the work actually executed this tick. Remove that consumer when it stops. A blocked controller may retain a reservation, but its thermal bill must not pretend that reserved CPU time was executed.

| Compute API | Use |
| --- | --- |
| [ComputeBudget.Requirements](#api-computebudget.requirements), [RequirementsOverride](#api-computebudget.requirementsoverride) | Decide which CPU/RAM/storage checks the host actually enables. |
| [ComputeBudget.Report](#api-computebudget.report) | Test `cpuAllows`, `ramAllows`, and `storageAllows`; expose consistent limits and usage to the player. |
| [ComputeWorkload](#api-computeworkload) | Combine live editor/draft demand without counting several views of the same controller twice. |
| [ComputeClusterStats](#api-computeclusterstats), [ComputeMonitorSnapshot](#api-computemonitorsnapshot), [ComputeClusterMonitor](#api-computeclustermonitor) | Publish installed hardware, pooled workload, and a common monitor presentation. |
| [ComputeMedia](#api-computemedia), [ComputeMediaUsage](#api-computemediausage), [ComputeVolumeCache](#api-computevolumecache) | Retain disk identity, reservations, and usage across connected module changes. |
| [ComputeMediaIndicators](#api-computemediaindicators), [ComputeMonitorLayout](#api-computemonitorlayout) | Map usage/status into module indicators and monitor geometry. |
| [ComputeBudgetAdvice](#api-computebudgetadvice), [ComputeLimitWarnings](#api-computelimitwarnings) | Explain the host's actual admission failure/limit. |
| [ComputeThermalState](#api-computethermalstate) | Persist energy, coolant, temperature, shutdown, and overclock state on the physical owner. |
| [ComputeOverclocking.Source](#api-computeoverclocking.source) | Supply the module's thermal state/settings and change callbacks to the shared overclock calculation. |
| [ComputeCooling](#api-computecooling), [ComputeCoolantFlow](#api-computecoolantflow) | Sample delivered cooling/flow against loaded physical topology. |
| [ComputeOverclockDemand](#api-computeoverclockdemand), [ComputePowerDemand](#api-computepowerdemand) | Convert shared executed demand into overclock/power costs once per physical cluster. |

<a id="api-computebudget"></a>
<details>
<summary>ComputeBudget — usage and parameters</summary>

Hardware is the collected physical ComputeResources.Hardware list. Counts are authored node/wire totals and reservation is long bytes. Use Report’s cpuAllows/ramAllows/storageAllows under the host’s enabled Requirements before accepting work/saves.

```java
var capacity = ComputeBudget.BUILT_IN.plus(ComputeBudget.capacity(hardware));
long ram = ComputeBudget.ramBytes(nodeCount, wireCount, reservedBytes);
```

Calls and parameter types (`control`):

```text
static Requirements requirements(Object device, Requirements configured)
static long cpuNanos(long mhz, int cores)
static long scriptLoad(long nanos)
static long ramBytes(int nodes, int wires, long reserved)
static long storageBytes(int nodes)
static Resources capacity(List<ComputeResources.Hardware> hardware)
public static final long KIB
public static final long MIB
public static final int BASELINE_CPU_MHZ
public static final long BASELINE_CPU_NANOS
public static final double SCRIPT_LOAD_WEIGHT
public static final long NODE_RAM_BYTES
public static final long WIRE_RAM_BYTES
public static final long NODE_STORAGE_BYTES
public static final Resources BUILT_IN
RequirementsOverride.Requirements computeRequirements(Requirements configured)
record Resources(long cpuNanos, long ramBytes, long ssdBytes)
record Requirements(boolean cpu, boolean ram, boolean ssd)
record Report(Requirements required, long cpuCapacity, long cpuLoad, long ramCapacity, long ramReserved, long ssdCapacity, long ssdUsed, long cpuBaseCapacity, long ramBaseCapacity)
record Line(String label, String value, boolean exceeded)
```

[Source: ComputeBudget.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeBudget.java)

</details>

<a id="api-computeworkload"></a>
<details>
<summary>ComputeWorkload — usage and parameters</summary>

Retain per controller; owner identifies one editor/draft consumer and tick makes demand current. Sample counts authored resources and executed/estimated CPU according to host policy. Remove a view when it closes so stale demand stops contributing.

```java
workload.publish(viewOwner, gameTick,
        new ComputeWorkload.Sample(nodes, wires, storageNodes, cpuNanos));
```

Calls and parameter types (`control`):

```text
void publish(Object owner, long tick, Sample sample)
void remove(Object owner)
void clear()
Sample combined(long tick, Sample applied)
record Sample(int nodes, int wires, int storageNodes, long cpuNanos)
```

[Source: ComputeWorkload.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeWorkload.java)

</details>

<a id="api-computeclusterstats"></a>
<details>
<summary>ComputeClusterStats — usage and parameters</summary>

Modules are the actual connected UpgradeModule instances. The returned map is the common installed/pool/media view used by compatible displays and scripts; do not add another count for each viewer of the same physical cluster.

```java
var statistics = ComputeClusterStats.describe(server, modules);
```

Calls and parameter types (`control`):

```text
static boolean node(String type)
static boolean available(List<UpgradeModuleConnections.Cluster> groups, Collection<ControllerDiscoveryNode> configured)
static Map<String, Object> capture(MinecraftServer server, List<UpgradeModuleConnections.Cluster> groups)
static Map<String, Object> describe(MinecraftServer server, List<UpgradeModule> modules)
static Map<String, Object> report(int modules, List<ComputeResources.Hardware> hardware, Map<String, Object> upgrades, ComputeResourcePool.Usage usage, ComputeMediaUsage.Totals files)
static List<ControllerDiscoveryNode> targets(List<UpgradeModuleConnections.Cluster> groups)
static Map<String, Object> selected(Map<String, Object> statistics, GraphValue target)
static ComputeMonitorSnapshot monitor(Map<String, Object> cluster)
static Map<String, Object> map(Object value)
static long number(Object value)
public static final String DISPLAY_NODE
public static final String STATS_NODE
public static final GraphServiceKey<Source> SERVICE
Source.Map<String, Object> computeClusterStatistics()
```

[Source: ComputeClusterStats.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeClusterStats.java)

</details>

<a id="api-computemonitorsnapshot"></a>
<details>
<summary>ComputeMonitorSnapshot — usage and parameters</summary>

Capture against the actual connected module collection on the server thread. Send/use the detached snapshot for rendering; client painting must not charge power or advance thermal state.

```java
var snapshot = ComputeMonitorSnapshot.operating(server, modules);
```

Calls and parameter types (`control`):

```text
record ComputeMonitorSnapshot(boolean active, int modules, List<Metric> metrics)
static ComputeMonitorSnapshot of(int modules, List<ComputeResources.Hardware> hardware, ComputeBudget.Resources demand, long ssdFiles, long diskFiles)
static ComputeMonitorSnapshot operating(net.minecraft.server.MinecraftServer server, java.util.Collection<? extends UpgradeModule> modules)
static ComputeMonitorSnapshot thermal(java.util.Collection<? extends UpgradeModule> modules)
CompoundTag toTag()
static ComputeMonitorSnapshot fromTag(CompoundTag tag)
public static final String TAG
public static final ComputeMonitorSnapshot NONE
Resource: CPU, RAM, SSD, DISK, TEMPERATURE, OVERCLOCK, RAM_OVERCLOCK
record Metric(Resource resource, long used, long capacity, long effectiveCapacity)
```

[Source: ComputeMonitorSnapshot.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeMonitorSnapshot.java)

</details>

<a id="api-computeclustermonitor"></a>
<details>
<summary>ComputeClusterMonitor — usage and parameters</summary>

Source implements the nested monitor Source contract on the live owner. Track through its loaded lifecycle; its observations must use real physical modules and declared display exposure. The rendering consumer uses snapshots rather than driving the source.

```java
ComputeClusterMonitor.track(source);
```

Calls and parameter types (`control`):

```text
static synchronized void track(Source source)
static boolean exposed(BlockEntity entity)
static boolean exposed(BlockGetter level, BlockPos pos, BlockState state, java.util.function.Predicate<BlockPos> loaded)
Source.boolean computeMonitorEnabled()
Source.ComputeMonitorSnapshot computeMonitorSnapshot()
Source.void updateComputeMonitor(ComputeMonitorSnapshot snapshot)
```

[Source: ComputeClusterMonitor.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeClusterMonitor.java)

</details>

<a id="api-computemedia"></a>
<details>
<summary>ComputeMedia — usage and parameters</summary>

Stack is the actual installed item. The registered provider resolves its persistent medium identity/storage and capacity; handle IOException. Provider registration is for supported owned media types, not a second writable copy of an existing disk.

```java
if (ComputeMedia.accepts(stack)) {
    var medium = ComputeMedia.open(server, stack);
}
```

Calls and parameter types (`control`):

```text
static void register(ResourceLocation id, Provider provider)
static boolean accepts(ItemStack stack)
static Medium open(MinecraftServer server, ItemStack stack) throws IOException
record Medium(ScriptFileStorage storage, long capacity)
Provider.boolean accepts(ItemStack stack)
Provider.Medium open(MinecraftServer server, ItemStack stack) throws IOException
```

[Source: ComputeMedia.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeMedia.java)

</details>

<a id="api-computemediausage"></a>
<details>
<summary>ComputeMediaUsage — usage and parameters</summary>

Capture file use from the physical module collection. Internal/removable samples use their real UUID and byte capacity. Do not count one shared volume independently for each controller/viewer.

```java
var totals = ComputeMediaUsage.files(server, modules);
```

Calls and parameter types (`control`):

```text
static Totals files(MinecraftServer server, Collection<? extends UpgradeModule> modules)
static Sample internal(MinecraftServer server, UUID id, long capacity)
static Sample media(MinecraftServer server, UUID id, long capacity, boolean removable)
record Sample(long used, boolean ready)
record Totals(long ssd, long disk, boolean ready)
```

[Source: ComputeMediaUsage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeMediaUsage.java)

</details>

<a id="api-computevolumecache"></a>
<details>
<summary>ComputeVolumeCache — usage and parameters</summary>

Retain the cache with the computer. The supplier returns its current physical module list; handle IOException and invalidate after topology/media changes. A cached volume is still subject to physical-medium availability.

```java
var volumes = volumeCache.get(server, connectedModules);
```

Calls and parameter types (`control`):

```text
List<ComputeResources.Volume> get(MinecraftServer server, Supplier<List<UpgradeModule>> connected) throws IOException
void invalidate()
```

[Source: ComputeVolumeCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeVolumeCache.java)

</details>

<a id="api-computemediaindicators"></a>
<details>
<summary>ComputeMediaIndicators — usage and parameters</summary>

Track a live UpgradeModule. Used/capacity are bytes for the same physical medium; the status/colour pair provides consistent readouts. Indicator observation does not reserve or consume more disk space.

```java
ComputeMediaIndicators.track(module);
int color = ComputeMediaIndicators.color(ComputeMediaIndicators.status(used, capacity));
```

Calls and parameter types (`control`):

```text
static synchronized void track(UpgradeModule module)
static int status(long used, long capacity)
static int color(int status)
static void refresh(UpgradeModule module)
```

[Source: ComputeMediaIndicators.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeMediaIndicators.java)

</details>

<a id="api-computemonitorlayout"></a>
<details>
<summary>ComputeMonitorLayout — usage and parameters</summary>

Columns describes the monitor arrangement and count is the number of displayed metrics. Use returned gauge bounds for rendering, and width(columns) to size the same panel.

```java
var gauges = ComputeMonitorLayout.gauges(columns, metricCount);
```

Calls and parameter types (`control`):

```text
static int width(int columns)
static int usageColor(double amount)
static List<Gauge> gauges(int columns, int count)
static List<Gauge> gauges(int columns, int count, int canvasWidth, int canvasHeight)
public static final int PIXELS_PER_BLOCK
public static final int BORDER
public static final int HEIGHT
record Bar(double x, double y, double width, double height)
record Gauge(Bar bar, double labelX, double labelY, double labelWidth, boolean vertical)
```

[Source: ComputeMonitorLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeMonitorLayout.java)

</details>

<a id="api-computebudgetadvice"></a>
<details>
<summary>ComputeBudgetAdvice — usage and parameters</summary>

Report is the actual host budget and options are available hardware upgrades. Counts describe the proposed graph. Show the resulting shortage advice rather than recommending disabled or unsupported resources.

```java
var advice = ComputeBudgetAdvice.shortages(report, nodes, wires, upgradeOptions);
```

Calls and parameter types (`control`):

```text
static List<Shortage> shortages(ComputeBudget.Report report, int nodes, int wires, Collection<Option> options)
static boolean exhausted(ComputeBudget.Report report, int nodes, int wires)
record Option(String id, ComputeUpgradeItem.Kind kind, int tier, long capacity, int cores)
record Suggestion(Option upgrade, long count)
record Shortage(ComputeUpgradeItem.Kind kind, long used, long capacity, List<Suggestion> alternatives)
```

[Source: ComputeBudgetAdvice.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeBudgetAdvice.java)

</details>

<a id="api-computelimitwarnings"></a>
<details>
<summary>ComputeLimitWarnings — usage and parameters</summary>

Retain warnings per live editor/host; update from its current actual report. Call ramRejected after a rejected add operation, and clear/reconcile on source changes instead of carrying another controller’s warning.

```java
warnings.update(report, nodes, wires);
List<String> messages = warnings.messages();
```

Calls and parameter types (`control`):

```text
void ramRejected(int nodes, int wires)
void update(ComputeBudget.Report report, int nodes, int wires)
List<String> messages()
public static final String RAM
public static final String SSD
public static final String CPU
```

[Source: ComputeLimitWarnings.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeLimitWarnings.java)

</details>

<a id="api-computethermalstate"></a>
<details>
<summary>ComputeThermalState — usage and parameters</summary>

Retain per physical module/cluster owner. Heat/cooling follow the shared thermal model and feCost is the actual per-tick operating demand. Persist with the registry provider and use energyInput/coolant paths rather than a separate fake buffer.

```java
thermal.tick(powered, heat, cooling, feCost);
CompoundTag saved = thermal.save(registries);
```

Calls and parameter types (`control`):

```text
static double cpuHeatMultiplier(double temperature, double warmup, double sustained)
static double cpuHeatMultiplier(double temperature, double warmup, double sustained, double start, double end)
EnergyStorage energy()
net.neoforged.neoforge.energy.IEnergyStorage energyInput()
FluidTank coolant()
FluidTank coolantOutlet()
int coolantStored()
int processCoolant()
double temperature()
boolean shutdown()
boolean overclocked()
int energyPerTick()
void tick(boolean powered, double heat, double cooling, int fe)
void tick(boolean powered, double heat, double cooling, int fe, double thermalMass)
void synchronize(double temperature, boolean shutdown)
CompoundTag save(net.minecraft.core.HolderLookup.Provider registries)
void load(CompoundTag tag, net.minecraft.core.HolderLookup.Provider registries)
static double heatForCpuLoad(double loadRatio, double fullLoadHeat, double exponent)
static int temperatureEnergyCost(double temperature, int feAtSeething, double seethingTemperature)
static int energyCost(long loadNanos, int energyPerQuantum, double quantumMicros, double temperature, int feAtSeething, double seethingTemperature)
static int energyCost(long loadNanos, int energyPerQuantum, double quantumMicros)
public static final double AMBIENT
public static final double SHUTDOWN
public static final double RESTART
```

[Source: ComputeThermalState.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeThermalState.java)

</details>

<a id="api-computeoverclocking"></a>
<details>
<summary>ComputeOverclocking — usage and parameters</summary>

Source implements the nested UpgradeModule/thermal settings callbacks. Track the live physical owner and use shared module capacity/shutdown decisions. Executed work and reservations stay separate so heat/power is charged once per physical cluster.

```java
ComputeOverclocking.track(source);
var capacity = ComputeOverclocking.capacity(modules);
```

Calls and parameter types (`control`):

```text
static synchronized void track(Source source)
static ComputeBudget.Resources capacity(Collection<? extends UpgradeModule> modules)
static ComputeBudget.Resources boostedCapacity(ComputeBudget.Resources base, double multiplier)
static boolean cpuAllows(Collection<? extends UpgradeModule> modules, ComputeBudget.Report report, long load)
static long thermalLoad(long executedCpuNanos, long baseCpuNanos, double multiplier)
static boolean shutdown(Collection<? extends UpgradeModule> modules)
static Map<String, Object> telemetry(Collection<? extends UpgradeModule> modules)
static void step(ServerLevel level, List<? extends Source> modules)
Source.ComputeThermalState thermalState()
Source.Settings overclockSettings()
Source.default ComputeCooling.Settings coolingSettings()
Source.default ComputeCooling.BoilerSettings boilerSettings()
Source.default ComputeCooling.BoilerSettings boilerCoolingSettings()
Source.default int temperatureFeAtSeething()
Source.default double temperatureFeReference()
Source.default double heatExponent()
Source.default ComputeOverclockDemand.Settings demandSettings()
Source.default ComputeCooling.TransferSettings transferSettings()
Source.default ComputePowerDemand.Settings powerSettings()
Source.default int loadFeAtLimit()
Source.default void powerDemand(List<? extends Source> modules, int energyPerTick)
Source.default void synchronizePower()
Source.void thermalChanged()
Source.default void overclockTick(boolean active)
record Settings(boolean enabled, int fePerQuantum, double quantumMicros, double multiplier, double heatPerFullLoad, double passiveCooling)
```

[Source: ComputeOverclocking.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeOverclocking.java)

</details>

<a id="api-computecooling"></a>
<details>
<summary>ComputeCooling — usage and parameters</summary>

Modules implement ComputeOverclocking.Source and belong to this loaded cluster. Sample uses actual temperature and delivered physical cooling; apply returned cooling/thermal mass/flow once on the server, not once for every screen.

```java
var cooling = ComputeCooling.sample(level, modules, temperature);
```

Calls and parameter types (`control`):

```text
static double cooling(Level level, BlockPos pos, double temperature, ComputeThermalState state)
static double cooling(Level level, Collection<? extends ComputeOverclocking.Source> modules, double temperature)
static Sample sample(Level level, Collection<? extends ComputeOverclocking.Source> modules, double temperature)
static Sample sample(Level level, Collection<? extends ComputeOverclocking.Source> modules, double temperature, Settings settings, BoilerSettings boiler)
static Sample sample(Level level, Collection<? extends ComputeOverclocking.Source> modules, double temperature, Settings settings, BoilerSettings boiler, TransferSettings transfer)
static void invalidate(Level level)
static double fanConductance(double rpm)
static double fanCooling(double temperature, double rpm, TransferSettings settings)
static double waterCooling(double temperature, long milliBuckets)
static double waterCooling(double temperature, long milliBuckets, TransferSettings settings)
static double saturation(double temperature, TransferSettings settings)
static double coolingFactor(double temperature, TransferSettings settings)
static double thermalMass(int hosts, double addedMass)
static double passiveCooling(double temperature, double coefficient, TransferSettings settings)
static double tankCooling(double temperature, boolean wet, boolean steamEngine)
static double tankCooling(double temperature, boolean wet, boolean steamEngine, Settings settings, BoilerSettings boiler)
static double tankCooling(double temperature, boolean wet, boolean steamEngine, Settings settings, BoilerSettings boiler, TransferSettings transfer)
static void refreshBoiler(Level level, BlockPos pos)
static float boilerHeat(UpgradeModule module)
static float boilerHeat(double temperature)
static double boilerSignal(double temperature, BoilerSettings settings)
static float boilerHeat(double temperature, BoilerSettings settings)
static int boilerHeatLevel(double temperature, int contacts, int tankBlocks, BoilerSettings settings)
public static final double HEATED_TEMPERATURE
public static final double SEETHING_TEMPERATURE
record Settings(double fans, double water, double copper, double tanks, double boilers, double thermalMass, double thermalInterface)
record TransferSettings(double fanBase, double waterBase, double copperBase, double tankBase, double boilerBase, double interfaceBase, double saturationStart, double saturationRange, double saturationExponent, double minimumEfficiency, double ambientTemperature, double temperatureBoostLimit)
record BoilerSettings(double startTemperature, double heatedTemperature, double seethingTemperature)
record Sample(double cooling, double thermalMass, long coolantFlow, int fans, int copperBlocks, int tankBlocks, int boilerBlocks, double waterMilliBuckets)
```

[Source: ComputeCooling.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeCooling.java)

</details>

<a id="api-computecoolantflow"></a>
<details>
<summary>ComputeCoolantFlow — usage and parameters</summary>

Source is the physical ComputeOverclocking.Source and the supplier resolves current cluster members. Expose the retained IFluidHandler through the host’s actual capability face; simulated fill/drain must not charge delivered flow.

```java
var port = new ComputeCoolantFlow(source, () -> modules);
```

Calls and parameter types (`control`):

```text
ComputeCoolantFlow(ComputeOverclocking.Source owner, Supplier<? extends List<? extends ComputeOverclocking.Source>> modules)
int getTanks()
FluidStack getFluidInTank(int tank)
int getTankCapacity(int tank)
boolean isFluidValid(int tank, FluidStack stack)
int fill(FluidStack stack, FluidAction action)
FluidStack drain(FluidStack stack, FluidAction action)
FluidStack drain(int amount, FluidAction action)
```

[Source: ComputeCoolantFlow.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeCoolantFlow.java)

</details>

<a id="api-computeoverclockdemand"></a>
<details>
<summary>ComputeOverclockDemand — usage and parameters</summary>

Hardware is the physical CPU/RAM list and settings defines that host’s operating-demand model. Reuse the profile while hardware/settings are unchanged and pass actual executed load into energyCost rather than a retained reservation.

```java
var profile = ComputeOverclockDemand.profile(hardware, demandSettings);
```

Calls and parameter types (`control`):

```text
static Profile profile(List<ComputeResources.Hardware> hardware, Settings settings)
static int energyCost(long loadNanos, double temperature, ComputeOverclocking.Settings operating, int feAtSeething, double seethingTemperature, Profile profile, Settings settings)
static int energyCost(long loadNanos, long cpuCapacityNanos, double temperature, ComputeOverclocking.Settings operating, int feAtSeething, double seethingTemperature, Profile profile, Settings settings)
static double heat(long simulatedLoadNanos, long cpuCapacityNanos, int hosts, double referenceHeat, double exponent, Profile profile, Settings settings)
@Deprecated public static double heat(double cpuLoadRatio, int hosts, double fullLoadHeat, double exponent, Profile profile, Settings settings)
public static final long REFERENCE_HEAT_NANOS
record Settings(double fePerUpgrade, double heatPerCpu, double tier2Multiplier, double tier3Multiplier, double tier2HeatMultiplier, double tier3HeatMultiplier)
record Profile(double upgrades, double cpus, double cpuEfficiency, double cpuHeatEfficiency, double heatCpus)
```

[Source: ComputeOverclockDemand.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeOverclockDemand.java)

</details>

<a id="api-computepowerdemand"></a>
<details>
<summary>ComputePowerDemand — usage and parameters</summary>

Settings contains tier watt costs and the FE-per-watt convention; operatingFe is the shared existing bill. Apply total once to the real cluster buffer, and use watts only as telemetry/conversion in its matching units.

```java
double watts = ComputePowerDemand.baseWatts(hardware, settings);
int totalFe = ComputePowerDemand.energyCost(operatingFe, hardware, settings);
```

Calls and parameter types (`control`):

```text
static double baseWatts(List<ComputeResources.Hardware> hardware, Settings settings)
static int energyCost(int operatingFe, List<ComputeResources.Hardware> hardware, Settings settings)
static double watts(int energyPerTick, Settings settings)
static int loadEnergyCost(long load, long capacity, double multiplier, int feAtLimit)
record Settings(double tier1Watts, double tier2Watts, double tier3Watts, double fePerWatt)
```

[Source: ComputePowerDemand.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputePowerDemand.java)

</details>

<a id="api-computebudget.requirementsoverride"></a>
<details>
<summary>ComputeBudget.RequirementsOverride — usage and parameters</summary>

Implement this on an existing device which changes the configured admission rules. The argument contains the host’s configured CPU/RAM/SSD checks; this example preserves CPU/RAM and disables SSD checks for that device. Pass the actual device to `ComputeBudget.requirements(device, configured)` so the override is applied.

```java
@Override public ComputeBudget.Requirements computeRequirements(
        ComputeBudget.Requirements configured) {
    return new ComputeBudget.Requirements(configured.cpu(), configured.ram(), false);
}
```

Calls and parameter types (`control`):

```text
@FunctionalInterface public interface RequirementsOverride
Requirements computeRequirements(Requirements configured)
```

[Source: ComputeBudget.RequirementsOverride.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeBudget.java)

</details>

<a id="api-computebudget.requirements"></a>
<details>
<summary>ComputeBudget.Requirements — usage and parameters</summary>

Booleans enable CPU, RAM, and SSD checks respectively. Apply the host’s configured/RequirementsOverride policy, then build its budget report with those requirements. False does not remove installed hardware; it disables that admission rule.

```java
var requirements = new ComputeBudget.Requirements(true, true, false);
```

Calls and parameter types (`control`):

```text
record Requirements(boolean cpu, boolean ram, boolean ssd)
boolean any()
public static final Requirements NONE
```

[Source: ComputeBudget.Requirements.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeBudget.java)

</details>

<a id="api-computebudget.report"></a>
<details>
<summary>ComputeBudget.Report — usage and parameters</summary>

Report is the current host budget with enabled requirements, actual capacities/load/reservations, and base capacities. Counts describe the proposed graph; use the previous/proposed overload when allowing a change which reduces an already over-budget graph.

```java
if (!report.ramAllows(nodeCount, wireCount)) rejectEdit.run();
if (!report.cpuAllows()) pauseExecution.run();
if (!report.storageAllows(nodeCount)) rejectSave.run();
```

Calls and parameter types (`control`):

```text
record Report(Requirements required, long cpuCapacity, long cpuLoad, long ramCapacity, long ramReserved, long ssdCapacity, long ssdUsed, long cpuBaseCapacity, long ramBaseCapacity)
Report(Requirements required, long cpuCapacity, long cpuLoad, long ramCapacity, long ramReserved, long ssdCapacity, long ssdUsed)
Report(Requirements required, long cpuCapacity, long cpuLoad, long ramCapacity, long ramReserved, long ssdCapacity, long ssdUsed, long cpuBaseCapacity)
boolean cpuOverclocked()
boolean ramOverclocked()
boolean overclocked()
boolean usingOverclock()
boolean usingOverclock(int nodes, int wires)
long cpuLimitPercent()
long ramLimitPercent()
String cpuUsageText()
String ramUsageText(int nodes, int wires)
long ramUsed(int nodes, int wires)
long ramFree(int nodes, int wires)
boolean ramAllows(int nodes, int wires)
boolean ramAllows(int prevNodes, int prevWires, int nodes, int wires)
int nodeLimit(int nodes, int wires)
int wireLimit(int nodes, int wires)
boolean cpuAllows()
boolean cpuAllows(long load)
long storageUsed(int nodes)
boolean storageAllows(int nodes)
boolean storageAllows(int prevNodes, int nodes)
int storageNodeLimit(int nodes)
List<Line> lines(int nodes, int wires)
long cpuPercent(long load)
long ramPercent(int nodes, int wires)
long storagePercent(int nodes)
List<Line> compactLines(int nodes, int wires)
CompoundTag toTag()
static Report fromTag(CompoundTag tag)
public static final Report NONE
```

[Source: ComputeBudget.Report.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeBudget.java)

</details>

<a id="api-computeoverclocking.source"></a>
<details>
<summary>ComputeOverclocking.Source — usage and parameters</summary>

Add to the existing UpgradeModule implementation opting into overclocking. thermal is its retained physical state; also supply overclockSettings and any intended cooling/power overrides. Track the live source once and keep executed work separate from reservations.

```java
@Override public ComputeThermalState thermalState() { return thermal; }
@Override public void thermalChanged() { saveAndSync.run(); }
```

Calls and parameter types (`control`):

```text
public interface Source extends UpgradeModule
ComputeThermalState thermalState()
Settings overclockSettings()
default ComputeCooling.Settings coolingSettings()
default ComputeCooling.BoilerSettings boilerSettings()
default ComputeCooling.BoilerSettings boilerCoolingSettings()
default int temperatureFeAtSeething()
default double temperatureFeReference()
default double heatExponent()
default ComputeOverclockDemand.Settings demandSettings()
default ComputeCooling.TransferSettings transferSettings()
default ComputePowerDemand.Settings powerSettings()
default int loadFeAtLimit()
default void powerDemand(List<? extends Source> modules, int energyPerTick)
default void synchronizePower()
void thermalChanged()
default void overclockTick(boolean active)
```

[Source: ComputeOverclocking.Source.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ComputeOverclocking.java)

</details>

Persist `ComputeThermalState.save/load` with the owner's registry provider. Track a live `ComputeOverclocking.Source` through the feature's server lifecycle and use its shared capacity/shutdown telemetry. A client readout does not tick cooling or charge FE.

## Embedded Components and Portable State

`ConnectedBlockGroup` discovers your existing block family through supplied availability/membership predicates. `RectangularGroupIndex` forms loaded filled cuboids. Check completeness and invalidate your cached topology after membership changes; contents stay with their physical members.

`EmbeddedBlockEntityProvider` exposes a component stored in another block. Use the shared lookup/save path:

```java
var module = EmbeddedBlockEntities.find(host, UpgradeModule.class);
boolean saved = EmbeddedBlockEntities.save(child);
```

These are separate examples: `host` is the containing block entity, and `child` is a registered embedded block entity whose state changed. `RemovableBlockLayers` adds independent component removal while retaining the remaining host.

`EmbeddedBlockContents` retains the embedded state/material/data for an existing host. Its restore path creates the live child, while `EmbeddedBlockShapes` reads backing geometry without creating a child just to ask for a shape.

An `EmbeddedBlockEntityProvider` supplies that child/shape/offset and applies embedded state updates. Register a live child through `EmbeddedBlockEntities.register(owner, child)`, and tick the owner through the shared embedded path if the child implements `EmbeddedBlockEntities.Tickable`.

`BlockEntityContentsDrops.preserve` scopes a transfer which must retain contents. `drain/drop` operate on real inventories; `RemovableBlockLayers.removeTopLayer` returns the removed component and its contents while preserving the remaining host. `BlockLayerRemoval` shares the mining/tool pickup flow. `StoredBlock.take/restore` temporarily retains a placed block's state/data; use it only after normal access and replacement checks.

| Topology/geometry API | Use |
| --- | --- |
| [ConnectedBlockGroup.discover](#api-connectedblockgroup) | Face-connected loaded members, bounded by availability/membership predicates and a search limit. Check `complete`. |
| [RectangularGroupIndex.rebuild](#api-rectangulargroupindex) | Re-form filled cuboids after membership changes; resource contents remain on physical members. |
| [MultiblockOutlineTargets.Source](#api-multiblockoutlinetargets.source) | Supply selected members for a common outline. |
| [MultiblockPanelLayout](#api-multiblockpanellayout) | Place decorative panels and hit bounds without adding independent blocks. |
| [MultiblockScale](#api-multiblockscale) | Scale budgets per member and visual reach by linear size. |
| [BlockShapeClearance](#api-blockshapeclearance), [probe.RelativeBlockLayout](#api-relativeblocklayout) | Check bounded shape/arrangement requirements through supplied loaded-state queries. |

<a id="api-connectedblockgroup"></a>
<details>
<summary>ConnectedBlockGroup — usage and parameters</summary>

Predicates test availability and actual membership at a BlockPos; the integer bounds discovery. Return unavailable rather than loading chunks inside a predicate. Real contents remain on the physical members.

```java
var group = ConnectedBlockGroup.discover(seed, loaded, matches, 256);
if (!group.complete()) return;
```

Calls and parameter types (`multiblock`):

```text
record ConnectedBlockGroup(List<BlockPos> members, BlockPos min, BlockPos max, boolean complete)
static ConnectedBlockGroup discover(BlockPos seed, Predicate<BlockPos> available, Predicate<BlockPos> matches, int limit)
int size()
BlockPos origin()
int sizeX()
int sizeY()
int sizeZ()
```

[Source: ConnectedBlockGroup.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/multiblock/ConnectedBlockGroup.java)

</details>

<a id="api-rectangulargroupindex"></a>
<details>
<summary>RectangularGroupIndex — usage and parameters</summary>

Construct RectangularGroupIndex<K>(limit) once. memberKey resolves a loaded compatible member’s grouping key or no member; rebuild affected filled cuboids after a membership change. It retains topology, not inventories or levels.

```java
var groups = cuboids.rebuild(changedPos, memberKey);
```

Calls and parameter types (`multiblock`):

```text
RectangularGroupIndex(int limit)
Group<K> group(BlockPos pos)
List<Group<K>> rebuild(BlockPos changed, Function<BlockPos, K> lookup)
record Group<K>(K key, BlockPos origin, int sizeX, int sizeY, int sizeZ, List<BlockPos> members)
```

[Source: RectangularGroupIndex.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/multiblock/RectangularGroupIndex.java)

</details>

<a id="api-multiblockoutlinetargets"></a>
<details>
<summary>MultiblockOutlineTargets — usage and parameters</summary>

Your host can implement Source.outlineBlocks to supply the actual group. Use the same returned corners for overlay rendering and picking rather than outlining an unrelated rectangular bounding box.

```java
var members = MultiblockOutlineTargets.positions(level, selectedPos);
Vec3[] corners = MultiblockOutlineTargets.outlineCorners(members);
```

Calls and parameter types (`multiblock`):

```text
static List<BlockPos> positions(Level level, BlockPos selected)
static Vec3[] outlineCorners(Collection<BlockPos> blocks)
Source.Collection<BlockPos> outlineBlocks()
```

[Source: MultiblockOutlineTargets.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/multiblock/MultiblockOutlineTargets.java)

</details>

<a id="api-multiblockpanellayout"></a>
<details>
<summary>MultiblockPanelLayout — usage and parameters</summary>

Sizes are member counts, axis defines the multiblock orientation, and booleans select all sides/low mounting. Returned decorative panel positions/bounds do not create extra physical blocks or inventory.

```java
var panels = MultiblockPanelLayout.panels(origin, sizeX, sizeY, sizeZ,
        Direction.Axis.Y, true, false);
```

Calls and parameter types (`multiblock`):

```text
static List<Panel> panels(BlockPos origin, int sizeX, int sizeY, int sizeZ, Direction.Axis axis, boolean allSides, boolean lowMounted)
record Panel(BlockPos owner, Vec3 center, Direction facing)
```

[Source: MultiblockPanelLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/multiblock/MultiblockPanelLayout.java)

</details>

<a id="api-multiblockscale"></a>
<details>
<summary>MultiblockScale — usage and parameters</summary>

Per-member value is a resource budget and members is the physical count. Linear size scales visual reach separately from the total resource capacity; boundedTotal is the integer-safe variant.

```java
double total = MultiblockScale.total(perMember, members);
double visualScale = MultiblockScale.linearSize(members);
```

Calls and parameter types (`multiblock`):

```text
static double total(double perMember, int members)
static int boundedTotal(int perMember, int members)
static double linearSize(int members)
```

[Source: MultiblockScale.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/multiblock/MultiblockScale.java)

</details>

<a id="api-blockshapeclearance"></a>
<details>
<summary>BlockShapeClearance — usage and parameters</summary>

The shape is relative to origin and loadedShape resolves each touched block cell’s actual VoxelShape. The helper checks only occupied cells. Your callback must handle unavailable cells according to placement policy, not load neighbouring chunks.

```java
boolean clear = BlockShapeClearance.clear(origin, desiredShape, loadedShape);
```

Calls and parameter types (`blockentity`):

```text
static boolean clear(BlockPos origin, VoxelShape region, Function<BlockPos, VoxelShape> shapes)
```

[Source: BlockShapeClearance.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/blockentity/BlockShapeClearance.java)

</details>

<a id="api-relativeblocklayout"></a>
<details>
<summary>RelativeBlockLayout — usage and parameters</summary>

Requirements map relative BlockPos offsets to BlockState predicates. The resolver supplies loaded states at queried positions. Retain the immutable layout; run matching on the owning world thread.

```java
var layout = new RelativeBlockLayout(requirements);
boolean matches = layout.matches(origin, loadedState);
```

Calls and parameter types (`probe`):

```text
RelativeBlockLayout(Map<BlockPos, Predicate<BlockState>> entries)
boolean matches(BlockPos origin, Function<BlockPos, BlockState> states)
```

[Source: RelativeBlockLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/probe/RelativeBlockLayout.java)

</details>

<a id="api-multiblockoutlinetargets.source"></a>
<details>
<summary>MultiblockOutlineTargets.Source — usage and parameters</summary>

The existing host supplies its current physical member positions. Use immutable/detached positions appropriate to the query and avoid discovering/loading a new multiblock in a render callback.

```java
@Override public Collection<BlockPos> outlineBlocks() { return members; }
```

Calls and parameter types (`multiblock`):

```text
public interface Source
Collection<BlockPos> outlineBlocks()
```

[Source: MultiblockOutlineTargets.Source.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/multiblock/MultiblockOutlineTargets.java)

</details>

`SyncedBlockEntity` supplies lifecycle/read/write/packet hooks for hosts already built on the library base. `sendData` queues data-only sync; `notifyUpdate` uses the broader update path. Use `writeSafe` for portable state and preserve the base lifecycle when overriding hooks. These hooks are part of the host contract, not a requirement to replace an existing mod's base block entity.

`schematic.SchematicSnapshotProvider` supplies authoritative portable data, while `SchematicSnapshotScope` substitutes approved snapshots during one capture. `SchematicPlacementScope` marks a new copy so identity-bearing components can distinguish copying from restoring the same item. Close these scopes before returning from the synchronous operation.

## Worker Requests and Endpoints

Implement [WorkerOrchestrator](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerOrchestrator.java) to expose your existing worker manager to compatible controllers/scripts. It supplies managed status snapshots, named tasks, task/item requests, cancellation, and worker enable/disable.

Submit a task through that existing manager:

```java
WorkerFailureReason failure = orchestrator.requestWorkerTask(request);
```

`request` is a validated `WorkerTaskRequest` with a stable request identity, task/worker selection, and interrupt policy. Report the returned failure reason instead of assuming that finding an orchestrator guarantees a worker is available. `WorkerItemRequest` requests item delivery through the same manager.

| Worker state | Contract |
| --- | --- |
| [WorkerProfile](#api-workerprofile), [WorkerCarryCapacity](#api-workercarrycapacity) | Persistent worker identity/preferences and capacities per resource type. |
| [WorkerRoster](#api-workerroster) | Which station owns each worker, independent of the entity's current loading/runtime. |
| [WorkerTask](#api-workertask), [WorkerWorkOrder](#api-workerworkorder) | Persistent movement/processing intent and its routing/return-station context. |
| [WorkerTaskQueue](#api-workertaskqueue) | Current/planned/completed orders, cancellation, promotion, yielding, and serialization. |
| [WorkerTaskRequest.InterruptPolicy](#api-workertaskrequest.interruptpolicy) | Task default, interrupt, queue, or only-when-idle. |
| [WorkerStatusSnapshot](#api-workerstatussnapshot), [WorkerFailureReason](#api-workerfailurereason) | Public observation and an actionable reason when work cannot start. |
| [WorkerRoutineRetryGate](#api-workerroutineretrygate) | Defer repeated planning attempts while prerequisites are unchanged/unavailable. |

<a id="api-workerprofile"></a>
<details>
<summary>WorkerProfile — usage and parameters</summary>

UUID is the persistent worker identity; job limits accepted resource categories and boolean enables work. Keep this profile across entity unload/reload and do not regenerate its identity for each station assignment.

```java
var profile = new WorkerProfile(workerId, "Courier", WorkerProfile.Job.ITEMS, true);
CompoundTag saved = profile.toTag();
```

Calls and parameter types (`worker`):

```text
record WorkerProfile(UUID workerId, String name, Job job, boolean enabled)
CompoundTag toTag()
static WorkerProfile fromTag(CompoundTag tag)
Job: ANY, ITEMS, FLUIDS, ENERGY, FUEL
```

[Source: WorkerProfile.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerProfile.java)

</details>

<a id="api-workercarrycapacity"></a>
<details>
<summary>WorkerCarryCapacity — usage and parameters</summary>

Constructor capacities are item count, fluid millibuckets, and FE. Match the resource enum to its own units; do not add FE and fluid quantities together when checking cargo.

```java
var capacity = new WorkerCarryCapacity(64, 4000, 100_000);
long allowed = capacity.amountFor(WorkerResourceType.ITEM);
```

Calls and parameter types (`worker`):

```text
record WorkerCarryCapacity(long items, long fluids, long energy)
long amountFor(WorkerResourceType type)
```

[Source: WorkerCarryCapacity.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerCarryCapacity.java)

</details>

<a id="api-workerroster"></a>
<details>
<summary>WorkerRoster — usage and parameters</summary>

Both UUIDs are persistent identities. Persist the roster and use release with the same station when transferring ownership, so two stations do not independently drive the worker.

```java
roster.assign(workerId, stationId);
boolean owned = roster.owns(workerId, stationId);
```

Calls and parameter types (`worker`):

```text
void assign(UUID workerId, UUID stationId)
void release(UUID workerId, UUID stationId)
boolean owns(UUID workerId, UUID stationId)
UUID station(UUID workerId)
Set<UUID> workersAt(UUID stationId)
CompoundTag toTag()
void fromTag(CompoundTag tag)
```

[Source: WorkerRoster.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRoster.java)

</details>

<a id="api-workertask"></a>
<details>
<summary>WorkerTask — usage and parameters</summary>

Amounts use the resource’s units; priority is the host’s ranking and enabled controls eligibility. `complete` returns the updated immutable task, so retain it. Count actual accepted delivery, not extracted or offered cargo.

```java
var task = new WorkerTask(requestId, "Restock", resource, 64, 0, 10, true);
task = task.complete(delivered);
```

Calls and parameter types (`worker`):

```text
record WorkerTask( UUID id, String name, WorkerResourceKey resource, long requestedAmount, long completedAmount, int priority, boolean enabled )
long remainingAmount()
boolean pending()
WorkerTask complete(long amount)
CompoundTag toTag()
static WorkerTask fromTag(CompoundTag tag)
```

[Source: WorkerTask.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerTask.java)

</details>

<a id="api-workerworkorder"></a>
<details>
<summary>WorkerWorkOrder — usage and parameters</summary>

Task contains the persistent request/resource/count. The result retains endpoint/recipe/move routing and optional home station. Save the returned replacement and use specific factory methods for processing/lookup/move operations.

```java
var order = WorkerWorkOrder.automatic(task);
order = order.withReturnStation(stationId);
```

Calls and parameter types (`worker`):

```text
record WorkerWorkOrder( UUID id, WorkerTask task, Mode mode, @Nullable UUID sourceEndpointId, @Nullable UUID destinationEndpointId, @Nullable UUID processorEndpointId, WorkerResourceKey outputResource, long outputAmount, @Nullable UUID returnStationId, @Nullable WorkerRecipePlan recipePlan, List<WorkerResourceKey> batchResources, @Nullable WorkerMoveTarget moveTarget )
WorkerWorkOrder(UUID id, WorkerTask task, Mode mode, @Nullable UUID sourceEndpointId, @Nullable UUID destinationEndpointId, @Nullable UUID processorEndpointId, WorkerResourceKey outputResource, long outputAmount, @Nullable UUID returnStationId, @Nullable WorkerRecipePlan recipePlan)
WorkerWorkOrder(UUID id, WorkerTask task, Mode mode, @Nullable UUID sourceEndpointId, @Nullable UUID destinationEndpointId, @Nullable UUID processorEndpointId, WorkerResourceKey outputResource, long outputAmount)
WorkerWorkOrder(UUID id, WorkerTask task, Mode mode, @Nullable UUID sourceEndpointId, @Nullable UUID destinationEndpointId, @Nullable UUID processorEndpointId, WorkerResourceKey outputResource, long outputAmount, @Nullable UUID returnStationId)
static WorkerWorkOrder automatic(WorkerTask task)
static WorkerWorkOrder recipeLookup(WorkerTask task, @Nullable WorkerRecipePlan.Operation operation, @Nullable UUID sourceId, @Nullable UUID destinationId, @Nullable UUID processorId, @Nullable UUID returnStationId)
boolean lookingUpRecipe()
static WorkerWorkOrder returnToStation(UUID id, WorkerTask task, UUID stationId)
WorkerWorkOrder withTask(WorkerTask updatedTask)
WorkerWorkOrder withReturnStation(UUID stationId)
WorkerWorkOrder withRecipePlan(@Nullable WorkerRecipePlan plan)
WorkerWorkOrder withProcessor(@Nullable UUID processorId)
WorkerWorkOrder withBatchResources(List<WorkerResourceKey> resources)
static WorkerWorkOrder moveTo(UUID id, WorkerTask task, WorkerMoveTarget target)
boolean batchTransfer()
boolean movingTo()
boolean ignoresJob()
boolean processing()
boolean returningToStation()
boolean returnsToStation()
CompoundTag toTag()
static WorkerWorkOrder fromTag(CompoundTag tag)
Mode: TRANSFER, PROCESS, AUTO_CRAFT, FILL_CONTAINER, RECLAIM_INPUT, FROG_PORT, RETURN_TO_STATION, LOOKUP_RECIPE, LOOKUP_PROCESSING_RECIPE, MOVE_TO
```

[Source: WorkerWorkOrder.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerWorkOrder.java)

</details>

<a id="api-workertaskqueue"></a>
<details>
<summary>WorkerTaskQueue — usage and parameters</summary>

Retain one queue per worker. Check admission and nullable current; complete only after accepted work, cancel by order ID, and persist toTag/fromTag so unload does not duplicate or lose planned orders.

```java
boolean queued = queue.enqueue(order);
WorkerWorkOrder current = queue.current();
```

Calls and parameter types (`worker`):

```text
@Nullable WorkerWorkOrder current()
List<WorkerWorkOrder> planned()
long plannedInputDemand(WorkerResourceKey resource)
List<WorkerWorkOrder> completed()
long completedWeight()
int completedTotal()
boolean enqueue(WorkerWorkOrder order)
boolean enqueueAll(List<WorkerWorkOrder> orders)
boolean yieldCurrent(Set<UUID> waiting)
boolean promote(UUID orderId)
boolean prepend(List<WorkerWorkOrder> orders)
void updateCurrent(WorkerWorkOrder order)
boolean replaceCurrent(List<WorkerWorkOrder> orders)
@Nullable WorkerWorkOrder completeCurrent()
void recordCompleted(@Nullable WorkerWorkOrder order)
boolean cancel(UUID orderId)
void clear()
boolean contains(UUID orderId)
CompoundTag toTag()
static WorkerTaskQueue fromTag(CompoundTag tag)
```

[Source: WorkerTaskQueue.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerTaskQueue.java)

</details>

<a id="api-workertaskrequest"></a>
<details>
<summary>WorkerTaskRequest — usage and parameters</summary>

IDs identify this request/selected workers; an empty set uses automatic selection. Priority and interrupt policy control scheduling; resumePrevious preserves interrupted intent, and parameters is validated task-specific NBT. Submit through the accessible orchestrator.

```java
var request = new WorkerTaskRequest(requestId, "Restock", Set.of(workerId), 10,
        WorkerTaskRequest.InterruptPolicy.QUEUE, true, parameters);
```

Calls and parameter types (`worker`):

```text
record WorkerTaskRequest(UUID id, String taskName, Set<UUID> workers, int priority, InterruptPolicy interruptPolicy, boolean resumePrevious, CompoundTag parameters)
boolean automaticWorkerSelection()
CompoundTag toTag()
static WorkerTaskRequest fromTag(CompoundTag tag)
InterruptPolicy: USE_TASK_DEFAULT, INTERRUPT_CURRENT, QUEUE, ONLY_WHEN_IDLE
```

[Source: WorkerTaskRequest.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerTaskRequest.java)

</details>

<a id="api-workerstatussnapshot"></a>
<details>
<summary>WorkerStatusSnapshot — usage and parameters</summary>

Capture the host’s detached status, including worker identity/job/location/current/planned work. Handle absent current order. Serialized status is an observation, not a command that changes the worker queue.

```java
CompoundTag payload = status.toTag();
String label = status.name();
var current = status.currentOrder();
```

Calls and parameter types (`worker`):

```text
record WorkerStatusSnapshot(UUID workerId, String name, WorkerProfile.Job job, boolean enabled, @Nullable UUID subLevelId, BlockPos position, String status, String skinVariant, @Nullable WorkerWorkOrder currentOrder, List<WorkerWorkOrder> plannedOrders, List<WorkerWorkOrder> completedOrders, List<UUID> waitingOrders, long completedWeight, int completedTotal)
WorkerStatusSnapshot(UUID workerId, String name, WorkerProfile.Job job, boolean enabled, @Nullable UUID subLevelId, BlockPos position, String status, String skinVariant, @Nullable WorkerWorkOrder currentOrder, List<WorkerWorkOrder> plannedOrders, List<WorkerWorkOrder> completedOrders, List<UUID> waitingOrders)
WorkerStatusSnapshot(UUID workerId, String name, WorkerProfile.Job job, boolean enabled, @Nullable UUID subLevelId, BlockPos position, String status, String skinVariant, @Nullable WorkerWorkOrder currentOrder, List<WorkerWorkOrder> plannedOrders)
CompoundTag toTag()
CompoundTag toTag(int maximumPlannedOrders)
static WorkerStatusSnapshot fromTag(CompoundTag tag)
```

[Source: WorkerStatusSnapshot.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerStatusSnapshot.java)

</details>

<a id="api-workerfailurereason"></a>
<details>
<summary>WorkerFailureReason — usage and parameters</summary>

The record carries stable code plus readable message; none() represents success. Check it after an orchestrator/planner request rather than assuming that every returned object is an error.

```java
if (reason.failed()) showFailure.accept(reason.message());
```

Calls and parameter types (`worker`):

```text
record WorkerFailureReason(String code, String message)
static WorkerFailureReason none()
boolean failed()
CompoundTag toTag()
static WorkerFailureReason fromTag(CompoundTag tag)
```

[Source: WorkerFailureReason.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerFailureReason.java)

</details>

<a id="api-workerroutineretrygate"></a>
<details>
<summary>WorkerRoutineRetryGate — usage and parameters</summary>

Retain per orchestrator. Key identifies the routine, tick is current server time, and delay is ticks before another attempt. Clear the key when prerequisites change/succeed so unavailable plans do not run every tick.

```java
if (!retries.ready(taskKey, gameTick)) return;
retries.defer(taskKey, gameTick, 20);
```

Calls and parameter types (`worker`):

```text
boolean ready(String key, long tick)
void defer(String key, long tick, long delay)
void clear(String key)
void clear()
```

[Source: WorkerRoutineRetryGate.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRoutineRetryGate.java)

</details>

<a id="api-workertaskrequest.interruptpolicy"></a>
<details>
<summary>WorkerTaskRequest.InterruptPolicy — usage and parameters</summary>

ONLY_WHEN_IDLE avoids interrupting active work. QUEUE appends, INTERRUPT_CURRENT requests interruption, and USE_TASK_DEFAULT follows the task’s own policy. The orchestrator still validates worker eligibility and request parameters.

```java
var request = new WorkerTaskRequest(requestId, taskName, workerIds, priority,
        WorkerTaskRequest.InterruptPolicy.ONLY_WHEN_IDLE, false, parameters);
```

Calls and parameter types (`worker`):

```text
USE_TASK_DEFAULT
INTERRUPT_CURRENT
QUEUE
ONLY_WHEN_IDLE
String id()
static InterruptPolicy fromId(@Nullable String id)
```

[Source: WorkerTaskRequest.InterruptPolicy.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerTaskRequest.java)

</details>

[WorkerEndpoint](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerEndpoint.java) adapts actual resource storage: stable ID, scope/position/face, availability, extract/insert eligibility, amounts, simulation, and real transfers. Build a stable sided identity with:

```java
UUID id = WorkerEndpointIdentity.of(dimension, scope, pos, face);
```

`WorkerInventoryEndpoint` adapts real carried stock and `WorkerContainerAccess`/`WorkerContainerSelector` resolve target storage. `WorkerResourceKey` identifies a resource; `WorkerResourcePacket` carries its serialized payload/amount. `remainderAfter(accepted)` retains the uninserted amount, which the worker must recover or carry onwards.

Use `WorkerResourceFilter` for allow/deny IDs and `WorkerEndpointSnapshot` for detached stock observations. `WorkerDispatcher.assign` chooses loaded source/processor/destination endpoints; it does not execute the transfer. Revalidate endpoints when the worker reaches them.

## Worker Recipes, Processing, and Movement

Register your recipe family through `WorkerRecipeCatalog.register(recipeTypeId, adapter)`. The adapter converts real recipes into `WorkerRecipeDefinition` while preserving ingredient alternatives. Its optional stage/crafting/tool methods describe operations the machine can actually perform.

Plan from an existing stock snapshot:

```java
var result = WorkerRecipePlanner.planDetailed(resource, amount, available,
        recipes, WorkerRecipePlan.Operation.WORKER_CRAFTING, executable);
```

`available` is the detached resource-count map, `recipes` is a `List<WorkerRecipeDefinition>`, and `executable` checks supported resolved plans. Inspect the returned chain, failure, and details. Planning does not consume inventories or reserve a physical processor by itself.

| Recipe/processing API | Use |
| --- | --- |
| [WorkerRecipeLookup](#api-workerrecipelookup), [WorkerRecipeIndex](#api-workerrecipeindex), [WorkerRecipeSource](#api-workerrecipesource) | Bounded/deferred lookup of recipes producing the requested resource. |
| [WorkerRecipeRelationships](#api-workerreciperelationships), [WorkerRecipeSearch](#api-workerrecipesearch), [WorkerRecipeRoutes](#api-workerreciperoutes) | Traverse prerequisites and prune unavailable routes before expanding them. |
| [WorkerRecipePlanner](#api-workerrecipeplanner), [WorkerIngredientAllocation](#api-workeringredientallocation) | Resolve complete dependency trees and ingredient alternatives from available stock. |
| [WorkerRecipeChain](#api-workerrecipechain) | Retain the chosen stages and convert them into ordered [WorkerWorkOrder](#api-workerworkorder) values. |
| [WorkerMachine](#api-workermachine), [WorkerMachineSite](#api-workermachinesite) | Describe the existing processor and its usable staging/input/output locations. |
| [WorkerItemPort](#api-workeritemport), [WorkerFluidPort](#api-workerfluidport), [WorkerItemOutput](#api-workeritemoutput) | Restrict real capability paths to the selected recipe and bounded station demand. |
| [WorkerProcessingProbe](#api-workerprocessingprobe) | Report whether native processing is still active before output collection. |
| [WorkerOutputLedger](#api-workeroutputledger) | Distinguish newly produced output from output which existed before this task. |
| [WorkerTransportLocks](#api-workertransportlocks) | Retain transport ownership while several requests share a route or staging area. |
| [WorkerCraftingGrid](#api-workercraftinggrid) | Validate/perform supported crafting through the selected recipe path. |
| [WorkerDelivery](#api-workerdelivery), [WorkerDeliveryTravel](#api-workerdeliverytravel) | Bound delivery to remaining demand and route surplus to valid storage. |
| [WorkerAssignmentRanker](#api-workerassignmentranker) | Rank available assignments using the common worker policy. |

<a id="api-workerrecipelookup"></a>
<details>
<summary>WorkerRecipeLookup — usage and parameters</summary>

Retain the lookup with the orchestrator. Scheduler owns deferred work, index is the current recipe index, and output is the requested resource. Its plan methods additionally need stock, executable/routing policies, and a context key; keep those consistent across retries.

```java
Set<WorkerResourceKey> relevant = lookup.relevantResources(scheduler, index, output);
```

Calls and parameter types (`worker`):

```text
Set<WorkerResourceKey> relevantResources(DeferredWorkScheduler scheduler, WorkerRecipeIndex index, WorkerResourceKey output)
WorkerRecipePlanner.Result plan(DeferredWorkScheduler scheduler, WorkerRecipeIndex index, WorkerResourceKey output, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipePlan.Operation operation, Object context, RecipeSupport supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> root, ToIntFunction<WorkerRecipePlan> routing, WorkerRecipePlanner.IngredientStock machineStock)
WorkerRecipePlanner.Result planFromStock(DeferredWorkScheduler scheduler, WorkerRecipeSource source, WorkerResourceKey output, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipePlan.Operation operation, Object context, RecipeSupport supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> root, ToIntFunction<WorkerRecipePlan> routing, WorkerRecipePlanner.IngredientStock machineStock)
WorkerRecipeChain prerequisites(DeferredWorkScheduler scheduler, WorkerRecipeIndex index, WorkerRecipePlan plan, int inputIdx, long delivered, long batches, Map<WorkerResourceKey, Long> available, Object context, RecipeSupport supported, Predicate<WorkerRecipePlan> executable)
WorkerRecipeChain prerequisitesFromStock(DeferredWorkScheduler scheduler, WorkerRecipeSource source, WorkerRecipePlan plan, int inputIdx, long delivered, long batches, Map<WorkerResourceKey, Long> available, Object context, RecipeSupport supported, Predicate<WorkerRecipePlan> executable)
void invalidateCompleted()
void clear()
void cancel(Object requestId)
record RequestContext(Object requestId, Object state, boolean refresh)
RecipeSupport.boolean test(WorkerRecipeDefinition recipe, DeferredWorkScheduler scheduler)
```

[Source: WorkerRecipeLookup.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipeLookup.java)

</details>

<a id="api-workerrecipeindex"></a>
<details>
<summary>WorkerRecipeIndex — usage and parameters</summary>

Definitions retain ingredient alternatives and processor types. Rebuild after recipe reload; output is a WorkerResourceKey, not a translated recipe name.

```java
var index = new WorkerRecipeIndex(definitions);
var recipes = index.producing(output);
```

Calls and parameter types (`worker`):

```text
WorkerRecipeIndex(List<WorkerRecipeDefinition> definitions)
List<WorkerRecipeDefinition> definitions()
WorkerRecipeRelationships relationships(Collection<WorkerResourceKey> outputs)
List<WorkerRecipeDefinition> producing(WorkerResourceKey result)
List<WorkerRecipeDefinition> recipes(ResourceLocation recipeId)
List<WorkerRecipeDefinition> consuming(WorkerResourceKey resource)
List<WorkerRecipeDefinition> dependencies(Collection<WorkerResourceKey> outputs)
List<WorkerRecipeDefinition> dependencies(WorkerResourceKey output)
Set<WorkerResourceKey> relevantResources(WorkerResourceKey output)
```

[Source: WorkerRecipeIndex.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipeIndex.java)

</details>

<a id="api-workerrecipesource"></a>
<details>
<summary>WorkerRecipeSource — usage and parameters</summary>

Implement the functional source for your recipe catalogue. Return supported definitions producing that exact resource; relationships provides prerequisite indexing without consuming physical stock.

```java
List<WorkerRecipeDefinition> candidates = source.producing(output);
```

Calls and parameter types (`worker`):

```text
@FunctionalInterface public interface WorkerRecipeSource
List<WorkerRecipeDefinition> producing(WorkerResourceKey resource)
default WorkerRecipeRelationships relationships(Collection<WorkerResourceKey> outputs)
```

[Source: WorkerRecipeSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipeSource.java)

</details>

<a id="api-workerreciperelationships"></a>
<details>
<summary>WorkerRecipeRelationships — usage and parameters</summary>

Outputs select desired resources, stocked is a detached count map, supported filters definitions, and machineStock credits actual preloaded ingredients. Use the ranking during planning; it does not reserve live machine contents.

```java
var relationships = new WorkerRecipeRelationships(definitions);
var ranks = relationships.rank(outputs, stocked, supported, machineStock);
```

Calls and parameter types (`worker`):

```text
WorkerRecipeRelationships(Collection<WorkerRecipeDefinition> definitions)
Ranks rank(Collection<WorkerResourceKey> outputs, Map<WorkerResourceKey, Long> stocked, Predicate<WorkerRecipeDefinition> supported, WorkerRecipePlanner.IngredientStock machineStock)
Ranks rank(Collection<WorkerResourceKey> outputs, Map<WorkerResourceKey, Long> stocked, Predicate<WorkerRecipeDefinition> supported, WorkerRecipePlanner.IngredientStock machineStock, boolean includePreloadedRoutes)
Routes routes(Collection<WorkerResourceKey> outputs, Map<WorkerResourceKey, Long> stocked, Predicate<WorkerRecipeDefinition> supported, WorkerRecipePlanner.IngredientStock machineStock, boolean includePreloadedRoutes)
List<WorkerRecipeDefinition> producing(WorkerResourceKey output)
List<WorkerRecipeDefinition> consuming(WorkerResourceKey resource)
record Ranks(Map<WorkerResourceKey, Integer> productionCosts, int recipeCount)
record Routes(Ranks ranks, Map<WorkerResourceKey, WorkerRecipeDefinition> preferredRecipes)
```

[Source: WorkerRecipeRelationships.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipeRelationships.java)

</details>

<a id="api-workerrecipesearch"></a>
<details>
<summary>WorkerRecipeSearch — usage and parameters</summary>

Resource/amount set demand; available is detached stock, source provides definitions, predicates check supported routes/plans, and machineStock credits preloaded inputs. Inspect result failure/chain; do not consume inventory inside these planning predicates.

```java
var result = WorkerRecipeSearch.plan(output, amount, available, source,
        operation, supported, executable, rootExecutable, machineStock);
```

Calls and parameter types (`worker`):

```text
static WorkerRecipePlanner.Result plan(WorkerResourceKey output, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipeSource source, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> rootExecutable, WorkerRecipePlanner.IngredientStock machineStock)
static WorkerRecipePlanner.Result plan(WorkerResourceKey output, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipeSource source, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> rootExecutable, ToIntFunction<WorkerRecipePlan> routingPenalty, WorkerRecipePlanner.IngredientStock machineStock)
static WorkerRecipeChain prerequisites(WorkerRecipePlan plan, int inputIdx, long delivered, long batches, Map<WorkerResourceKey, Long> available, WorkerRecipeSource source, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable)
```

[Source: WorkerRecipeSearch.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipeSearch.java)

</details>

<a id="api-workerreciperoutes"></a>
<details>
<summary>WorkerRecipeRoutes — usage and parameters</summary>

The set contains actual available processor type ResourceLocations. The wrapper prunes unsupported routes before prerequisite expansion; refresh when processor availability changes.

```java
var routes = new WorkerRecipeRoutes(source, availableProcessorTypes);
var candidates = routes.producing(output);
```

Calls and parameter types (`worker`):

```text
record WorkerRecipeRoutes(WorkerRecipeSource source, Set<ResourceLocation> processorTypes) implements WorkerRecipeSource
List<WorkerRecipeDefinition> producing(WorkerResourceKey output)
boolean allows(WorkerRecipeDefinition recipe)
List<WorkerRecipeDefinition> unavailable(WorkerResourceKey output)
WorkerRecipeRelationships relationships(Collection<WorkerResourceKey> outputs)
```

[Source: WorkerRecipeRoutes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipeRoutes.java)

</details>

<a id="api-workerrecipeplanner"></a>
<details>
<summary>WorkerRecipePlanner — usage and parameters</summary>

Recipes is a list of WorkerRecipeDefinition and available a detached resource-count map. The predicate accepts physically supported resolved plans. Check failure/details before creating work orders; planning alone does not reserve stock.

```java
var result = WorkerRecipePlanner.planDetailed(output, amount, available,
        recipes, WorkerRecipePlan.Operation.WORKER_CRAFTING, executable);
```

Calls and parameter types (`worker`):

```text
static WorkerRecipeChain plan(WorkerResourceKey result, long amount, Map<WorkerResourceKey, Long> available, List<WorkerRecipeDefinition> recipes, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipePlan> executable)
static Result planDetailed(WorkerResourceKey result, long amount, Map<WorkerResourceKey, Long> available, List<WorkerRecipeDefinition> recipes, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipePlan> executable)
static Result planDetailed(WorkerResourceKey result, long amount, Map<WorkerResourceKey, Long> available, List<WorkerRecipeDefinition> recipes, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> rootExecutable)
static Result planDetailed(WorkerResourceKey result, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipeIndex recipes, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> rootExecutable)
static Result planDetailed(WorkerResourceKey result, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipeIndex recipes, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> rootExecutable, ToIntFunction<WorkerRecipePlan> routingPenalty)
static Result planDetailed(WorkerResourceKey result, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipeIndex recipes, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> rootExecutable, ToIntFunction<WorkerRecipePlan> routingPenalty, IngredientStock machineStock)
static Result planFromStock(WorkerResourceKey result, long amount, Map<WorkerResourceKey, Long> available, WorkerRecipeSource source, WorkerRecipePlan.Operation operation, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable, Predicate<WorkerRecipePlan> rootExecutable, ToIntFunction<WorkerRecipePlan> routingPenalty, IngredientStock machineStock)
static WorkerRecipeChain prerequisites(WorkerRecipePlan plan, int inputIdx, long delivered, Map<WorkerResourceKey, Long> available, List<WorkerRecipeDefinition> recipes, Predicate<WorkerRecipePlan> executable)
static WorkerRecipeChain prerequisites(WorkerRecipePlan plan, int inputIdx, long delivered, long batches, Map<WorkerResourceKey, Long> available, List<WorkerRecipeDefinition> recipes, Predicate<WorkerRecipePlan> executable)
static WorkerRecipeChain prerequisites(WorkerRecipePlan plan, int inputIdx, long delivered, long batches, Map<WorkerResourceKey, Long> available, WorkerRecipeIndex recipes, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable)
static WorkerRecipeChain prerequisitesFromStock(WorkerRecipePlan plan, int inputIdx, long delivered, long batches, Map<WorkerResourceKey, Long> available, WorkerRecipeSource source, Predicate<WorkerRecipeDefinition> supported, Predicate<WorkerRecipePlan> executable)
IngredientStock.long available(WorkerRecipeDefinition recipe, int ingredientIndex)
record Result(WorkerRecipeChain chain, WorkerFailureReason failure, List<String> details)
```

[Source: WorkerRecipePlanner.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipePlanner.java)

</details>

<a id="api-workeringredientallocation"></a>
<details>
<summary>WorkerIngredientAllocation — usage and parameters</summary>

Ingredients retain alternatives; amounts gives each ingredient’s demand and available gives detached physical stock. Use returned allocations as a plan and revalidate/reserve when execution begins.

```java
var choices = WorkerIngredientAllocation.allocate(ingredients, requiredAmounts, available);
```

Calls and parameter types (`worker`):

```text
static List<Map<WorkerResourceKey, Long>> allocate(List<WorkerRecipeDefinition.Ingredient> ingredients, List<Long> amounts, Map<WorkerResourceKey, Long> available)
```

[Source: WorkerIngredientAllocation.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerIngredientAllocation.java)

</details>

<a id="api-workerrecipechain"></a>
<details>
<summary>WorkerRecipeChain — usage and parameters</summary>

The immutable chain contains ordered resolved steps. IDs retain request/delivery/home context; check queue admission before scheduling the returned list. A successful plan does not mean materials were already transferred.

```java
if (chain.executable()) {
    var orders = chain.orders(requestId, "Craft parts", priority, destinationId, stationId);
}
```

Calls and parameter types (`worker`):

```text
record WorkerRecipeChain(List<Step> steps)
boolean executable()
WorkerRecipeChain grouped()
List<WorkerWorkOrder> orders(UUID requestId, String name, int priority, UUID destinationId, UUID returnStationId)
List<WorkerWorkOrder> orders(UUID requestId, String name, int priority, UUID destinationId, UUID returnStationId, UUID sourceId)
List<WorkerWorkOrder> orders(UUID requestId, String name, int priority, UUID destinationId, UUID returnStationId, UUID sourceId, UUID processorId)
record Step(WorkerRecipePlan plan, long requestedAmount)
```

[Source: WorkerRecipeChain.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerRecipeChain.java)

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

<a id="api-workermachinesite"></a>
<details>
<summary>WorkerMachineSite — usage and parameters</summary>

Area is the bounded WorkerArea and lists contain site Port records identifying actual input/output positions/faces. Use the declared geometry to stage/reach real handlers; it is separate from recipe feasibility.

```java
var site = new WorkerMachineSite(area, inputPorts, outputPorts);
```

Calls and parameter types (`worker`):

```text
record WorkerMachineSite(WorkerArea area, List<Port> inputs, List<Port> outputs)
record Port(BlockPos pos, Direction face)
```

[Source: WorkerMachineSite.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerMachineSite.java)

</details>

<a id="api-workeritemport"></a>
<details>
<summary>WorkerItemPort — usage and parameters</summary>

Wrap a real IItemHandler, a stack predicate for this selected recipe, and maximum accepted station demand. Retain/refresh it with the active plan; filtering does not create another saved inventory.

```java
var input = new WorkerItemPort(inventory, matchesRecipe, 16);
```

Calls and parameter types (`worker`):

```text
record WorkerItemPort(IItemHandler inventory, Predicate<ItemStack> accepts, int maximum) implements IItemHandler
WorkerItemPort(IItemHandler inventory, Predicate<ItemStack> accepts)
int getSlots()
ItemStack getStackInSlot(int slot)
int getSlotLimit(int slot)
boolean isItemValid(int slot, ItemStack stack)
ItemStack insertItem(int slot, ItemStack stack, boolean simulate)
ItemStack extractItem(int slot, int amount, boolean simulate)
```

[Source: WorkerItemPort.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerItemPort.java)

</details>

<a id="api-workerfluidport"></a>
<details>
<summary>WorkerFluidPort — usage and parameters</summary>

The underlying IFluidHandler remains physical storage. Predicate selects accepted fluid/components and maximum is millibuckets reserved for this station. Simulation must leave contents and reservations unchanged.

```java
var input = new WorkerFluidPort(tank, matchesRecipe, 1000);
```

Calls and parameter types (`worker`):

```text
record WorkerFluidPort(IFluidHandler inventory, Predicate<FluidStack> accepts, int maximum) implements IFluidHandler
int getTanks()
FluidStack getFluidInTank(int tank)
int getTankCapacity(int tank)
boolean isFluidValid(int tank, FluidStack stack)
int fill(FluidStack stack, FluidAction action)
FluidStack drain(FluidStack stack, FluidAction action)
FluidStack drain(int amount, FluidAction action)
```

[Source: WorkerFluidPort.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerFluidPort.java)

</details>

<a id="api-workeritemoutput"></a>
<details>
<summary>WorkerItemOutput — usage and parameters</summary>

The predicate selects actual completed output stacks. Use this extraction view to avoid taking a processor’s tools/intermediate ingredients; the wrapped inventory stays authoritative.

```java
var output = new WorkerItemOutput(inventory, finishedProduct);
```

Calls and parameter types (`worker`):

```text
record WorkerItemOutput(IItemHandler inventory, Predicate<ItemStack> finished) implements IItemHandler
int getSlots()
int getSlotLimit(int slot)
boolean isItemValid(int slot, ItemStack stack)
ItemStack insertItem(int slot, ItemStack stack, boolean simulate)
ItemStack getStackInSlot(int slot)
ItemStack extractItem(int slot, int amount, boolean simulate)
```

[Source: WorkerItemOutput.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerItemOutput.java)

</details>

<a id="api-workerprocessingprobe"></a>
<details>
<summary>WorkerProcessingProbe — usage and parameters</summary>

Implement on the existing processor using its actual operation state. The worker waits before output collection while active; do not infer completion solely from one empty output slot.

```java
@Override public boolean workerProcessingActive() { return running; }
```

Calls and parameter types (`worker`):

```text
public interface WorkerProcessingProbe
boolean workerProcessingActive()
```

[Source: WorkerProcessingProbe.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerProcessingProbe.java)

</details>

<a id="api-workeroutputledger"></a>
<details>
<summary>WorkerOutputLedger — usage and parameters</summary>

Capture endpoint counts before submitting inputs. Compare the same resource’s current amount against that baseline so old output is not claimed as new work. Persist the ledger with an in-flight order.

```java
var ledger = WorkerOutputLedger.capture(beforeSnapshot);
long produced = ledger.produced(resource, availableNow);
```

Calls and parameter types (`worker`):

```text
record WorkerOutputLedger(Map<WorkerResourceKey, Long> baseline)
static WorkerOutputLedger capture(WorkerEndpointSnapshot snapshot)
long produced(WorkerResourceKey resource, long available)
static boolean confirmsExtraction(WorkerResourcePacket packet, long before, long after)
static boolean confirmsExtraction(long amount, long before, long after)
CompoundTag toTag()
static WorkerOutputLedger fromTag(CompoundTag tag)
```

[Source: WorkerOutputLedger.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerOutputLedger.java)

</details>

<a id="api-workertransportlocks"></a>
<details>
<summary>WorkerTransportLocks — usage and parameters</summary>

Positions are actual loaded staging/transport blocks and requestId identifies the owner. Retain while the operation uses them and release on completion/cancellation/removal, not just on success.

```java
boolean locked = WorkerTransportLocks.acquire(level, requestId, stagingPositions);
WorkerTransportLocks.release(level, requestId);
```

Calls and parameter types (`worker`):

```text
static synchronized boolean acquire(Level level, UUID owner, List<BlockPos> positions)
static synchronized boolean isLocked(Level level, BlockPos pos)
static synchronized void release(Level level, UUID owner)
static synchronized void releaseOwner(UUID owner)
```

[Source: WorkerTransportLocks.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerTransportLocks.java)

</details>

<a id="api-workercraftinggrid"></a>
<details>
<summary>WorkerCraftingGrid — usage and parameters</summary>

Plan is the resolved supported crafting operation and tools maps resource keys to real approved tool templates. Inspect the result before consuming/replacing inventory; retain its byproducts/remainders through the worker’s actual transfer path.

```java
var result = WorkerCraftingGrid.craft(level, plan, tools);
```

Calls and parameter types (`worker`):

```text
static Result craft(Level level, WorkerRecipePlan plan)
static Result craft(Level level, WorkerRecipePlan plan, Map<WorkerResourceKey, ItemStack> tools)
static CraftingInput create(Recipe<?> recipe, WorkerRecipePlan plan)
static CraftingInput create(Recipe<?> recipe, WorkerRecipePlan plan, Map<WorkerResourceKey, ItemStack> tools)
record Result(ItemStack output, List<ItemStack> remainders)
```

[Source: WorkerCraftingGrid.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerCraftingGrid.java)

</details>

<a id="api-workerdelivery"></a>
<details>
<summary>WorkerDelivery — usage and parameters</summary>

Cargo is a WorkerResourcePacket in that resource’s units. Bound delivery to the outstanding amount and route leftovers to a valid available endpoint rather than dropping unaccepted material.

```java
var delivery = WorkerDelivery.requested(cargo, remainingDemand);
var surplusTarget = WorkerDelivery.storage(endpoints, cargo, workerPosition);
```

Calls and parameter types (`worker`):

```text
static WorkerResourcePacket requested(WorkerResourcePacket cargo, long remaining)
static WorkerEndpoint storage(Collection<? extends WorkerEndpoint> endpoints, WorkerResourcePacket cargo, Vec3 origin)
```

[Source: WorkerDelivery.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerDelivery.java)

</details>

<a id="api-workerdeliverytravel"></a>
<details>
<summary>WorkerDeliveryTravel — usage and parameters</summary>

The live entity/player supply the delivery context and threshold is world distance. Retain the travel operation through delivery/return rather than starting another trip each tick.

```java
var travel = WorkerDeliveryTravel.begin(workerEntity, player, distanceThreshold);
travel.returnHome();
```

Calls and parameter types (`worker`):

```text
static WorkerDeliveryTravel begin(Entity worker, ServerPlayer player, double threshold)
void returnHome()
static void retainPosition(ServerLevel level, UUID workerId, BlockPos pos)
State advance(ServerLevel level, Entity worker, BlockPos station, boolean allowFlight)
static double viewBoundary(int clientChunks, int serverChunks)
CompoundTag toTag()
static WorkerDeliveryTravel fromTag(CompoundTag tag)
State: WAITING, DELIVERING, RETURNING, HOME
```

[Source: WorkerDeliveryTravel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerDeliveryTravel.java)

</details>

<a id="api-workerassignmentranker"></a>
<details>
<summary>WorkerAssignmentRanker — usage and parameters</summary>

Statuses are current detached worker observations. Type narrows eligible jobs; selected UUID may be null for automatic selection. Use the returned deterministic order and still revalidate enabled/available workers before assignment.

```java
var ranked = WorkerAssignmentRanker.ordered(statuses, resourceType, selectedWorkerId);
```

Calls and parameter types (`worker`):

```text
static List<WorkerStatusSnapshot> ordered(Collection<WorkerStatusSnapshot> workers, @Nullable WorkerResourceType type, @Nullable UUID selectedWorkerId)
static double remainingWork(WorkerStatusSnapshot worker)
```

[Source: WorkerAssignmentRanker.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/worker/WorkerAssignmentRanker.java)

</details>

`WorkerArea.scan` reports both loaded blocks and completeness. `WorkerNoEntryBoundary` checks an area wall, its first intersection along movement, and a usable exit. `WorkerMoveTarget` serializes target/player/entity/position/home movement intent.

For a host using the library's live navigation implementation, retain `WorkerPathing.LiveNavigator`, call `advance` within a work budget, and handle `NAVIGATING`, `ARRIVED`, or `UNAVAILABLE`. Clear it when its target/owner changes. Path availability and endpoint availability can both change while an order is running.

## Thrust, Direction, and Provider Contracts

These library interfaces let a controller discover an actuator's actual capabilities without depending on the class implementing it.

| Contract in `control` | Supply |
| --- | --- |
| [ThrusterControl](#api-thrustercontrol) | Stable control identity/alias, throttle/mode/enabled state, fuel observations, and actual/nominal thrust. |
| [RcsThrusterControl](#api-rcsthrustercontrol) | Per-direction nozzle throttle/thrust/activity and an explicit computer override release. |
| [NozzleControl](#api-nozzlecontrol) | One nozzle's ID, local force position/direction, maximum/current thrust, apply, and restoration. |
| [GroupedThrustSource](#api-groupedthrustsource) | Engines sharing one physical throttle, their controlled member count, and effective position. |
| [VectorThrustReceiver](#api-vectorthrustreceiver) | A local force request per channel and explicit release, retaining native physics/fuel behaviour. |
| [LiftingGasControl](#api-liftinggascontrol) | A controlled target gas volume and release without overwriting configured maximum volume. |
| [LinkedOrientationSource](#api-linkedorientationsource) | Current linked direction/angles and whether that source is active. |
| [OrientationTarget](#api-orientationtarget) | Validate/accept a timestamped [OrientationPayload](#api-orientationpayload). |
| [DirectionalAnalogSource](#api-directionalanalogsource) | A retained directional sample plus whether that source is active. |

<a id="api-thrustercontrol"></a>
<details>
<summary>ThrusterControl — usage and parameters</summary>

Use a supported library thruster implementation on the server. Throttle is normalized, mode selects native control ownership, and force observations retain the provider’s physical/fuel logic. Release the computer override when ending control.

```java
thruster.setControlMode("computer");
thruster.setThrottle(0.5F);
double thrust = thruster.getRealThrust();
```

Calls and parameter types (`control`):

```text
public interface ThrusterControl
BlockPos getBlockPos()
Map<String, Object> position()
String getCcId()
void setCcId(String id)
String getAssemblyComputerCraftAlias()
void setAssemblyComputerCraftAlias(String alias)
float getThrottle()
float getComputerThrottle()
void setThrottle(float throttle)
void clearCcThrottleOverride()
boolean isEnabled()
void setEnabled(boolean enabled)
String getControlMode()
void setControlMode(String mode)
int getFuelAmount()
int getFuelCapacity()
String getFuelTypeId()
double getEstimatedBurnSeconds()
double getThrust()
double getRealThrust()
double getLiftCapacity()
double getAirflow()
boolean isActive()
boolean isSoulThruster()
void enableSoulThruster()
void disableSoulThruster()
int getSignalStrength()
```

[Source: ThrusterControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ThrusterControl.java)

</details>

<a id="api-rcsthrustercontrol"></a>
<details>
<summary>RcsThrusterControl — usage and parameters</summary>

Direction selects the provider’s independent local nozzle. Throttle is normalized; clear the same nozzle override on release so normal control can resume.

```java
rcs.setComputerThrottle(Direction.NORTH, 0.5F);
double force = rcs.getNozzleThrust(Direction.NORTH);
rcs.clearComputerThrottle(Direction.NORTH);
```

Calls and parameter types (`control`):

```text
public interface RcsThrusterControl
BlockPos getBlockPos()
Map<String, Object> position()
String getCcId()
void setCcId(String id)
String getAssemblyComputerCraftAlias()
void setAssemblyComputerCraftAlias(String alias)
float getSpeed()
double getMaxNozzleThrust()
float getThrottle(Direction nozzle)
double getNozzleThrust(Direction nozzle)
boolean isNozzleActive(Direction nozzle)
void setComputerThrottle(Direction nozzle, float throttle)
void clearComputerThrottle(Direction nozzle)
```

[Source: RcsThrusterControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/RcsThrusterControl.java)

</details>

<a id="api-nozzlecontrol"></a>
<details>
<summary>NozzleControl — usage and parameters</summary>

A probe/host supplies one supported independent nozzle. ID/force position/direction identify its local geometry; throttle stays within native limits. Restore captured state after calibration/testing rather than leaving a probe command applied.

```java
nozzle.apply(0.5);
double force = nozzle.currentThrust();
nozzle.restore();
```

Calls and parameter types (`control`):

```text
public interface NozzleControl
String id()
Vec3 forceDirection()
Vec3 forcePosition()
double maximumThrust()
double currentThrust()
boolean active()
void apply(double throttle)
void restore()
```

[Source: NozzleControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/NozzleControl.java)

</details>

<a id="api-groupedthrustsource"></a>
<details>
<summary>GroupedThrustSource — usage and parameters</summary>

The contract groups physically separate engines sharing one throttle. Use the effective count/position once in allocation instead of issuing independent conflicting commands to each member.

```java
if (source.isThrustController()) {
    int count = source.controlledThrustMembers();
    Vec3 center = source.controlledThrustPosition();
}
```

Calls and parameter types (`control`):

```text
public interface GroupedThrustSource
boolean isThrustController()
int controlledThrustMembers()
Vec3 controlledThrustPosition()
```

[Source: GroupedThrustSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/GroupedThrustSource.java)

</details>

<a id="api-vectorthrustreceiver"></a>
<details>
<summary>VectorThrustReceiver — usage and parameters</summary>

Channel identifies this controller contribution; force is the requested local vector in physical force units. Respect the receiver’s cone/delegation policy and release the same channel when authority ends.

```java
receiver.applyVectorControllerForce(channelId, localForce);
receiver.releaseVectorControllerForce(channelId);
```

Calls and parameter types (`control`):

```text
public interface VectorThrustReceiver
default double controllerThrustConeDegrees()
default boolean controllerThrustDelegated()
void applyVectorControllerForce(String channelId, Vec3 force)
void releaseVectorControllerForce(String channelId)
```

[Source: VectorThrustReceiver.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/VectorThrustReceiver.java)

</details>

<a id="api-liftinggascontrol"></a>
<details>
<summary>LiftingGasControl — usage and parameters</summary>

Volume uses the provider’s native gas-volume units. It changes the controlled target, not its configured maximum. Release when the controlling operation ends so the provider resumes its own policy.

```java
gas.setControlledGasVolume(requestedVolume);
gas.clearControlledGasVolume();
```

Calls and parameter types (`control`):

```text
public interface LiftingGasControl
void setControlledGasVolume(double volume)
void clearControlledGasVolume()
```

[Source: LiftingGasControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/LiftingGasControl.java)

</details>

<a id="api-linkedorientationsource"></a>
<details>
<summary>LinkedOrientationSource — usage and parameters</summary>

Read a current supported source on its owner thread. Direction/angles use its declared local frame and angles explicitly use radians. Inactive sources must not continue sending a stale held orientation.

```java
if (source.isOrientationSourceActive()) {
    Vec3 direction = source.getLinkedDirection();
    double[] angles = source.getLinkedAnglesRadians();
}
```

Calls and parameter types (`control`):

```text
public interface LinkedOrientationSource
Vec3 getLinkedDirection()
double[] getLinkedAnglesRadians()
boolean isOrientationSourceActive()
```

[Source: LinkedOrientationSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/LinkedOrientationSource.java)

</details>

<a id="api-orientationtarget"></a>
<details>
<summary>OrientationTarget — usage and parameters</summary>

The timestamped payload comes from an authorized live source. Check the target’s eligibility before applying and preserve its normal setter/update lifecycle rather than mutating the client preview.

```java
if (target.canAcceptOrientationPayload(payload)) target.applyOrientationPayload(payload);
```

Calls and parameter types (`control`):

```text
public interface OrientationTarget
default boolean canAcceptOrientationPayload(OrientationPayload payload)
void applyOrientationPayload(OrientationPayload payload)
```

[Source: OrientationTarget.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/OrientationTarget.java)

</details>

<a id="api-orientationpayload"></a>
<details>
<summary>OrientationPayload — usage and parameters</summary>

Angles explicitly use radians, direction the source’s linked frame, true marks current live state, and tick is the owning game clock. Degree getters are conversions for consumers requiring degrees.

```java
var payload = new OrientationPayload(pitchRadians, rollRadians,
        direction, true, gameTick);
```

Calls and parameter types (`control`):

```text
OrientationPayload(double xAngleRadians, double zAngleRadians, Vec3 direction, boolean live, long gameTime)
double getXAngleRadians()
double getZAngleRadians()
double getXAngleDegrees()
double getZAngleDegrees()
Vec3 getDirection()
boolean isLive()
long getGameTime()
```

[Source: OrientationPayload.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/OrientationPayload.java)

</details>

<a id="api-directionalanalogsource"></a>
<details>
<summary>DirectionalAnalogSource — usage and parameters</summary>

Implement using the owner’s current directional values. The snapshot separates forward/back/left/right strengths; preserve inactive state so a controller can release old outputs instead of treating a stale sample as held input.

```java
if (source.isDirectionalAnalogActive()) {
    var sample = source.getDirectionalAnalogSnapshot();
}
```

Calls and parameter types (`control`):

```text
public interface DirectionalAnalogSource
DirectionalAnalogSnapshot getDirectionalAnalogSnapshot()
boolean isDirectionalAnalogActive()
```

[Source: DirectionalAnalogSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/DirectionalAnalogSource.java)

</details>

For a vector-capable target, the relevant server dispatch is:

```java
receiver.applyVectorControllerForce(channelId, localForce);
```

`receiver` is the supported `VectorThrustReceiver`, `channelId` identifies this output, and `localForce` uses that receiver's local force frame. Call `releaseVectorControllerForce(channelId)` when the output ends; a stale override must not permanently suppress the provider's own control.

`DirectionalAnalogMath.fromLocal/fromSquareLocal` converts local X/Z into `DirectionalAnalogSnapshot`. `DirectionalAnalogComponent` selects forward/back/left/right from that sample. `OrientationMath`, `LocalFaceLabels`, and `PropellerForceGeometry` keep direction labels, transforms, and force geometry consistent; use explicit radians/degrees from `OrientationPayload` rather than guessing the unit.

`ControllerRuntimeHooks.register(ownerId, provider)` tells other consumers whether a component is already managed and which controller owns it. Its `computing`/`managed` queries keep independent hosts from commanding the same native actuator simultaneously. `ControllerOwnership` retains the synchronized readable owner state; `ControllerOwnershipTooltips` renders that information.

`ControllerWearable` marks compatible controller headwear and `ControllerWearables.activeOwner` chooses its active host identity. `ControllerMechanicBinding` serializes a channel's mechanic, direction, mode, key, direct target/frequency, and output face. Keep the user's binding ownership separate from graph-owned temporary input capture.

`PlayerHeldKeys` and `PlayerActionInputs` retain short-lived authenticated input. Enable held-key collection only for the equipment/feature using it. `MouseAxisState.sample/expire` bounds accumulated mouse input and stops it after inactivity. `ActionKeyLabels`, `KeyboardKeyNames`, and `CustomKeyEntry` supply readable labels/config entries independently of the saved world control state.

## Wireless and Sided Signal Extensions

`WirelessSignals` is a provider boundary: a host can test availability and obtain a `WirelessSignalLink` without importing a native wireless implementation. The link supports refresh/register, receive/transmit, update, and unregister. `WirelessSignalReceiver` supplies a closeable passive receiver through that boundary.

`FrequencyBinding` retains the channel's two-item frequency representation and registry-aware NBT. It is binding data, not an independent network implementation. `WirelessSignals.register(id, factory)` is for a mod deliberately supplying a wireless provider; keep ordinary device code using the installed provider rather than replacing it.

`AnalogueTransmissionTarget` receives a timestamped `AnalogueSignalPacket` and can reset the source's channel. A normalized analogue value remains separate from raw redstone strength.

`FaceBoundSignalRoute` resolves only the attached block behind its face. `ReceiverSignalScope.sampleSources` samples physical input separately from a receiver's virtual emitted signal. `SourceSignalBatch` applies the final per-source values before notifying effective changes, preventing an intermediate update from recursively reading its own network.

`MountedComponentPlacement` and `PartialBlockMount` supply the placement context/offset when an existing component is added to a partial host. Keep the ordinary server permission, collision, and item-consumption checks around that operation.

## Discovery Updates and Shared Host Helpers

`ControllerDiscoveryService.classify/scanBlockEntities` converts the loaded block entities supplied by a host into `ControllerDiscoveryNode` values. `firstNamed/allNamed` resolves readable labels within that available list. `ControllerTargetMap.encode/read` transports ordered typed multi-target selections without making the first binding the only saved target.

`BlockEntityMembership.revision(level)` lets a host reuse discovery until membership changes. Call `changed(level)` after a change outside the ordinary observed load/state lifecycle. `MountedBlockEntities.collect` gathers loaded members from supplied body IDs/fallback positions. `TargetBindingCopies.merge` copies bindings by identity while preserving destination order/metadata; choose a combine policy instead of blindly replacing the user's labels.

`block.BlockStateUpdates.set` routes a generic state change through registered lifecycle-aware setters. `register(id, setter)` is for a host which needs to preserve its machine's normal update lifecycle. `DirectionalBlock` supplies the library's ordinary directional placement/rotation base when a new feature already uses that base; it is not required for exposing data/control on an existing block.

`advancement.SimpleAdvancementTrigger` lets your mod grant its own registered criterion after accepted server gameplay. Call `trigger(player)` only after the relevant operation succeeds; `triggerNearby` limits it to a deliberate nearby audience.

`schematic.SchematicSnapshotTransfer` validates requested snapshot segments and exposes results only after a complete transfer. `SchematicSnapshotPackets.capture` captures server-approved data for the requested loaded positions. A custom exporter must retain that approval/completeness boundary rather than exporting whatever client-only data happens to be cached.

[Wiki Home](README.md)
