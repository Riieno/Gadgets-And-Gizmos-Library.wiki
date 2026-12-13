# Gadgets & Gizmos Library World

Use the world APIs to resolve moving targets, expose camera views, work with routes, or add controls which a Ship Control Module can use.
`physics.WorldSpaces` handles ordinary world targets without requiring Sable, Simulated, or Create.

## Contents

- [World Coordinates](#world-coordinates)
- [Loaded Targets](#loaded-targets)
- [Cameras and Raycasts](#cameras-and-raycasts)
- [Routes and Destinations](#routes-and-destinations)
- [Ship Control Extensions](#ship-control-extensions)
- [Control Ownership](#control-ownership)
- [World Access and Interaction Ownership](#world-access-and-interaction-ownership)
- [Camera Settings, Tracking, and Remote Sessions](#camera-settings-tracking-and-remote-sessions)
- [SCM Modes, Maps, and Additional Forces](#scm-modes-maps-and-additional-forces)
- [SCM Control Models and Tuning](#scm-control-models-and-tuning)
- [Route Traversal and Planning](#route-traversal-and-planning)
- [Docking, Traffic, and Logistics](#docking-traffic-and-logistics)
- [Chat, Titles, Names, and Seats](#chat-titles-names-and-seats)
- [Doors and Hanging Movement](#doors-and-hanging-movement)

## World Coordinates

A block on a moving body has a local position which can be very different from where the player sees it. Save its dimension, scope ID, and local block position together.

For an existing block entity, convert its centre and facing direction separately:

```java
var scope = WorldSpaces.containingId(machine);
var center = WorldSpaces.toWorldPosition(machine, machine.getBlockPos().getCenter());
var forward = WorldSpaces.toWorldDirection(machine, new Vec3(0, 0, -1));
```

Here `machine` is the live block entity. `scope` is null in the ordinary world. Positions include translation; directions only change orientation. Use `toLocalPosition`/`toLocalDirection` for the reverse conversion.

`WorldSpaces.distanceSquared` handles positions which may belong to moving spaces. Use a consistent coordinate frame for geometry rather than mixing a plot position with a world-space player position.

## Loaded Targets

Resolve a saved target in its recorded dimension, using its optional scope and local position:

```java
var target = WorldSpaces.find(level, scope, localPos,
        WorldSpaces.SearchMode.LOADED_EXACT);
if (target != null) {
    var center = WorldSpaces.toWorldPosition(target, target.getBlockPos().getCenter());
}
```

`level` is the level for the saved dimension. `LOADED_EXACT` stays within the requested scope and does not request missing chunks. A null result means the target is unavailable.

Use `isTargetLoaded`, `loadedBlockState`, or `loadedBlockEntity` for the corresponding loaded-only queries. The `ensure...Loaded` methods are for operations which deliberately request loading.

Resolve the target again before a delayed action. A saved reference can outlive the block, change dimensions, or become unloaded. Apply the host's range and access policy before changing it.

## Cameras and Raycasts

Implement `view.ViewSource` on an existing camera-capable block entity. Its main output is a `ViewPose`, containing a world position, quaternion orientation, and field of view in degrees:

```java
@Override public ViewPose viewPose(float partialTick) {
    return new ViewPose(WorldSpaces.toWorldPosition(this, lensPosition),
            worldOrientation, 70);
}
```

`lensPosition` is your local lens position; `worldOrientation` is its already transformed world orientation. The lens looks along local negative Z. Supply `isViewAvailable` and implement `controlView(panDelta, tiltDelta, zoomSteps)` around your camera's controls. The host applies control on the server.

Use `viewPose(partialTick, aspect)` when a tracking camera needs the capture's aspect ratio. `setViewControlled` lets it enter/leave exclusive mouse control.

Save and resolve a block camera reference:

```java
var reference = ViewReference.of(camera);
var saved = reference.toTag();
var source = reference.resolve(level);
```

`camera` is the loaded block entity providing the view. Store `saved` with the owning display/app. Use `ViewReference.fromTag` when reading it back; both loading and resolving can return null. A reference preserves dimension and moving scope.

To inspect blocks toward a position:

```java
var filter = new ViewRaycast.Filter(Set.of("blocks"), true);
var result = ViewRaycast.traceToward(level, start, target, 32, filter, null);
if (result.hit()) {
    var details = result.details(level);
}
```

`start` and `target` are world-space `Vec3` values. This traces up to 32 blocks in that direction. Pass their distance if the ray should stop at the target. The final argument is an optional excluded entity. Run world queries on the owning game thread.

The filter's boolean selects allow-list mode; false selects deny-list mode. Keep the mode with its entries, especially for an empty list.

`client.view.ViewFeedRenderer` draws references in GUI/world surfaces. `ViewCaptureProfile` bounds refresh rate and resolution. Release an inactive capture consumer so the camera is not rendered indefinitely. Camera visibility does not replace the server's interaction checks.

## Routes and Destinations

The `navigation` APIs supply route data for a controller or preview. They do not move the craft themselves.

Save a named destination into an existing `NavigationDestinations` value:

```java
destinations = destinations.save("Home", level.dimension().location(),
        new Vec3(32, 90, 16));
var saved = destinations.toTag();
```

Keep the returned value and persist its tag with your owner. `NavigationDestinations.fromTag` loads it again.

Build and sample a route through your authored world-space waypoints:

```java
var route = WaypointSpline.of(waypoints);
var preview = route.sample(2, 128);
```

`waypoints` is a `List<Vec3>`. This requests samples two blocks apart, capped at 128. Projection/lookahead results have a `found` flag; check it before using their positions. Keep progress with the live controller so a crossing route does not jump to an unrelated segment.

For background planning, `hologram.WorldSurveyApi.captureNavigation(level, center, chunkWidth)` captures terrain and moving-body observations on the server thread. Plan against the returned detached data, then revalidate against the live world before applying the route. This survey implementation uses the Sable-backed world feature.

## Ship Control Extensions

The `scm` registries let a Ship Control Module discover your actuators or delegate to your native autopilot.

Register a control-probe factory during common setup:

```java
ScmControlProbeRegistry.register(probeId, 100, (target, ctx) -> {
    if (!supported.test(target)) return List.of();
    return probeFactory.apply(target, ctx);
});
```

`probeId` is your namespaced registration ID. `supported` tests your target family; `probeFactory` creates its `ScmControlProbe` instances. The target can be null. `ctx` supplies the level, target, suggested local effect direction, and linked targets. Return no probes for unrelated blocks.

Implement the probe around the real control:

| Probe method | Supply |
| --- | --- |
| [adapterId](#api-table-0-adapterid) / [displayName](#api-table-0-displayname) | Stable adapter identity and a readable label. |
| [minControl](#api-table-0-mincontrol) / [maxControl](#api-table-0-maxcontrol) / [neutralControl](#api-table-0-neutralcontrol) | The actuator's native range and safe neutral value. |
| [apply](#api-table-0-apply) / [read](#api-table-0-read) | Apply a control and read its current response. |
| [localEffectPosition](#api-table-0-localeffectposition) / [localEffectDirection](#api-table-0-localeffectdirection) | Effect geometry in the target body's local frame. |
| [restore](#api-table-0-restore) | Restore the control state captured before probing. |
| [isAvailable](#api-table-0-isavailable) | Whether the current target can still be used. |

<a id="api-table-0-adapterid"></a>
<details>
<summary>adapterId — usage and parameters</summary>

Stable adapter identity distinguishes the probe family. Use your namespace and keep it independent from a translated display name.

```java
@Override public String adapterId() { return "yourmod:engine"; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-displayname"></a>
<details>
<summary>displayName — usage and parameters</summary>

Readable name appears in host calibration/control presentation. It does not replace stable target or adapter identity.

```java
@Override public String displayName() { return "Engine throttle"; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-mincontrol"></a>
<details>
<summary>minControl — usage and parameters</summary>

Lower bound uses the actuator’s actual native control units. Signed controls may use a negative minimum; do not assume every provider uses redstone strength.

```java
@Override public double minControl() { return 0; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-maxcontrol"></a>
<details>
<summary>maxControl — usage and parameters</summary>

Upper bound matches apply/read. This example is normalized throttle; a native rotational control may have a different domain.

```java
@Override public double maxControl() { return 1; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-neutralcontrol"></a>
<details>
<summary>neutralControl — usage and parameters</summary>

Return the actuator’s real neutral value. Neutral is distinct from restoring the state captured before calibration.

```java
@Override public double neutralControl() { return 0; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-apply"></a>
<details>
<summary>apply — usage and parameters</summary>

setThrottle is your real server-side DoubleConsumer setter. Apply the requested native control and preserve normal save/sync behaviour.

```java
@Override public void apply(double value) { setThrottle.accept(clampControl(value)); }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-read"></a>
<details>
<summary>read — usage and parameters</summary>

Return actual current speed/effect/activity from this actuator. Use the native units consistently with calibration and its declared force model.

```java
@Override public Reading read() { return new Reading(speed, measuredEffect, active); }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-localeffectposition"></a>
<details>
<summary>localEffectPosition — usage and parameters</summary>

forcePosition uses the target body’s local frame, not a root-world coordinate for a moving block.

```java
@Override public Vec3 localEffectPosition() { return forcePosition; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-localeffectdirection"></a>
<details>
<summary>localEffectDirection — usage and parameters</summary>

Return the effect axis in the same local frame as the position. Avoid applying translation when transforming a direction.

```java
@Override public Vec3 localEffectDirection() { return forceDirection; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-restore"></a>
<details>
<summary>restore — usage and parameters</summary>

Capture originalThrottle for this actuator before probing. Restore it after testing/cancellation instead of leaving a test command applied.

```java
@Override public void restore() { setThrottle.accept(originalThrottle); }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

<a id="api-table-0-isavailable"></a>
<details>
<summary>isAvailable — usage and parameters</summary>

Test the actual live supported target and any extra native availability requirements. An old saved target is not necessarily a current usable actuator.

```java
@Override public boolean isAvailable() { return !machine.isRemoved(); }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlProbe.java)

</details>

For example, the relevant methods in a throttle probe can use your actuator's existing setter:

```java
@Override public void apply(double control) {
    setThrottle.accept(clampControl(control));
}
@Override public void restore() {
    setThrottle.accept(originalThrottle);
}
```

`setThrottle` is a `DoubleConsumer` for that actuator and `originalThrottle` is captured before testing it. Keep state per actuator. If probes share one physical control, return the same `controlGroupId`. Use `hasForceModel`/`maximumForce` when the actuator supplies a known force in newtons.

Higher-priority factories run first. Only claim `suppressesFallbackProbes` when your probe fully handles that target.

To expose an existing autopilot, register its `ScmNavigationDelegateRegistry.Delegate`:

```java
ScmNavigationDelegateRegistry.register(pilotId, pilotDelegate);
```

`pilotDelegate.navigate(request)` receives the host, server level, body IDs, world target, maximum speed, and arrival tolerance. Return the state which describes what your pilot is doing:

| State | Meaning |
| --- | --- |
| [UNSUPPORTED](#api-scmnavigationdelegateregistry.state) | This pilot does not handle the request. |
| [ACTIVE](#api-scmnavigationdelegateregistry.state) | The pilot drives its own actuators; the host releases theirs. |
| [STEERING](#api-scmnavigationdelegateregistry.state) | The pilot publishes a wrench through [ScmWrenchSourceRegistry](#api-scmwrenchsourceregistry); the host still allocates it. |
| [ARRIVED](#api-scmnavigationdelegateregistry.state) | The requested destination has been reached. |

<a id="api-scmwrenchsourceregistry"></a>
<details>
<summary>ScmWrenchSourceRegistry — usage and parameters</summary>

Register your namespaced source once. The request supplies host, root body UUID, centre of mass, and tick; calculate returns a finite physical world-space Wrench about that centre. Return NONE outside your host family, and avoid adding gravity compensation twice.

```java
ScmWrenchSourceRegistry.register(sourceId, request ->
        supports.test(request.host()) ? calculate.apply(request)
                : ScmWrenchSourceRegistry.Wrench.NONE);
```

Calls and parameter types (`scm`):

```text
static synchronized void register(ResourceLocation id, Source source)
static Wrench sample(Request request)
Source.Wrench sample(Request request)
record Request(BlockEntity host, UUID rootSubLevelId, Vec3 centerOfMass, long tick)
record Wrench(boolean active, Vec3 force, Vec3 torque, Vec3 compensationForce, Set<String> rotationActions, Set<String> translationActions)
```

[Source: ScmWrenchSourceRegistry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmWrenchSourceRegistry.java)

</details>

<a id="api-scmnavigationdelegateregistry.state"></a>
<details>
<summary>ScmNavigationDelegateRegistry.State — usage and parameters</summary>

Use inside your delegate’s `navigate(Request request)` method. The predicates and consumer are your existing pilot callbacks. ACTIVE means your pilot owns native actuation; return STEERING instead when it publishes a wrench for the host to allocate. ARRIVED reports successful capture and UNSUPPORTED lets another provider handle the request. Implement `release(host)` to stop any retained pilot control.

```java
if (!supportsPilot.test(request)) return ScmNavigationDelegateRegistry.State.UNSUPPORTED;
if (atTarget.test(request)) return ScmNavigationDelegateRegistry.State.ARRIVED;
drivePilot.accept(request);
return ScmNavigationDelegateRegistry.State.ACTIVE;
```

Calls and parameter types (`scm`):

```text
UNSUPPORTED
ACTIVE
STEERING
ARRIVED
```

[Source: ScmNavigationDelegateRegistry.State.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmNavigationDelegateRegistry.java)

</details>

Implement `release(host)` to stop the pilot when delegated control ends. A host using the registry must call `ScmNavigationDelegateRegistry.release(host)` when it stops or changes ownership.

## Control Ownership

An actuator/controller integration should respect the shared [ScmControlAuthorityApi](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlAuthorityApi.java) before applying commands. Renew the claim each server tick:

```java
var claim = ScmControlAuthorityApi.claim(level.getServer(), assemblyId,
        controllerId, 100, level.getGameTime());
if (claim.granted()) {
    applyCommands.run();
}
```

`assemblyId` and `controllerId` are stable UUIDs identifying the craft and controller; `applyCommands` is the current tick's control work. Higher priorities win. Use priorities consistently across your controller system. The default lease is two ticks.

Release it when the controller stops:

```java
ScmControlAuthorityApi.release(level.getServer(), assemblyId, controllerId);
```

## World Access and Interaction Ownership

`access.WorldAccessPolicy` asks registered policies before reading or changing world content. In a server action with an already resolved target:

```java
boolean allowed = WorldAccessPolicy.canAccessLocal(player, level, scope, localPos);
```

`level` is the target dimension's server level and `scope`/`localPos` identify its actual block space. Use `canAccess` for that method's world-position form; do not pass a local plot coordinate as an ordinary world point. An allowed policy result does not replace the host's checks for reach, target type, or the action being requested.

Register your own `WorldAccessPolicy.Provider` when your feature owns an access rule. Implement both `canAccess` and `unclaimed` consistently. A permissive provider must not be used to erase another provider's denial.

`scm.ShipPermissionManager` saves ship ownership and action permissions independently of loaded blocks. It binds connected body IDs to one ship identity, exposes the owner/member list, and validates permission edits against the acting player:

```java
var permissions = ShipPermissionManager.get(server);
boolean allowed = permissions.allows(scope, player.getUUID(), ShipPermission.INTERACT);
```

Check whether the host's permission feature is enabled as appropriate. `claim/unclaim`, `bind/syncBindings`, and `transferOwnership` manage identity; `set`, `setPublic`, and `setOpen` change a validated owner's policy. Use the enum matching the action, such as interaction, graph editing, placing, destroying, or storing. A device-level access rule can be more specific than a ship-level interaction grant.

`access.ProtectionBypass` retains an explicit operator bypass only for the current player session. It checks the required permission level; it is not a saved owner field or a default addon permission.

Preserve the authenticated player origin when a synchronous action produces downstream writes:

```java
InteractionContext.run(InteractionOrigin.of(player), applyWrites);
```

`applyWrites` is the normal validated write operation. `InteractionOrigin` contains value data rather than retaining the live player. `runOutput/runOutputs` associate origin with particular graph outputs. This context is scoped to the synchronous call; capture an intended value explicitly before queuing later work.

`TaggedToolAccess` shares eligibility for item-tag tools and an optional empty-hand fallback. `BlockInteractionTracker` records interaction transitions, while `SlotInteractionLayout` and `SlottedInventoryInspection` share slot hit-testing. Use the same eligibility/geometry on the client and authoritative server path.

## Camera Settings, Tracking, and Remote Sessions

[ViewSource](../src/main/java/com/rieno/gadgetsandgizmos/lib/view/ViewSource.java) supplies a pose. Add the narrower contracts your camera actually supports:

| View contract | Supply |
| --- | --- |
| [ControlledViewSource](#api-controlledviewsource) | Read/apply [ViewControlState](#api-viewcontrolstate) settings. |
| [RaycastViewSource](#api-raycastviewsource) | Explicit server sensor ray plus interaction range/filter. |
| [GraphViewSource](#api-graphviewsource) | Configure sensor sampling, rig mode, framing, tracking/lock, and typed output ports. |
| [PredictedViewSource](#api-predictedviewsource) | A separate first-person predicted aim without mutating replicated camera state or other captured feeds. |

<a id="api-controlledviewsource"></a>
<details>
<summary>ControlledViewSource — usage and parameters</summary>

The camera implements this in addition to ViewSource. Read current settings for UI; apply only validated settings through an authorized server action. This setter is not a client-side permission bypass.

```java
ViewControlState current = camera.viewControlState();
camera.applyViewSettings(requested);
```

Calls and parameter types (`view`):

```text
public interface ControlledViewSource extends ViewSource
ViewControlState viewControlState()
void applyViewSettings(ViewControlState state)
```

[Source: ControlledViewSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/view/ControlledViewSource.java)

</details>

<a id="api-viewcontrolstate"></a>
<details>
<summary>ViewControlState — usage and parameters</summary>

Constructor selects rig mode, FOV in degrees, flashlight, automatic tracking, and target lock. Keep state with the authoritative camera; fromTag reads the same saved/network representation.

```java
var state = new ViewControlState(ViewRig.Mode.MANUAL, 70, false, true, false);
CompoundTag saved = state.toTag();
```

Calls and parameter types (`view`):

```text
record ViewControlState(ViewRig.Mode mode, double fov, boolean flashlight, boolean autoTracking, boolean lockTarget)
ViewControlState(ViewRig.Mode mode, double fov, boolean flashlight)
ViewControlState(ViewRig.Mode mode, double fov, boolean flashlight, boolean autoTracking)
CompoundTag toTag()
static ViewControlState fromTag(CompoundTag tag)
```

[Source: ViewControlState.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/view/ViewControlState.java)

</details>

<a id="api-raycastviewsource"></a>
<details>
<summary>RaycastViewSource — usage and parameters</summary>

Call on the owning server thread after resolving an available source. Its interactionRange/filter specify the permitted sensor interaction. A returned hit is observation; normal target/reach/access validation still applies.

```java
ViewRaycast.Result hit = camera.castViewRay();
```

Calls and parameter types (`view`):

```text
public interface RaycastViewSource extends ViewSource
ViewRaycast.Result castViewRay()
default double interactionRange()
default ViewRaycast.Filter interactionFilter()
```

[Source: RaycastViewSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/view/RaycastViewSource.java)

</details>

<a id="api-graphviewsource"></a>
<details>
<summary>GraphViewSource — usage and parameters</summary>

Length is blocks, count is the requested sampling value, filter is the shared ray filter, and pan/tilt follow the rig’s angle convention. Last booleans enable tracking/lock. Dispatch on the server through the camera’s normal settings path and use declared output port IDs.

```java
camera.configure(32, 4, filter, ViewRig.Mode.MANUAL,
        ViewRig.Orientation.LOCAL, pan, tilt, true, false);
GraphValue result = camera.graphValue(portId);
```

Calls and parameter types (`view`):

```text
public interface GraphViewSource extends ControlledViewSource, RaycastViewSource
void configure(double length, double count, ViewRaycast.Filter filter, ViewRig.Mode mode, ViewRig.Orientation orientation, double pan, double tilt, boolean autoTracking, boolean lockTarget)
GraphValue graphValue(String port)
ViewReference viewReference()
default net.minecraft.nbt.CompoundTag displayFrame()
```

[Source: GraphViewSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/view/GraphViewSource.java)

</details>

<a id="api-predictedviewsource"></a>
<details>
<summary>PredictedViewSource — usage and parameters</summary>

Use for local first-person presentation. The predicted aim is separate from replicated camera state and other consumers’ feeds; send validated input through the host rather than saving this client prediction as authority.

```java
var predicted = camera.predictViewAim(camera.viewAim(), panDelta, tiltDelta, zoomSteps);
ViewPose pose = camera.viewPose(partialTick, predicted);
```

Calls and parameter types (`view`):

```text
public interface PredictedViewSource extends ViewSource
ViewRig.State viewAim()
ViewPose viewPose(float partialTick, ViewRig.State aim)
default ViewRig.State predictViewAim(ViewRig.State aim, double pan, double tilt, double zoom)
```

[Source: PredictedViewSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/view/PredictedViewSource.java)

</details>

`ViewTransforms.position/orientation` transforms a mounted local lens using the current client/server pose. Use it when an interpolated view is needed; `WorldSpaces` is the common world-query boundary.

`ViewRig` retains pan/tilt/FOV. Call `turn`/`zoom` for input or `aim/track` for an explicit target; save/restore its `State`. `ViewRig.Mode` selects locked, sentry, or manual behaviour and `Orientation` distinguishes local/global mounting frames.

For target tracking, `ViewTrackingTargets.acquire/coneHits/hits` obtains live candidate bounds. `ViewTargetLock.update` selects/re-resolves an identity; clear it when the source/owner changes. `ViewTargetFraming.aim/fit` aims at and fits actual bounds for the capture's aspect ratio. An absent target should not leave a stale block/entity reference treated as live.

`ViewRaySampler` shares a bounded sensor sample for the live lens, and `ViewRayBudget.next` spreads a rate across ticks. `GraphViewFilters` and `GraphViewControls` share the graph-facing filter/settings representation.

Open a full remote session from an authorized server action:

```java
boolean opened = RemoteViewSessions.open(player, reference);
```

The player/reference come from your validated host request. The session retains server ownership and locks the relevant local controls while viewing. `source`, `isLocked`, `raycast`, `interact`, and `close` expose its current flow. The library handles the registered payloads; an addon does not need to register a second remote-view protocol.

`ViewControlSessions.apply` arbitrates a short control lease for a permitted source. `ViewControlAction.apply` selects an explicit action; `ViewControlInput.valid/settings` validates motion and optional absolute settings. Stop/release the lease when your host stops controlling that source.

`ViewInteractionTargets` lets a projected control supply its own picking geometry without adding a physical collider. A picker returns a target reference, hit position/face/distance, and whether it uses the normal block interaction path. `ViewInteractionRestrictions` still enforces server rules on the requested interaction.

`ViewSourceBindings` retains named cameras across dimensions. `ViewBodyAnchor` retains a world or moving anchor for an entity. `ViewfinderPreferences` stores presentation choices independently from the camera's authoritative settings.

On the client, `RemoteViewClient` supplies current source/pose and buffered turn/zoom/exit. `ViewFeedGrid` selects multiple feeds, `ViewFeedControls`/`ViewControlPanel` supplies shared interactive controls, and `ViewfinderOverlay` supplies the frame/grid. Use the returned control callbacks rather than editing a remote camera's client block entity directly.

`ViewCaptureDemand` merges current-frame consumers, `ViewCaptureProfile` bounds their quality, and `ViewCaptureBudget`/`ViewRefreshBudget` bound aggregate work. Renew demand only while visible; a departed high-quality consumer must stop forcing its capture cost on the remaining feeds.

## SCM Modes, Maps, and Additional Forces

[ScmControlMode](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlMode.java) is the library extension point for a new vehicle navigation behaviour. Register a mode during setup:

```java
ScmControlModeRegistry.register(mode);
```

`mode` supplies a stable namespaced `id`, display name, availability, and `navigate(ControlInput)`. `bind(host)` can return a per-host instance when the mode needs retained state. A shared registered mode must not put one craft's mutable PID/history into another craft's control loop.

`ControlInput` contains world position/velocity/angular velocity, craft axes, target/path direction, accumulated error, target speed/tolerance, clearance, and movement policy. `ControlOutput` returns physical world-space force and torque plus gravity compensation, upright stabilization, drive direction, and independent drive strength. It does not contain left/right wheel input.

For example, the result at the end of your mode's `navigate` method can be:

```java
return new ScmControlMode.ControlOutput(force, torque, true, 0.5, 1, throttle);
```

`force`/`torque` are the calculated physical demands, and `throttle` is bounded 0 through 1. The host allocates those demands to mapped actuators and handles native handedness at its actuator boundary. `availableModes(host)` supplies the current selectable catalogue without deleting a saved mode ID when its feature is temporarily unavailable.

`ScmOrientation` defines orthogonal local forward/up/right axes and converts between the authored craft frame and body frame. `ScmGeometryFrame` retains a rigid origin/axes. Keep map and actuator geometry in the frame expected by the contract.

`ScmMapCompositionApi.compose(primary, attached, connectedBodyIds)` selects fragments and reports ownership, overlap, rejected fragments, and a fingerprint. Each `Fragment<T>` carries its identity, owning body, covered bodies, and your map value. Reconcile after topology changes; one overlapping actuator must not receive two independent owners' commands.

To add a physical demand while leaving actuator allocation with the SCM:

```java
ScmWrenchSourceRegistry.register(sourceId, request ->
        supportedHost.test(request.host()) ? wrench.apply(request)
                : ScmWrenchSourceRegistry.Wrench.NONE);
```

`sourceId` is your namespaced registration. `wrench` computes a finite world-space force/torque about `request.centerOfMass`. `Wrench.aboutCenter` translates torque between centres. Its compensation and action sets describe which parts are already accounted for, so the host can avoid double gravity compensation or competing rotation demands.

`ScmVectorAllocationRegistry` accepts an allocator for host/device families needing a custom constraint model. Its `supports` must be selective; `allocate` returns forces in the same order as the requested `Unit` list plus residual error. Batch support/apply lets related units be solved together. This is an extension contract; adapters for particular external propulsion mods are outside this guide.

`ScmSubLevelRelationRegistry` supplies the library's parent/child relation descriptions for custom connected mechanisms. Report only real supported links, using stable body IDs and source references. The common `connected`, `descendants`, and `orderedChain` functions operate on those value relations; native body discovery is separate.

## SCM Control Models and Tuning

These models let your own controller use the same control semantics as Gadgets & Gizmos without copying its SCM block entity.

| Control task | APIs |
| --- | --- |
| Position/velocity feedback | [ScmAdaptiveStateModel](#api-scmadaptivestatemodel), [ScmStateFeedback](#api-scmstatefeedback), [ScmLinearMotionFeedback](#api-scmlinearmotionfeedback). |
| Attitude and heading | [ScmAttitude](#api-scmattitude), [ScmAttitudeControl](#api-scmattitudecontrol), [ScmAngleControl](#api-scmanglecontrol), [ScmHeadingControl](#api-scmheadingcontrol). |
| Hover, braking, and speed | [ScmHoverControl](#api-scmhovercontrol), [ScmMotionDamping](#api-scmmotiondamping), [ScmNavigationSpeed](#api-scmnavigationspeed), [ScmSpeedControl](#api-scmspeedcontrol), [ScmSpeedLimit](#api-scmspeedlimit). |
| Ground/track steering | [ScmGroundSteering](#api-scmgroundsteering), [ScmTankSteering](#api-scmtanksteering), [ScmSteeringGeometry](#api-scmsteeringgeometry), [ScmSteeringMode](#api-scmsteeringmode). |
| Native pilot demand | [ScmPilotControl](#api-scmpilotcontrol), [ScmPilotNavigationMode](#api-scmpilotnavigationmode), [ScmPilotHeightControl](#api-scmpilotheightcontrol), [ScmPilotSpeedControl](#api-scmpilotspeedcontrol). |
| Jointed flight and legged movement | [ScmArticulatedFlightControl](#api-scmarticulatedflightcontrol), [ScmArticulatedIk](#api-scmarticulatedik), [ScmLeggedGait](#api-scmleggedgait), [ScmLeggedLocomotion](#api-scmleggedlocomotion), [ScmLocomotionFrame](#api-scmlocomotionframe). |
| Actuator planning | [ScmActuatorGeometry](#api-scmactuatorgeometry), [ScmThrustGeometry](#api-scmthrustgeometry), [ScmVectorThrustAllocator](#api-scmvectorthrustallocator), [ScmPrecisionAllocator](#api-scmprecisionallocator), [ScmSpeedGroupAllocator](#api-scmspeedgroupallocator). |
| Slow/rotary mechanisms | [ScmIntegratingControl](#api-scmintegratingcontrol), [ScmPoseControl](#api-scmposecontrol), [ScmRotaryAngles](#api-scmrotaryangles). |
| Authority and axes | [ScmControlPriority](#api-scmcontrolpriority), [ScmControlAxes](#api-scmcontrolaxes), [ScmControlInputs](#api-scmcontrolinputs), [ScmCommandRouting](#api-scmcommandrouting), [ScmControlInfluenceGraph](#api-scmcontrolinfluencegraph). |
| Propulsion/vehicle classification | [ScmPropulsionAvailability](#api-scmpropulsionavailability), [ScmBuoyancyControl](#api-scmbuoyancycontrol), [ScmVehicleClassifier](#api-scmvehicleclassifier), [ScmFlightBehavior](#api-scmflightbehavior). |
| Docking phase policy | [ScmDockingNavigation](#api-scmdockingnavigation), [ScmDockingOrientation](#api-scmdockingorientation), [ScmDockingCollisionPolicy](#api-scmdockingcollisionpolicy). |
| Status and scale | [ScmControlTelemetry](#api-scmcontroltelemetry), [AutopilotDebugSnapshot](#api-autopilotdebugsnapshot), [ScmCapacity](#api-scmcapacity). |

<a id="api-scmadaptivestatemodel"></a>
<details>
<summary>ScmAdaptiveStateModel — usage and parameters</summary>

Actuators describe available linear/angular acceleration and trim. Tick seconds defines the control cadence; tolerances match the intended physical feedback. Check available() and keep per-host PID history separate from shared model data.

```java
var model = ScmAdaptiveStateModel.sample(actuators, 0.05, linearTolerance, angularTolerance);
Vec3 demand = model.linearFeedback(positionError, velocity);
```

Calls and parameter types (`scm`):

```text
static List<Actuator> forceActuators(ScmPrecisionAllocator.Unit unit, double mass, com.rieno.gadgetsandgizmos.lib.physics.SableAssemblyDynamicsApi.Tensor inverseInertia, double trim)
static ScmAdaptiveStateModel sample(List<Actuator> actuators, double tickSeconds, double linearTolerance, double angularTolerance, double characteristicLength)
static ScmAdaptiveStateModel sample(List<Actuator> actuators, double tickSeconds, double linearTolerance, double angularTolerance)
boolean available()
double[][] stateMatrix()
double[][] inputMatrix()
double authority(Vec3 axis, boolean angular, boolean positive)
void setActuatorLag(double seconds)
double actuatorLag()
Response feedback(Vec3 axis, boolean angular, double error, double rate)
Response feedback(Vec3 axis, boolean angular, double error, double rate, ScmPidController controller)
Response feedback(Vec3 axis, boolean angular, double error, double rate, double strength)
Response feedback(Vec3 axis, boolean angular, double error, double rate, double strength, ScmPidController controller)
double velocityFeedback(Vec3 axis, boolean angular, double desiredRate, double rate, double tolerance)
double velocityFeedback(Vec3 axis, boolean angular, double desiredRate, double rate, double tolerance, ScmPidController controller)
Vec3 linearFeedback(Vec3 error, Vec3 velocity)
Vec3 linearVelocityFeedback(Vec3 desired, Vec3 velocity, double tolerance)
Vec3 angularFeedback(Vec3 error, Vec3 rate)
Vec3 angularFeedback(Vec3 error, Vec3 rate, double strength)
Vec3 angularFeedback(Vec3 error, Vec3 rate, ScmPidController controller)
Vec3 angularFeedback(Vec3 error, Vec3 rate, double strength, ScmPidController controller)
Vec3 linearFeedback(Vec3 error, Vec3 rate, ScmPidController controller)
record Actuator(Vec3 linearAcceleration, Vec3 angularAcceleration, double trim)
record Response(double acceleration, double firstPole, double secondPole, double positiveAuthority, double negativeAuthority)
```

[Source: ScmAdaptiveStateModel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmAdaptiveStateModel.java)

</details>

<a id="api-scmstatefeedback"></a>
<details>
<summary>ScmStateFeedback — usage and parameters</summary>

Response is seconds. Error/rate use one physical axis and consistent position/velocity units; returned acceleration is a demand, not a direct body pose edit. Bound/apply it through actual actuator authority.

```java
var gains = ScmStateFeedback.lqrForResponse(responseSeconds);
double acceleration = ScmStateFeedback.acceleration(error, rate, gains);
```

Calls and parameter types (`scm`):

```text
static Gains lqr(double positionWeight, double rateWeight, double effortWeight)
static Gains lqrForResponse(double responseSeconds)
static Gains ackermann(double firstPole, double secondPole)
static Gains conjugatePoles(double real, double imaginary)
static double acceleration(double error, double rate, Gains gains)
static double velocityAcceleration(double desiredVelocity, double velocity, double responseSeconds)
static double recoveryAcceleration(double error, double rate, double strength, double tickSeconds)
static double delayedRecoveryAcceleration(double error, double rate, double strength, double tickSeconds, double responseTimeSeconds)
static double recoveryAcceleration(double error, double rate, double strength, double tickSeconds, double positiveAuthority, double negativeAuthority)
static double recoveryVelocityAcceleration(double desiredRate, double rate, double strength, double tickSeconds)
record Gains(double position, double rate)
```

[Source: ScmStateFeedback.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmStateFeedback.java)

</details>

<a id="api-scmlinearmotionfeedback"></a>
<details>
<summary>ScmLinearMotionFeedback — usage and parameters</summary>

Retain one feedback instance per controlled body. Positions and velocities are world-space, tickSeconds describes samples, and gameTick orders them. Reset after a teleport/body/frame change.

```java
Vec3 measured = feedback.sample(gameTick, worldPosition, solverVelocity, 0.05);
```

Calls and parameter types (`scm`):

```text
Vec3 sample(long tick, Vec3 position, Vec3 velocity, double tickSeconds)
void reset()
```

[Source: ScmLinearMotionFeedback.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmLinearMotionFeedback.java)

</details>

<a id="api-scmattitude"></a>
<details>
<summary>ScmAttitude — usage and parameters</summary>

Body rotation is a quaternion; craftFrame is the configured ScmOrientation. Returned pitch/yaw/roll follow the library craft convention rather than raw model Euler axes.

```java
ScmAttitude angles = ScmAttitude.measure(bodyRotation, craftFrame);
```

Calls and parameter types (`scm`):

```text
record ScmAttitude(double pitch, double yaw, double roll)
static ScmAttitude measure(Quaterniondc bodyRotation, ScmOrientation frame)
```

[Source: ScmAttitude.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmAttitude.java)

</details>

<a id="api-scmattitudecontrol"></a>
<details>
<summary>ScmAttitudeControl — usage and parameters</summary>

Capture at accepted hold activation, then retain target. Current rotation/frame/angular velocity share the body/world convention expected by the controller. Sampling computes feedback and leaves actual force application to the host.

```java
var target = ScmAttitudeControl.capture(bodyRotation, craftFrame);
var feedback = ScmAttitudeControl.sample(target, bodyRotation, craftFrame, angularVelocity);
```

Calls and parameter types (`scm`):

```text
static Target capture(Quaterniondc bodyRotation, ScmOrientation frame)
static Target resolve(Target captured, List<ScmAngleControl.Hold> angles)
static Feedback sample(Target target, Quaterniondc bodyRotation, ScmOrientation frame, Vec3 angularVelocity)
record Target(Vec3 forward, Vec3 up)
record Feedback(Vec3 errorRadians, Vec3 rateRadians)
```

[Source: ScmAttitudeControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmAttitudeControl.java)

</details>

<a id="api-scmanglecontrol"></a>
<details>
<summary>ScmAngleControl — usage and parameters</summary>

Axis/reference are the nested declared enums; target explicitly uses degrees. Capture the requested axis without claiming the other axes. Feed current rotation/rate into sample and combine with the host’s authority policy.

```java
var hold = ScmAngleControl.capture(axis, targetDegrees, reference,
        bodyRotation, craftFrame);
```

Calls and parameter types (`scm`):

```text
static Hold capture(Axis axis, double targetDegrees, Reference reference, Quaterniondc bodyRotation, ScmOrientation frame)
static Feedback sample(Axis axis, double targetDegrees, Quaterniondc bodyRotation, ScmOrientation frame, Vec3 angularVelocity)
Mode: FREE, ANGLE
Reference: NORTH_RELATIVE, CURRENT_VECTOR
Axis: PITCH, YAW, ROLL
Hold.Reference reference()
Hold.Axis axis()
Hold.Quaterniond baselineRotation()
Hold.Quaterniond targetRotation(Quaterniondc craftRotation)
Hold.Feedback sample(Quaterniondc bodyRotation, ScmOrientation frame, Vec3 angularVelocity)
Hold.CompoundTag toTag()
Hold.static Optional<Hold> fromTag(CompoundTag tag)
record Feedback(Vec3 axis, double errorRadians, double rateRadians)
```

[Source: ScmAngleControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmAngleControl.java)

</details>

<a id="api-scmheadingcontrol"></a>
<details>
<summary>ScmHeadingControl — usage and parameters</summary>

Retain the heading controller per live craft. Forward/heading are directions in the same world frame and yawRate is current angular rate. The retained branch prevents a directly opposing heading from flickering between turn directions.

```java
double error = headingControl.yawError(forward, targetHeading, yawRate);
```

Calls and parameter types (`scm`):

```text
static double yawError(Vec3 forward, Vec3 heading, double yawRate)
```

[Source: ScmHeadingControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmHeadingControl.java)

</details>

<a id="api-scmhovercontrol"></a>
<details>
<summary>ScmHoverControl — usage and parameters</summary>

Velocity/support direction use one world frame, strength is the supported control fraction, and timestep is seconds. This arrests vertical movement without capturing an arbitrary height or braking horizontal travel.

```java
Vec3 recovery = ScmHoverControl.verticalRecovery(velocity, supportUp, strength, 0.05);
```

Calls and parameter types (`scm`):

```text
static Vec3 descentRecovery(Vec3 velocity, Vec3 supportDirection, double strength, double tickSeconds)
static Vec3 verticalRecovery(Vec3 velocity, Vec3 supportDirection, double strength, double tickSeconds)
static Vec3 verticalRecovery(Vec3 velocity, Vec3 supportDirection, double strength, double tickSeconds, ScmPidController controller)
```

[Source: ScmHoverControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmHoverControl.java)

</details>

<a id="api-scmmotiondamping"></a>
<details>
<summary>ScmMotionDamping — usage and parameters</summary>

Inputs are current physical linear/angular velocity and normalized strength. The result requests counter-acceleration; the host allocates it instead of setting position/velocity directly.

```java
var demand = ScmMotionDamping.stop(velocity, angularVelocity, strength);
```

Calls and parameter types (`scm`):

```text
static Demand stop(Vec3 velocity, Vec3 angularVelocity, double strength)
static Vec3 stopLinear(Vec3 velocity, double strength)
static Vec3 holdYaw(Vec3 angularVelocity, Vec3 up, double strength)
static Vec3 stopLinear(Vec3 velocity, double strength, double tickSeconds)
static Vec3 stopLinear(Vec3 velocity, double strength, double tickSeconds, ScmPidController controller)
static Vec3 holdYaw(Vec3 angularVelocity, Vec3 up, double strength, double tickSeconds)
static Vec3 holdYaw(Vec3 angularVelocity, Vec3 up, double strength, double tickSeconds, ScmPidController controller)
static double yawRate(Vec3 angularVelocity, Vec3 up)
static Vec3 holdYaw(Vec3 angularVelocity, Vec3 up, Vec3 currentForward, Vec3 targetForward, double strength)
static double yawError(Vec3 currentForward, Vec3 targetForward, Vec3 up)
record Demand(Vec3 acceleration, Vec3 angularAcceleration)
```

[Source: ScmMotionDamping.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmMotionDamping.java)

</details>

<a id="api-scmnavigationspeed"></a>
<details>
<summary>ScmNavigationSpeed — usage and parameters</summary>

Fraction is requested cruise fraction, distances are blocks, response seconds sets approach, and braking authority uses physical acceleration. The speed limit caps blocks/second independently of propulsion control.

```java
double speed = ScmNavigationSpeed.requestedSpeed(fraction, distance,
        tolerance, responseSeconds, brakingAcceleration, speedLimit);
```

Calls and parameter types (`scm`):

```text
static double brakingAcceleration(@Nullable ScmAdaptiveStateModel model, Vec3 direction, double fallback)
static double requestedSpeed(double fraction, double distance, double tolerance, double responseSeconds, double brakingAcceleration)
static double requestedSpeed(double fraction, double distance, double tolerance, double responseSeconds, double brakingAcceleration, ScmSpeedLimit limit)
static double scanSpeed(@Nullable ScmAdaptiveStateModel model, Vec3 direction, double actualSpeed, double tickSeconds)
```

[Source: ScmNavigationSpeed.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmNavigationSpeed.java)

</details>

<a id="api-scmspeedcontrol"></a>
<details>
<summary>ScmSpeedControl — usage and parameters</summary>

Clearances/range use blocks and speed/acceleration use the host’s physical time units. The helper bounds travel using actual scan coverage; an unobserved route is not unlimited clear space.

```java
double speed = ScmSpeedControl.scannedSafeSpeed(clearance, scanRange,
        requestedSpeed, minimumClearance, responseSeconds, brakingAcceleration);
```

Calls and parameter types (`scm`):

```text
static double percentage(double val)
static double scannedSafeSpeed(double clearance, double scanRange, double requestedSpeed, double minimumClearance, double responseSeconds, double brakingAcceleration)
static double propulsionRequest(double val)
static int quantizedSignal(double level, int maximumSignal)
static int quantizedSignal(double level, int maximumSignal, int prevSignal, double hysteresis)
static Demand plan(Request request)
static Demand planSpeedGroup(Request request)
static double accelerationSetpoint(double acceleration, double sustainingPower)
static double accelerationSignal(double acceleration, double deceleration, double brake)
static double accelerationSignal( double acceleration, double deceleration, double brake, double sustainingPower )
static double collisionLookahead( double actualSpeed, double minimumClearance, double responseSeconds, double brakingAcceleration, double minimumRange )
static double safeSpeed( double clearance, double minimumClearance, double responseSeconds, double brakingAcceleration )
static double stoppingSpeed( double distance, double tolerance, double responseSeconds, double brakingAcceleration )
static double captureApproachSpeed( double distance, double tolerance, double responseSeconds, double brakingAcceleration, double minimumApproachSpeed )
record Request( double actualSpeed, double permittedSpeed, double maximumSpeed, double maximumDrive, double responseSeconds )
record Demand( double acceleration, double deceleration, double brake )
```

[Source: ScmSpeedControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmSpeedControl.java)

</details>

<a id="api-scmspeedlimit"></a>
<details>
<summary>ScmSpeedLimit — usage and parameters</summary>

The constructor is blocks per second. Use enabled/cap/percentage consistently with navigation and its acceleration limiter; it is a persistent physical ceiling rather than throttle percentage.

```java
var limit = new ScmSpeedLimit(12);
double speed = limit.cap(requestedSpeed);
```

Calls and parameter types (`scm`):

```text
record ScmSpeedLimit(double blocksPerSecond)
boolean enabled()
double cap(double speed)
double percentage(double fraction, double unrestrictedSpeed)
Vec3 limitAcceleration(Vec3 velocity, Vec3 acceleration, double tickSeconds, double responseSeconds)
public static final ScmSpeedLimit UNLIMITED
```

[Source: ScmSpeedLimit.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmSpeedLimit.java)

</details>

<a id="api-scmgroundsteering"></a>
<details>
<summary>ScmGroundSteering — usage and parameters</summary>

Retain the controller per vehicle. Heading error/curvature/rates follow the planner’s signed steering convention and timestep is seconds. Reset after the target/frame changes so an old opposing-turn choice is not reused.

```java
double steering = controller.update(headingError, pathCurvature, forwardSpeed,
        yawRate, feedForward, tickSeconds);
```

Calls and parameter types (`scm`):

```text
double update(double headingError, double curvature, double forwardSpeed, double yawRate, double steeringFeedForward, double tickSeconds)
void reset()
```

[Source: ScmGroundSteering.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmGroundSteering.java)

</details>

<a id="api-scmtanksteering"></a>
<details>
<summary>ScmTankSteering — usage and parameters</summary>

Inputs are normalized signed forward/right-turn requests. The returned demand coordinates differential drive; combine with the selected steering mode rather than independently commanding both sides from unrelated callbacks.

```java
var tracks = ScmTankSteering.demand(forwardInput, yawRightInput);
```

Calls and parameter types (`scm`):

```text
static boolean isConfigured(int longitudinalKineticGroups, int yawKineticGroups)
static Demand demand(double forward, double yawRight)
static double stableYaw(double yawRight)
static boolean isTurning(double yawRight)
record Demand(double forward, double yawRight)
```

[Source: ScmTankSteering.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmTankSteering.java)

</details>

<a id="api-scmsteeringgeometry"></a>
<details>
<summary>ScmSteeringGeometry — usage and parameters</summary>

All positions/directions share the craft frame. The selected mode and reverse flag choose its turning reference; use the same reference in route planning and physical steering.

```java
Vec3 reference = ScmSteeringGeometry.referencePosition(center, forward,
        actuatorPositions, steeringMode, reversing);
```

Calls and parameter types (`scm`):

```text
static Vec3 referencePosition(Vec3 center, Vec3 forward, List<Vec3> actuators, ScmSteeringMode mode, boolean reverse)
```

[Source: ScmSteeringGeometry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmSteeringGeometry.java)

</details>

<a id="api-scmsteeringmode"></a>
<details>
<summary>ScmSteeringMode — usage and parameters</summary>

Store the stable mode ID and use current feature availability for selection. Wheel geometry, longitudinal power cuts, and planning-steering conversion depend on this same mode; do not independently guess them from a label.

```java
ScmSteeringMode mode = ScmSteeringMode.fromId(savedId);
mode = mode.availableOrFallback(fallback);
```

Calls and parameter types (`scm`):

```text
FRONT_WHEEL
REAR_WHEEL
FOUR_WHEEL
TANK
RUDDER
CUSTOM
AUTO
String id()
String displayName()
static List<ScmSteeringMode> selections()
static List<ScmSteeringMode> availableSelections()
boolean isAvailable()
ScmSteeringMode availableOrFallback(ScmSteeringMode fallback)
static boolean isAvailableSelection(@Nullable String id)
static ScmSteeringMode fromId(@Nullable String id)
static boolean isSelection(@Nullable String id)
static ScmSteeringMode predict( boolean differentialDrive, int frontWheelBindings, int rearWheelBindings, int wheelCount, boolean yawControl )
boolean usesWheelGeometry()
double wheelDemand( double steeringDemand, double longitudinalPosition, double trailingPosition, double leadingPosition )
boolean cutsLongitudinalPower(double yawDemand)
double planningSteeringRadians(double physicalSteeringRadians)
```

[Source: ScmSteeringMode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmSteeringMode.java)

</details>

<a id="api-scmpilotcontrol"></a>
<details>
<summary>ScmPilotControl — usage and parameters</summary>

The compatible native pilot implements the probe contract as well. Physical force/torque demand is in the documented shared frame; its implementation translates to its native controls. Restore/release when your SCM claim ends.

```java
pilot.drive(worldForce, worldTorque);
pilot.restore();
```

Calls and parameter types (`scm`):

```text
public interface ScmPilotControl extends ScmControlProbe
void drive(Vec3 force, Vec3 torque)
default void drive(Vec3 force, Vec3 torque, boolean jump, boolean crouch)
default void drive(Command command)
default Profile profile()
static Input input(Vec3 force, Vec3 torque, Vec3 forward, Vec3 up)
record Profile(boolean canClimb, boolean canFly, boolean flying)
record Navigation(Vec3 offset, Vec3 velocity, double speed, double tolerance, boolean docking, boolean altitudeOnly)
record Command(Vec3 force, Vec3 torque, boolean jump, boolean crouch, boolean hover, @Nullable Navigation navigation, double maximumSpeed)
record Input(double forward, double strafe, double lift, double yaw, double pitch, double roll)
```

[Source: ScmPilotControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmPilotControl.java)

</details>

<a id="api-scmpilotnavigationmode"></a>
<details>
<summary>ScmPilotNavigationMode — usage and parameters</summary>

Predicate selects actual supported block-entity hosts; the function returns their ScmPilotControl.Profile. Register once under your namespace and keep mutable flight state in bound host instances.

```java
var mode = new ScmPilotNavigationMode(modeId, "Your vehicle",
        availableHost, profileForHost);
ScmControlModeRegistry.register(mode);
```

Calls and parameter types (`scm`):

```text
ScmPilotNavigationMode(ResourceLocation id, String name, Predicate<BlockEntity> available, Function<BlockEntity, ScmPilotControl.Profile> profiles)
ResourceLocation id()
String displayName()
boolean isAvailable(BlockEntity host)
ScmControlMode bind(BlockEntity host)
boolean usesGroundNavigation()
boolean usesSurfaceNavigation()
boolean avoidsWorldCollisions()
ControlOutput navigate(ControlInput input)
ControlOutput navigate(ControlInput input, Vec3 headingDirection)
```

[Source: ScmPilotNavigationMode.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmPilotNavigationMode.java)

</details>

<a id="api-scmpilotheightcontrol"></a>
<details>
<summary>ScmPilotHeightControl — usage and parameters</summary>

Error/tolerance use height blocks, measuredSpeed and limits use the native pilot’s intended speed units. Apply the bounded command through its native pilot path; direction(error,tolerance) supplies a simpler signed request.

```java
double command = ScmPilotHeightControl.velocity(heightError, measuredSpeed,
        tolerance, upwardLimit, downwardLimit);
```

Calls and parameter types (`scm`):

```text
static int direction(double error, double tolerance)
static double velocity(double error, double measuredSpeed, double tolerance, double upLimit, double downLimit)
```

[Source: ScmPilotHeightControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmPilotHeightControl.java)

</details>

<a id="api-scmpilotspeedcontrol"></a>
<details>
<summary>ScmPilotSpeedControl — usage and parameters</summary>

Retain speedControl per pilot. Gear speeds use the same physical units as requested/measured values. The boolean supplies bounded held-input duty rather than repeatedly switching to an invented analogue gear.

```java
if (gearSpeeds.length == 0) return;
int gear = ScmPilotSpeedControl.gear(requestedSpeed, gearSpeeds);
boolean held = speedControl.drive(gameTick, requestedSpeed, measuredSpeed, gearSpeeds[gear]);
```

Calls and parameter types (`scm`):

```text
static int gear(double requestedSpeed, double[] speeds)
boolean drive(long tick, double requestedSpeed, double measuredSpeed, double gearSpeed)
```

[Source: ScmPilotSpeedControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmPilotSpeedControl.java)

</details>

<a id="api-scmarticulatedflightcontrol"></a>
<details>
<summary>ScmArticulatedFlightControl — usage and parameters</summary>

Carriages describe the connected articulated assembly; demands use its shared physical frame. Per-carriage requests retain free-joint behaviour. Use allocate with current previous controls and validate before applying each native actuator result.

```java
var requests = ScmArticulatedFlightControl.requests(carriages, force, torque,
        holdingForce, tickSeconds, linearTolerance, angularTolerance);
```

Calls and parameter types (`scm`):

```text
static List<ScmPrecisionAllocator.Allocation> allocate( List<Carriage> carriages, List<Request> requests, List<double[]> previous, Vec3 cruiseDirection)
static List<ScmAdaptiveStateModel.Actuator> navigationActuators( List<Carriage> carriages, Vec3 holdingForce)
static List<Request> requests(List<Carriage> carriages, Vec3 requestedForce, Vec3 primaryTorque, Vec3 holdingForce, double tickSeconds, double linearTolerance, double angularTolerance)
static List<Request> requests(List<Carriage> carriages, List<Connection> connections, Vec3 requestedForce, Vec3 primaryTorque, Vec3 holdingForce, double tickSeconds, double linearTolerance, double angularTolerance)
static List<Request> requests(List<Carriage> carriages, List<Connection> connections, Vec3 requestedForce, Vec3 primaryTorque, Vec3 holdingForce, double tickSeconds, double linearTolerance, double angularTolerance, Vec3 targetUp)
record Carriage(UUID id, boolean primary, double mass, Tensor inertia, Vec3 center, Vec3 velocity, Vec3 angularVelocity, Vec3 up, List<ScmPrecisionAllocator.Unit> units)
record Request(UUID id, Vec3 force, Vec3 torque)
record Connection(UUID first, UUID second)
```

[Source: ScmArticulatedFlightControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmArticulatedFlightControl.java)

</details>

<a id="api-scmarticulatedik"></a>
<details>
<summary>ScmArticulatedIk — usage and parameters</summary>

End/target/joint positions share one frame. Joints retain real rotary axes/limits. Inspect the solution and apply bounded accepted angles through normal mechanisms; solving does not edit physics directly.

```java
var solution = ScmArticulatedIk.solve(endPosition, targetPosition, joints);
```

Calls and parameter types (`scm`):

```text
static Solution solve(Vec3 end, Vec3 target, List<Joint> joints)
static Vec3 forward(Vec3 end, List<Joint> joints, List<Double> angles)
static Joint restrictSwing(Joint joint, Vec3 child, Vec3 reference, double halfAngle)
static double preferredBendAngle(Vec3 hip, Vec3 knee, Vec3 end, Vec3 axis, Vec3 forward, double angle, double bend)
static double preferredBendAngle(Vec3 hip, Vec3 knee, Vec3 end, Vec3 axis, Vec3 up, Vec3 forward, double angle, double bend)
record Joint(Vec3 position, Vec3 axis, double angle, double minAngle, double maxAngle, double preferredAngle)
record Solution(List<Double> angles, Vec3 residual)
```

[Source: ScmArticulatedIk.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmArticulatedIk.java)

</details>

<a id="api-scmleggedgait"></a>
<details>
<summary>ScmLeggedGait — usage and parameters</summary>

Choose the declared gait ID and actual leg index/count. Phase/swingFraction feeds the common locomotion model; it does not create limbs or assume absent contacts are grounded.

```java
var gait = ScmLeggedGait.fromId(savedGait);
double phase = gait.phaseOffset(legIndex, legCount);
```

Calls and parameter types (`scm`):

```text
BIPED
TRIPED
QUADRUPED
PENTAPED
HEXAPOD
HEPTAPOD
OCTOPOD
CUSTOM
String id()
String displayName()
int legCount()
double swingFraction()
static List<ScmLeggedGait> selections()
static ScmLeggedGait fromId(@Nullable String id)
static boolean isSelection(@Nullable String id)
double phaseOffset(int index, int customLegCount)
```

[Source: ScmLeggedGait.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmLeggedGait.java)

</details>

<a id="api-scmleggedlocomotion"></a>
<details>
<summary>ScmLeggedLocomotion — usage and parameters</summary>

Input describes the requested body motion, limbs real configured kinematics, and contacts actual supported contact samples. Use the returned plan with physical limits/availability, retaining gait state through the longer overload when needed.

```java
var plan = ScmLeggedLocomotion.solve(input, limbs, contacts);
```

Calls and parameter types (`scm`):

```text
static Plan solve(Input input, Collection<Limb> limbs, Collection<Contact> contacts)
static Plan solve( Input input, Collection<Limb> limbs, Collection<Contact> contacts, BodyMotion bodyMotion, GaitState gaitState )
static Plan solve( Input input, Collection<Limb> limbs, Collection<Contact> contacts, BodyMotion bodyMotion, GaitState gaitState, Posture posture )
static JointAngles inverseKinematics(Limb limb, Vec3 footLocal)
static double ankleCompensation(JointAngles desired, JointAngles rest)
static RedundantIkSolution solveRedundantIk( Vec3 endEffectorPosition, Vec3 targetPosition, Collection<ArticulatedJoint> joints, double damping, double maximumDelta )
record Limb( String id, LimbKind kind, Vec3 hipPosition, Vec3 defaultFootPosition, double coxaLength, double upperLength, double lowerLength, double phaseOffset, double yawOffset, double hipOffset, double kneeOffset )
record ArticulatedJoint(Vec3 position, Vec3 axis, double weight, double maximumDelta)
record RedundantIkSolution(List<Double> jointDeltas, Vec3 residual)
LimbKind: LEG, ARM
record Input( Vec3 bodyPosition, Vec3 command, double yawDemand, double jumpDemand, double phase, double swingFraction, double stepLength, double clearance, double armSwing, double balanceGain )
record Posture(double crouchDemand, double jumpDemand, boolean airborne)
record BodyMotion(Vec3 localVelocity, double deltaSeconds)
GaitState.Limb referenceLimb(Limb limb)
GaitState.void clear()
GaitState.double advancePhase(double movementDemand, double deltaSeconds, double cyclesPerSecond)
record Contact(String limbId, boolean grounded, Vec3 position, Vec3 footPosition, boolean surfaceDetected)
record JointAngles(double yaw, double hip, double knee, double reach)
record LimbTarget( String limbId, Vec3 footPosition, JointAngles angles, double phase, boolean stance )
record Plan( Map<String, LimbTarget> targets, Vec3 balanceOffset, int supportCount, double supportMargin )
```

[Source: ScmLeggedLocomotion.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmLeggedLocomotion.java)

</details>

<a id="api-scmlocomotionframe"></a>
<details>
<summary>ScmLocomotionFrame — usage and parameters</summary>

Up/forward define an orthogonal gravity-aligned frame. Convert consistently for gait planning and back through toBody; do not mix local foot coordinates with world target positions.

```java
var frame = ScmLocomotionFrame.fromUpAndForward(gravityUp, forward);
Vec3 local = frame.toLocal(worldVector);
```

Calls and parameter types (`scm`):

```text
record ScmLocomotionFrame(Vec3 right, Vec3 up, Vec3 forward)
static ScmLocomotionFrame fromUpAndForward(Vec3 requestedUp, Vec3 requestedForward)
Vec3 toLocal(Vec3 vector)
Vec3 toBody(Vec3 vector)
```

[Source: ScmLocomotionFrame.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmLocomotionFrame.java)

</details>

<a id="api-scmactuatorgeometry"></a>
<details>
<summary>ScmActuatorGeometry — usage and parameters</summary>

Frame is the shared ScmGeometryFrame and rotation the sampled actuator pose. Points include translation; directions do not. Sampling geometry must not apply calibration/control to the physical provider.

```java
Vec3 point = ScmActuatorGeometry.position(frame, rotation, localPoint);
Vec3 direction = ScmActuatorGeometry.direction(frame, rotation, localDirection);
```

Calls and parameter types (`scm`):

```text
static Vec3 gimbalCoordinates(Vec3 forward, Vec3 force, double halfAngle)
static Vec3 position(ScmGeometryFrame frame, Quaterniondc rotation, Vec3 point)
static Vec3 direction(ScmGeometryFrame frame, Quaterniondc rotation, Vec3 direction)
static Quaterniond tiltDelta(Vec3 current, Vec3 target)
static Quaterniond tiltDelta(Vec3 neutral, Vec3 current, Vec3 target)
static Quaterniond rotaryDelta(Vec3 axis, double currentDegrees, double targetDegrees)
static Vec3 gimbalDirection(Vec3 forward, double x, double y, double halfAngleDegrees)
static double laggedThrottle(Vec3 requested, Vec3 actualDirection, double maxThrust)
static Vec3 slewCoordinates(Vec3 previous, Vec3 target, double maxStep, double smoothing)
```

[Source: ScmActuatorGeometry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmActuatorGeometry.java)

</details>

<a id="api-scmthrustgeometry"></a>
<details>
<summary>ScmThrustGeometry — usage and parameters</summary>

Full force and axis share one physical frame; cone explicitly uses degrees. Use projected authority when allocating a demand rather than assuming every engine can aim arbitrarily.

```java
double authority = ScmThrustGeometry.maximumProjection(fullForce, coneDegrees, axis);
```

Calls and parameter types (`scm`):

```text
static double maximumProjection(Vec3 force, double coneDegrees, Vec3 axis)
static List<Vec3> steeringForces(Vec3 force, double coneDegrees)
static double coneDegrees(double val)
```

[Source: ScmThrustGeometry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmThrustGeometry.java)

</details>

<a id="api-scmvectorthrustallocator"></a>
<details>
<summary>ScmVectorThrustAllocator — usage and parameters</summary>

Units describe physical actuators/force cones. Demands share their force/torque frame and true prioritizes torque. Inspect residual/ordered outputs before applying; solving is separate from native actuation and ownership.

```java
var result = ScmVectorThrustAllocator.allocate(units, force, torque, true);
```

Calls and parameter types (`scm`):

```text
static Result allocate(List<ScmPrecisionAllocator.Unit> units, Vec3 force, Vec3 torque, boolean prioritizeTorque)
static Result allocate(List<ScmPrecisionAllocator.Unit> units, Vec3 force, Vec3 torque, boolean prioritizeTorque, List<Vec3> previous)
static Result allocate(List<ScmPrecisionAllocator.Unit> units, Vec3 force, Vec3 torque, boolean prioritizeTorque, List<Vec3> previous, double lateralPenalty)
static Vec3 project(Vec3 force, Vec3 nominal, double coneDegrees)
record Result(List<Vec3> forces, double residual)
```

[Source: ScmVectorThrustAllocator.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmVectorThrustAllocator.java)

</details>

<a id="api-scmprecisionallocator"></a>
<details>
<summary>ScmPrecisionAllocator — usage and parameters</summary>

Units retain actual force/torque authority and positions. The helper converts normalized control demand into physical vectors without discarding small precision actuators; retain the same unit ordering through allocation.

```java
Vec3 force = ScmPrecisionAllocator.physicalForce(units, normalizedDemand);
Vec3 torque = ScmPrecisionAllocator.physicalTorque(units, normalizedRotation);
```

Calls and parameter types (`scm`):

```text
static Vec3 physicalForce(List<Unit> units, Vec3 demand)
static Vec3 physicalForce(List<Unit> units, Vec3 demand, Vec3 holdingForce)
static Vec3 physicalTorque(List<Unit> units, Vec3 demand)
static Vec3 normalizedAcceleration(List<Unit> units, Vec3 acceleration, double mass)
static Vec3 normalizedAcceleration(List<Unit> units, Vec3 acceleration, double mass, Vec3 holdingForce)
static Vec3 normalizedForce(List<Unit> units, Vec3 force)
static Vec3 normalizedTorque(List<Unit> units, Vec3 torque)
static Allocation allocate(List<Unit> units, Vec3 force, Vec3 torque, double[] previous)
static Allocation allocateCruise(List<Unit> units, Vec3 force, Vec3 torque, double[] previous)
static Allocation allocateCruise(List<Unit> units, Vec3 force, Vec3 torque, Vec3 travelDirection, double[] previous)
record Unit(Vec3 force, Vec3 torque, boolean precision, Vec3 momentArm, double coneDegrees)
record Allocation(double[] controls, boolean precisionOnly, double residual)
```

[Source: ScmPrecisionAllocator.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmPrecisionAllocator.java)

</details>

<a id="api-scmspeedgroupallocator"></a>
<details>
<summary>ScmSpeedGroupAllocator — usage and parameters</summary>

Influences describe independent positive speed groups, vectors are physical demands, and maximumPower bounds available effort. Returned indices follow the input group order; clamp/rate-control through the host before applying.

```java
double[] controls = ScmSpeedGroupAllocator.allocatePhysical(influences,
        force, torque, maximumPower);
```

Calls and parameter types (`scm`):

```text
static double[] allocatePhysical(List<Influence> influences, Vec3 force, Vec3 torque, double maximumPower)
static Vec3 normalizePhysicalForce(List<Influence> influences, Vec3 force)
static double regulatedControl(double prev, double requested, double maximumChange)
static double[] allocate(List<Influence> influences, Vec3 force, Vec3 torque, double maximumPower)
static double controlForEffort(List<Sample> samples, double effort)
record Influence(Vec3 force, Vec3 torque)
record Sample(double control, double effect)
```

[Source: ScmSpeedGroupAllocator.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmSpeedGroupAllocator.java)

</details>

<a id="api-scmintegratingcontrol"></a>
<details>
<summary>ScmIntegratingControl — usage and parameters</summary>

Retain integral per actuator. Signed demand, integration rate, leak, and proportional term follow this scalar control model. Reset on release/frame changes instead of carrying an old accumulated command into a new provider.

```java
integral = ScmIntegratingControl.integral(integral, demand, rate, leak);
double output = ScmIntegratingControl.output(integral, demand, proportional);
```

Calls and parameter types (`scm`):

```text
static double integral(double previous, double signedDemand, double rate)
static double integral(double previous, double signedDemand, double rate, double leak)
static double output(double integral, double signedDemand, double proportional)
static double signedIntegral(double previous, double signedDemand, double rate, double leak)
static double signedOutput(double integral, double signedDemand, double proportional)
```

[Source: ScmIntegratingControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmIntegratingControl.java)

</details>

<a id="api-scmposecontrol"></a>
<details>
<summary>ScmPoseControl — usage and parameters</summary>

Angles/speed explicitly use degrees and timestep seconds. The wrapped variant chooses the continuous rotary path; ordinary advance handles bounded nonwrapping motion.

```java
double next = ScmPoseControl.advanceWrapped(currentDegrees, targetDegrees,
        degreesPerSecond, tickSeconds);
```

Calls and parameter types (`scm`):

```text
static double advance(double current, double target, double degreesPerSecond, double tickSeconds)
static double advanceWrapped(double current, double target, double degreesPerSecond, double tickSeconds)
static SteeringPose steeringTarget(List<SteeringPose> poses, double demand)
record SteeringPose(double angleX, double angleZ, double yawResponse)
```

[Source: ScmPoseControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmPoseControl.java)

</details>

<a id="api-scmrotaryangles"></a>
<details>
<summary>ScmRotaryAngles — usage and parameters</summary>

Use the shared rotary angle convention on both values. The result chooses the equivalent turn near the retained reference; interval builds an allowed arc around that same branch before limiting a request.

```java
double continuous = ScmRotaryAngles.unwrapNear(sampledAngle, previousAngle);
```

Calls and parameter types (`scm`):

```text
static double wrap(double angle)
static double unwrapNear(double angle, double reference)
static Interval interval(double start, double width, double reference)
record Interval(double min, double max)
```

[Source: ScmRotaryAngles.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmRotaryAngles.java)

</details>

<a id="api-scmcontrolpriority"></a>
<details>
<summary>ScmControlPriority — usage and parameters</summary>

Request is physical force, action set names the primary controller’s claimed axes, and directions define the craft frame. Allocate only the remaining demand so altitude/navigation helpers do not compete with direct pilot rotation.

```java
Vec3 remaining = ScmControlPriority.remainingForce(request, primaryActions, forward, up);
```

Calls and parameter types (`scm`):

```text
static boolean isDirectRotation(String action)
static boolean navigationOwnsYaw(boolean groundVehicle, boolean requestedFinalHeading, boolean finalApproach, boolean assemblyTranslation)
static boolean navigationOwnsYaw(boolean groundVehicle, boolean requestedFinalHeading, boolean finalApproach, boolean assemblyTranslation, boolean followingSpline)
static Vec3 remainingForce(Vec3 request, Set<String> primary, Vec3 forward, Vec3 up)
static Vec3 remainingForce(Vec3 request, Vec3 controlledAxis)
static double uprightRecoveryStrength(double hoverStrength, double stabilizationStrength)
static Vec3 remainingTorque(Vec3 request, Set<String> primary, Vec3 forward, Vec3 up)
static Vec3 remainingAttitudeTorque(Vec3 request, Vec3 yawAxis)
static Vec3 remainingTorque(Vec3 request, Vec3 drivenTorque, Vec3 forward, Vec3 up)
static Vec3 withoutSharedCompensation(Vec3 request, Vec3 optionalCompensation, Vec3 primaryCompensation)
static ScmWrenchSourceRegistry.Wrench additionalWrench(ScmWrenchSourceRegistry.Wrench request, Vec3 primaryCompensation)
```

[Source: ScmControlPriority.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlPriority.java)

</details>

<a id="api-scmcontrolaxes"></a>
<details>
<summary>ScmControlAxes — usage and parameters</summary>

Torque and up share the physical frame. The reverse flag explicitly handles native steering handedness at the actuator boundary rather than negating unrelated orientation calculations.

```java
double yawRight = ScmControlAxes.yawRightDemand(torque, craftUp, reverseSteering);
```

Calls and parameter types (`scm`):

```text
static Vec3 uprightError(Vec3 up, Vec3 desiredUp, Vec3 forward)
static double yawRightDemand(Vec3 torque, Vec3 up, boolean reverseSteering)
static double wheelSteeringDemand(Vec3 torque, Vec3 up, boolean reverseSteering)
static double groundSteeringDemand( double headingError, double steeringFeedForward )
static double groundSteeringDemand( double headingError, double yawRate, double steeringFeedForward )
static double curvatureSteeringDemand(double curvature, double forwardSpeed, double yawRate, double steeringFeedForward)
static double routeSteeringDemand(double headingError, double curvature, double forwardSpeed, double yawRate, double steeringFeedForward)
static double groundRecoverySpeedLimit(double headingError, double requestedSpeed, double turningRadius, double lateralAcceleration)
static double slewSteering(double previous, double requested, double maximumChange)
static int steeringSignal(double demand, int maximumSignal)
static Vec3 yawTorque(Vec3 up, double rightDemand)
static double longitudinalDrive(Vec3 force, Vec3 forward, double travelDirection)
static double liftSelector(Vec3 correction, Vec3 physicalForce, Vec3 up, boolean regulatedSpeed)
static Vec3 withLiftSupport(Vec3 force, Vec3 gravityHold, Vec3 up)
static Vec3 withGravitySupport(Vec3 force, Vec3 gravityHold)
static java.util.Set<String> withSupportActions(java.util.Set<String> actions, Vec3 support, Vec3 up)
static java.util.Set<String> withSupportActions(java.util.Set<String> actions, Vec3 support, Vec3 forward, Vec3 up)
```

[Source: ScmControlAxes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlAxes.java)

</details>

<a id="api-scmcontrolinputs"></a>
<details>
<summary>ScmControlInputs — usage and parameters</summary>

Pass the unsigned scalar strength requested by the host. The result normalizes it without changing independent signed direction inputs; keep direction and effort separate.

```java
double strength = ScmControlInputs.strength(requested);
```

Calls and parameter types (`scm`):

```text
static double strength(double val)
```

[Source: ScmControlInputs.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlInputs.java)

</details>

<a id="api-scmcommandrouting"></a>
<details>
<summary>ScmCommandRouting — usage and parameters</summary>

Command type is the host’s current stable command ID. The booleans describe actual command/input ownership; use the shared policy so manual control and docking do not inherit an unrelated navigation avoidance flag.

```java
boolean avoid = ScmCommandRouting.allowsCollisionAvoidance(commandType,
        requestedAvoidance, scheduleControlled, manualControlActive);
```

Calls and parameter types (`scm`):

```text
static boolean allowsCollisionAvoidance( @Nullable String commandType, boolean requested, boolean scheduleControlled, boolean manualControlActive )
static boolean allowsCollisionAvoidance( @Nullable String commandType, boolean requested, boolean manualControlActive )
static boolean isActiveManualControl(@Nullable String commandType, double amount, double strength)
static boolean isActiveManualControl(@Nullable String commandType, double amount, double strength, boolean completed)
static boolean usesRecoveryStrength(@Nullable String commandType)
static boolean isMotionStop(@Nullable String commandType)
static Set<String> activeActions(@Nullable String commandType, boolean completed, Set<String> actions)
static boolean completesIntoHover(String type)
static boolean releasesArrivalHover(String type)
static boolean isManualControl(@Nullable String commandType)
static boolean isActiveRotation(String type, double amount, double strength, boolean angleHold)
static boolean supersededByMotionHold(String incoming, String active)
static boolean supersededByMotionHold(String incoming, boolean incomingAngleHold, String active, boolean activeAngleHold)
static boolean requiresAccelerationControl(@Nullable String commandType)
static double sustainingAccelerationPower( @Nullable String commandType, double propulsion, double strength )
public static final String ACCELERATION_ACTION
```

[Source: ScmCommandRouting.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmCommandRouting.java)

</details>

<a id="api-scmcontrolinfluencegraph"></a>
<details>
<summary>ScmControlInfluenceGraph — usage and parameters</summary>

Search operates on your host node type. Functions supply real neighbours and terminal/boundary tests; bounds are maximum nodes, work items per advance, and nanoseconds. Read outputs only according to finished/complete and do not traverse through another independent control.

```java
var search = new ScmControlInfluenceGraph.Search<>(start, neighbours,
        isActuator, isIndependentControl, 256);
search.advance(32, 1_000_000);
```

Calls and parameter types (`scm`):

```text
Search.Search(T start, Function<T, List<T>> neighbours, Predicate<T> actuator, Predicate<T> boundary, int maximumNodes)
Search.void advance(int maximumWork, long maximumNanos)
Search.boolean complete()
Search.boolean finished()
Search.List<T> outputs()
```

[Source: ScmControlInfluenceGraph.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlInfluenceGraph.java)

</details>

<a id="api-scmpropulsionavailability"></a>
<details>
<summary>ScmPropulsionAvailability — usage and parameters</summary>

Maximum thrust is physical force; pressure/efficiency use the provider’s normalized environment convention. The boolean indicates engines not limited by pressure. Use actual sampled conditions instead of name-based assumptions about a thruster.

```java
double force = ScmPropulsionAvailability.capacity(maximumThrust,
        airPressure, pressureIndependent, efficiency);
```

Calls and parameter types (`scm`):

```text
static double capacity(double maximumThrust, double airPressure, boolean pressureIndependent, double efficiency)
```

[Source: ScmPropulsionAvailability.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmPropulsionAvailability.java)

</details>

<a id="api-scmbuoyancycontrol"></a>
<details>
<summary>ScmBuoyancyControl — usage and parameters</summary>

Source samples available/current gas volume, force per volume, and local force geometry, and implements applyVolume/restore/availability. Register it through a probe factory; do not overwrite the native configured maximum volume during probing.

```java
var probe = new ScmBuoyancyControl("yourmod:gas", source);
```

Calls and parameter types (`scm`):

```text
ScmBuoyancyControl(String adapterId, Source source)
String adapterId()
String displayName()
boolean suppressesFallbackProbes()
boolean hasForceModel()
double minControl()
double maxControl()
boolean isAvailable()
double responseTimeSeconds()
void restore()
double maximumForce()
void apply(double control)
Reading read()
Vec3 localEffectDirection()
Vec3 localEffectPosition()
static double volumeShare(double maximum, double capacity, double totalMaximum)
record Sample(double availableVolume, double currentVolume, double forcePerVolume, Vec3 localDirection, Vec3 localPosition)
Source.Sample sample()
Source.void applyVolume(double volume)
Source.default double responseTimeSeconds()
```

[Source: ScmBuoyancyControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmBuoyancyControl.java)

</details>

<a id="api-scmvehicleclassifier"></a>
<details>
<summary>ScmVehicleClassifier — usage and parameters</summary>

Booleans reflect actual discovered capabilities. This is a conservative suggestion; preserve an explicit saved user mode and use isAvailableSelection before offering an unavailable feature.

```java
String suggested = ScmVehicleClassifier.suggest(hasWheels, hasLiftingSurfaces);
```

Calls and parameter types (`scm`):

```text
static String suggest(boolean wheels, boolean liftingSurfaces)
static boolean isGroundRunningGear(String blockPath)
static boolean isSelection(String selection)
static boolean isAvailableSelection(String selection)
static String suggestAvailable(boolean wheels, boolean liftingSurfaces)
```

[Source: ScmVehicleClassifier.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmVehicleClassifier.java)

</details>

<a id="api-scmflightbehavior"></a>
<details>
<summary>ScmFlightBehavior — usage and parameters</summary>

Store the stable authored behaviour ID; use the declared enum’s parsing/default contract below. Behaviour selects how navigation demand is interpreted independently of raw physical propulsion ownership.

```java
ScmFlightBehavior behavior = ScmFlightBehavior.fromId(savedBehavior);
```

Calls and parameter types (`scm`):

```text
DIRECT_VECTOR
PREFER_SHIP_DIRECTION
String id()
static List<String> ids()
static boolean isKnownId(@Nullable String id)
static ScmFlightBehavior fromId(@Nullable String id)
public static final ScmFlightBehavior DEFAULT
```

[Source: ScmFlightBehavior.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmFlightBehavior.java)

</details>

<a id="api-scmdockingnavigation"></a>
<details>
<summary>ScmDockingNavigation — usage and parameters</summary>

Target and basis use the actual connector’s world frame. The capture flag distinguishes direct final connector capture from transit to its entry; do not drop into docking merely because a distant route command finished.

```java
var parameters = ScmDockingNavigation.targetParameters(target, facing, up, capture);
```

Calls and parameter types (`scm`):

```text
static Map<String, Double> targetParameters(Vec3 target, Vec3 facing, Vec3 up, boolean capture)
static boolean entryTransitReached(boolean commandComplete, boolean entryOverlaps)
public static final double ENTRY_TOLERANCE
```

[Source: ScmDockingNavigation.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmDockingNavigation.java)

</details>

<a id="api-scmdockingorientation"></a>
<details>
<summary>ScmDockingOrientation — usage and parameters</summary>

Directions share world space and roll step is degrees. The result compares permitted connector orientation rather than choosing a new target from a rendered client preview.

```java
Vec3 error = ScmDockingOrientation.alignmentError(facing, up,
        dockFacing, dockUp, rollStepDegrees);
```

Calls and parameter types (`scm`):

```text
static Vec3 alignedDirection(Vec3 direction, Vec3 facing, Vec3 up, Vec3 targetFacing, Vec3 targetUp, double rollStepDegrees)
static Vec3 alignmentError(Vec3 facing, Vec3 up, Vec3 targetFacing, Vec3 targetUp, double rollStepDegrees)
static Vec3 nearestTargetUp(Vec3 facing, Vec3 up, Vec3 targetFacing, Vec3 targetUp, double rollStepDegrees)
static Vec3 alignedDirection(Vec3 direction, Vec3 facing, Vec3 up, Vec3 targetFacing, Vec3 targetUp)
static Vec3 alignmentError(Vec3 facing, Vec3 up, Vec3 targetFacing, Vec3 targetUp)
static double score(Vec3 connectorFacing, Vec3 connectorUp, Vec3 shipUp, Vec3 targetFacing, Vec3 targetUp)
static Vec3 facingError(Vec3 connectorFacing, Vec3 connectorUp, Vec3 targetFacing)
public static final double ROLL_STEP_DEGREES
```

[Source: ScmDockingOrientation.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmDockingOrientation.java)

</details>

<a id="api-scmdockingcollisionpolicy"></a>
<details>
<summary>ScmDockingCollisionPolicy — usage and parameters</summary>

Sets contain real currently connected body UUIDs. Capture changes only the intended docking collision policy; protected/other bodies must remain obstacles through excludedExceptProtected where applicable.

```java
Set<UUID> excluded = ScmDockingCollisionPolicy.excludedSubLevels(
        ownBodies, dockBodies, capturing);
```

Calls and parameter types (`scm`):

```text
static Set<UUID> excludedSubLevels(Set<UUID> ownBodies, Set<UUID> dockBodies, boolean dockingCapture)
static Set<UUID> excludedExceptProtected(Set<UUID> ownBodies, Set<UUID> dockBodies, Set<UUID> loadedBodies, Set<UUID> protectedBodies)
```

[Source: ScmDockingCollisionPolicy.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmDockingCollisionPolicy.java)

</details>

<a id="api-scmcontroltelemetry"></a>
<details>
<summary>ScmControlTelemetry — usage and parameters</summary>

All vectors use one physical frame; forward/up convert to controller-relative axes. Scalars describe current drive/braking intent. Publish the detached record; it is not a second control loop.

```java
var telemetry = ScmControlTelemetry.fromVectors(correctionForce, correctionTorque,
        demandForce, demandTorque, forward, up, direction, acceleration, deceleration, brake);
```

Calls and parameter types (`scm`):

```text
record ScmControlTelemetry(boolean active, Axes correction, Axes demand, double driveDirection, double acceleration, double deceleration, double brake)
static ScmControlTelemetry fromVectors(Vec3 correctionForce, Vec3 correctionTorque, Vec3 demandForce, Vec3 demandTorque, Vec3 forward, Vec3 up, double driveDirection, double acceleration, double deceleration, double brake)
public static final ScmControlTelemetry IDLE
record Axes(double pitch, double yaw, double roll, double throttle, double strafe, double lift)
```

[Source: ScmControlTelemetry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmControlTelemetry.java)

</details>

<a id="api-autopilotdebugsnapshot"></a>
<details>
<summary>AutopilotDebugSnapshot — usage and parameters</summary>

Snapshot is a detached record containing vehicle UUID/name, anchor, debug state, tick, and sections. Use this presentation value for inspectors/scripts rather than exposing a live autopilot or rerunning navigation just to draw diagnostics.

```java
GraphValue value = snapshot.graphValue();
```

Calls and parameter types (`scm`):

```text
record AutopilotDebugSnapshot( UUID vehicleId, String vehicleName, Vec3 anchor, State state, long gameTime, List<Section> sections )
GraphValue graphValue()
record Section(String name, List<Entry> entries)
record Entry(String label, String value, Tone tone)
State: IDLE, NAVIGATING, FOLLOWING_ROUTE, PLANNING, AVOIDING, YIELDING, RECOVERING, DOCKING, BLOCKED
Tone: NORMAL, MUTED, ACCENT, POSITIVE, WARNING, DANGER
```

[Source: AutopilotDebugSnapshot.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/AutopilotDebugSnapshot.java)

</details>

<a id="api-scmcapacity"></a>
<details>
<summary>ScmCapacity — usage and parameters</summary>

These are maximum control-unit and preview-block counts. Apply matching admission, serialization, and display limits rather than accepting an unbounded map or projection.

```java
int controls = ScmCapacity.MAX_CONTROL_UNITS;
int previewBlocks = ScmCapacity.MAX_PREVIEW_BLOCKS;
```

Calls and parameter types (`scm`):

```text
public static final int MAX_CONTROL_UNITS
public static final int MAX_PREVIEW_BLOCKS
```

[Source: ScmCapacity.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/scm/ScmCapacity.java)

</details>

The model's calculated demand is not permission to actuate. The live host still checks its control claim, availability, physical limits, and tick ordering before applying a result.

`ScmPidTuning` saves independent P/I/D overrides for a loop and axis. For example, enable a linear-velocity P override on axis 0:

```java
tuning.set(ScmPidTuning.Loop.LINEAR_VELOCITY, 0, ScmPidTuning.Gain.P, true, 2);
```

`tuning` belongs to that controller; persist `toTag/fromTag`. Retain a separate `ScmPidController`, call `beginTick`, apply the tuning, and use `apply` with the current error/rate/authority and elapsed seconds. `reset` clears its running history when the controlled host/frame changes. Its `telemetry` and `Sample` values support the PID panel without sharing mutable history through cached craft models.

## Route Traversal and Planning

`WaypointSpline` is authored geometry. `SplineRouteTraversal` owns ordered progress through it:

```java
var traversal = new SplineRouteTraversal(route, true);
```

Retain it with the live controller. On each navigation sample call `update(position, forward, captureRadius, lookahead)`, check its tracking result, and test `arrived` with the final tolerance. `true` requires entry capture; do not keep constructing a new traversal around whichever segment is nearest.

| Route API | Use |
| --- | --- |
| [WaypointProgressTracker](#api-waypointprogresstracker), [WaypointCapture](#api-waypointcapture) | Track capture/stall/regression separately from final destination tolerance. |
| [WaypointSplineData](#api-waypointsplinedata) | Bounded detached vector/waypoint NBT. |
| [SplinePathNetwork](#api-splinepathnetwork) | Directed authored junctions/entrances/exits, editing, projection, route selection, and serialization. |
| [SplineRouteGeometry](#api-splineroutegeometry) | Merge previews/detours onto the current ordered route suffix. |
| [SplineMagnetism](#api-splinemagnetism), [SplineConstraintFrame](#api-splineconstraintframe) | Centreline guidance and frame/velocity calculations from a supplied projection. |
| [GroundPathPlanner](#api-groundpathplanner) | Ground recovery/rejoin curves from explicit vehicle capabilities and a supplied pose validator. |
| [GroundSupportSafety](#api-groundsupportsafety) | Evaluate the supported footprint rather than assuming one centre ray proves ground clearance. |
| [ObstacleDetourPlanner](#api-obstacledetourplanner), [RouteObstacleScan](#api-routeobstaclescan), [ReactiveCollisionAvoidance](#api-reactivecollisionavoidance), [CruiseAltitudeEscape](#api-cruisealtitudeescape) | Assess obstacles and calculate bounded bypass/escape guidance. |
| [OrientedHull](#api-orientedhull), [RigidHull](#api-rigidhull) | Detached hull geometry in an explicit pose/frame. |
| [NavigationHeading](#api-navigationheading), [NavigationProgress](#api-navigationprogress) | Continuous headings and active destination/progress estimates. |
| [NavigationMapData](#api-navigationmapdata), [NavigationMapProjection](#api-navigationmapprojection) | Publish actual route geometry/markers and project them into the same heading-up map frame. |
| [ScheduleRouteLoop](#api-schedulerouteloop) | Retain schedule route iteration independently of an external schedule implementation. |

<a id="api-waypointprogresstracker"></a>
<details>
<summary>WaypointProgressTracker — usage and parameters</summary>

Retain per active route. Positions/radius are world blocks; tick values detect stalled/regressing motion and the flag ignores vertical distance for ground travel. Reset on a new target; inspect captured/requiresReplan before advancing.

```java
var observation = progress.observe(position, target, captureRadius,
        gameTick, stalledTicks, horizontalOnly);
```

Calls and parameter types (`navigation`):

```text
Observation observe( Vec3 position, Vec3 target, double captureRadius, long currentTick, long stalledTicks, boolean horizontal )
Observation observe( Vec3 position, Vec3 target, double captureRadius, long currentTick, long stalledTicks, boolean horizontal, double routeProgress )
void reset(Vec3 position, Vec3 target, long currentTick, boolean horizontal)
void clear()
record Observation(boolean captured, boolean stalled, boolean regressing, double distance, double bestDistance, long ticksWithoutProgress)
```

[Source: WaypointProgressTracker.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/WaypointProgressTracker.java)

</details>

<a id="api-waypointcapture"></a>
<details>
<summary>WaypointCapture — usage and parameters</summary>

Distances use blocks and index identifies the current ordered waypoint. Intermediate capture and final destination tolerance are different policies; use the returned transit flag consistently in navigation.

```java
double tolerance = WaypointCapture.controlTolerance(destinationTolerance, captureRadius);
boolean transit = WaypointCapture.intermediate(route, index, destination);
```

Calls and parameter types (`navigation`):

```text
static boolean intermediate(List<Vec3> route, int index, Vec3 destination)
static double controlTolerance(double destinationTolerance, double captureRadius)
```

[Source: WaypointCapture.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/WaypointCapture.java)

</details>

<a id="api-waypointsplinedata"></a>
<details>
<summary>WaypointSplineData — usage and parameters</summary>

Points use one recorded coordinate frame. The maximum bounds untrusted/oversized routes; dimension/body frame metadata belongs to the owner’s binding.

```java
ListTag saved = WaypointSplineData.points(waypoints);
List<Vec3> loaded = WaypointSplineData.readPoints(saved, 256);
```

Calls and parameter types (`navigation`):

```text
static CompoundTag vector(Vec3 val)
static Vec3 vector(CompoundTag tag)
static ListTag points(List<Vec3> points)
static List<Vec3> readPoints(ListTag tag, int maximum)
```

[Source: WaypointSplineData.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/WaypointSplineData.java)

</details>

<a id="api-splinepathnetwork"></a>
<details>
<summary>SplinePathNetwork — usage and parameters</summary>

Control points and destination share the authored route frame. False requests arrival rather than departing travel. Retain node/path UUIDs through move/branch/serialization; choose a valid route after traffic scoring.

```java
var network = SplinePathNetwork.linear(controlPoints);
var candidates = network.routes(destination, false);
```

Calls and parameter types (`navigation`):

```text
SplinePathNetwork(List<Node> nodes, List<Path> paths)
List<Node> nodes()
List<Path> paths()
Node node(UUID id)
boolean isEmpty()
WaypointSpline spline(UUID id)
List<Vec3> points(Path path)
static SplinePathNetwork linear(List<Vec3> controls)
SplinePathNetwork transformed(UnaryOperator<Vec3> transform)
int degree(UUID id)
SplinePathNetwork flipEndpoint(UUID id)
SplinePathNetwork move(UUID id, Vec3 position)
SplinePathNetwork insert(UUID pathId, int segment, Vec3 position)
SplinePathNetwork branch(UUID source, Vec3 position, Role role)
Optional<Snap> snap(Vec3 position, UUID movingNode, double radius)
SplinePathNetwork joinEndpoint(UUID id, Vec3 position, double radius)
SplinePathNetwork remove(UUID id)
SplinePathNetwork duplicate(UUID pathId, Vec3 offset)
boolean canRemoveEndpoint(UUID id, UUID requiredPath)
SplinePathNetwork removeEndpoint(UUID id, UUID requiredPath)
boolean routable()
List<Route> routes(Vec3 target, boolean departing)
List<Route> routes(Vec3 target, boolean departing, ToDoubleFunction<List<Vec3>> trafficCost)
List<Route> routes(UUID junction, boolean departing, ToDoubleFunction<List<Vec3>> trafficCost)
List<Route> routesAt(Snap crossing, boolean departing, ToDoubleFunction<List<Vec3>> trafficCost)
boolean followsPrimaryLane(List<Vec3> controls)
static Optional<Route> select(List<Route> routes, Vec3 externalTarget, ToDoubleFunction<Route> trafficCost)
static Optional<Route> selectPrimary(List<Route> routes, Vec3 externalTarget, ToDoubleFunction<Route> trafficCost)
void write(FriendlyByteBuf buf)
static SplinePathNetwork read(FriendlyByteBuf buf)
CompoundTag toTag()
static SplinePathNetwork fromTag(CompoundTag tag)
Optional<Snap> projection(Vec3 target)
boolean equals(Object val)
int hashCode()
public static final int MAX_NODES
public static final int MAX_PATHS
public static final int MAX_CONTROLS
public static final double JOIN_RADIUS
public static final SplinePathNetwork EMPTY
Role: JUNCTION, ENTER, EXIT
record Node(UUID id, Vec3 position, Role role)
record Path(UUID id, List<UUID> nodes)
record Snap(UUID pathId, int segment, Vec3 position, UUID nodeId)
record Route(UUID endpointId, Vec3 endpoint, List<Vec3> controls, double length, int priority)
```

[Source: SplinePathNetwork.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/SplinePathNetwork.java)

</details>

<a id="api-splineroutegeometry"></a>
<details>
<summary>SplineRouteGeometry — usage and parameters</summary>

Spacing/endpoint clearance use blocks and maximum samples bounds work. The result samples the current route interior; keep ordered suffix/projection progress when splicing a detour instead of jumping to the globally nearest crossing.

```java
var points = SplineRouteGeometry.transitInterior(spline, 2, 128, endpointClearance);
```

Calls and parameter types (`navigation`):

```text
static List<Vec3> editableLeg(Vec3 origin, Vec3 destination, double handleDistance)
static List<Vec3> transitInterior(WaypointSpline spline, double maximumSpacing, int maximumSamples, double endpointClearance)
static WaypointSpline.TrackingTarget detourMergeTarget(WaypointSpline spline, WaypointSpline.Projection vehicle, WaypointSpline.Projection blocker, double blockerClearance, double minimumAdvance, double terminalClearance)
static WaypointSpline.TrackingTarget detourMergeTarget(WaypointSpline spline, WaypointSpline.Projection vehicle, WaypointSpline.Projection blocker, double blockerClearance, double minimumAdvance, double terminalClearance, boolean allowTerminalMerge)
static RouteSplice spliceDetour(List<Vec3> retained, int waypointIndex, List<Vec3> detour, int rejoinWaypointIndex)
static WaypointSpline.Projection steeringProjection(WaypointSpline spline, WaypointSpline.Projection center, Vec3 reference, double previewDistance)
static WaypointSpline.TrackingTarget mergeTarget(WaypointSpline spline, WaypointSpline.Projection projection, Vec3 position, double turningRadius, double minimumAdvance, SplineConstraintFrame.AxisPolicy axes)
record RouteSplice(List<Vec3> waypoints, int waypointIndex, int resumeWaypointIndex)
```

[Source: SplineRouteGeometry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/SplineRouteGeometry.java)

</details>

<a id="api-splinemagnetism"></a>
<details>
<summary>SplineMagnetism — usage and parameters</summary>

Use a found projection from the active spline. Distances/velocities share world units; attraction/damping are your control settings. Horizontal policy preserves ground constraints. Check guidance.active before using its directions/correction.

```java
var guidance = SplineMagnetism.guide(position, velocity, projection,
        lookahead, attraction, lateralDamping, SplineMagnetism.AxisPolicy.HORIZONTAL);
```

Calls and parameter types (`navigation`):

```text
static Guidance guide( Vec3 position, WaypointSpline.Projection projection, double lookahead, double attraction, AxisPolicy axes )
static Guidance guide( Vec3 position, Vec3 velocity, WaypointSpline.Projection projection, double lookahead, double attraction, double lateralDamping, AxisPolicy axes )
AxisPolicy: ALL, HORIZONTAL
record Guidance(boolean active, Vec3 travelDirection, Vec3 facingDirection, Vec3 crossTrackCorrection, double crossTrackDistance)
```

[Source: SplineMagnetism.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/SplineMagnetism.java)

</details>

<a id="api-splineconstraintframe"></a>
<details>
<summary>SplineConstraintFrame — usage and parameters</summary>

Projection must be found on the retained active route. ALL includes vertical components; HORIZONTAL handles ground-frame guidance. Capture/attach checks additionally need actual heading/speed/radius limits before applying a constraint.

```java
Vec3 tangent = SplineConstraintFrame.tangent(projection,
        SplineConstraintFrame.AxisPolicy.ALL);
```

Calls and parameter types (`navigation`):

```text
static boolean collisionHandoff(double clearance, double requiredClearance)
static Vec3 tangent(WaypointSpline.Projection projection, AxisPolicy axes)
static Vec3 anticipatedTangent( WaypointSpline spline, WaypointSpline.Projection projection, Vec3 velocity, AxisPolicy axes, double timeStep )
static boolean canCapture(Vec3 position, Vec3 velocity, Vec3 forward, Vec3 up, WaypointSpline.Projection projection, AxisPolicy axes, double captureRadius, double maximumHeadingAngle, double maximumLateralSpeed)
static boolean canAttach(Vec3 position, Vec3 forward, Vec3 up, WaypointSpline.Projection projection, AxisPolicy axes, double captureRadius, double maximumHeadingAngle)
static boolean canAttachOnOverlap(Vec3 position, Vec3 forward, WaypointSpline.Projection projection, AxisPolicy axes, double captureRadius, double maximumHeadingAngle)
static boolean canGuide(Vec3 position, Vec3 velocity, Vec3 forward, WaypointSpline.Projection projection, AxisPolicy axes, double guideRadius)
static boolean canGuide(Vec3 position, Vec3 velocity, Vec3 forward, WaypointSpline.Projection projection, AxisPolicy axes, double guideRadius, double maximumHeadingAngle, double maximumLateralSpeed)
static boolean canAdvance(Vec3 position, WaypointSpline.Projection projection, AxisPolicy axes, double captureRadius, double minimumFraction)
static HullCapture captureHull( WaypointSpline spline, int segmentIndex, double minimumFraction, List<AABB> worldBounds, AxisPolicy axes, double padding )
static HullCapture captureHull(WaypointSpline spline, int segmentIndex, double minimumFraction, List<AABB> worldBounds, AxisPolicy axes, double padding, Vec3 forward, double maximumHeadingAngle)
static HullCapture captureHullAnywhere( WaypointSpline spline, List<AABB> worldBounds, AxisPolicy axes, double padding )
static HullCapture captureHullAnywhere(WaypointSpline spline, List<AABB> worldBounds, AxisPolicy axes, double padding, Vec3 forward, double maximumHeadingAngle)
static Quaterniond orientation(Vec3 forward, Vec3 up)
static Quaterniond levelLocalFrame(Quaterniond localFrame, Vec3 travel, Vec3 fallbackForward)
static Vec3 transportVelocity(Vec3 velocity, Vec3 prevDirection, Vec3 nextDirection, AxisPolicy axes)
static Vec3 driveVelocity(Vec3 velocity, Vec3 direction, AxisPolicy axes, double targetSpeed, double acceleration, double brakingAcceleration, double timeStep)
static Vec3 retainFrameVelocity( Vec3 velocity, Vec3 position, WaypointSpline.Projection projection, AxisPolicy axes, double timeStep, double maximumCorrectionSpeed )
static boolean beforeHandoff(WaypointSpline spline, WaypointSpline.Projection projection, double handoffDistance)
static boolean beforePredictedHandoff( WaypointSpline spline, WaypointSpline.Projection projection, Vec3 velocity, AxisPolicy axes, double timeStep, double handoffDistance )
record HullCapture( boolean found, Vec3 anchor, WaypointSpline.Projection projection, double separation )
AxisPolicy: ALL, HORIZONTAL
```

[Source: SplineConstraintFrame.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/SplineConstraintFrame.java)

</details>

<a id="api-groundpathplanner"></a>
<details>
<summary>GroundPathPlanner — usage and parameters</summary>

Request is PoseRequest with start/target/forward, vehicle capabilities, radius/step/expansion bounds, and a pose validator. BooleanSupplier bounds remaining work. Inspect reachesGoal/partial rather than treating a partial manoeuvre as arrival.

```java
var plan = GroundPathPlanner.planForwardRecovery(request, workAvailable);
```

Calls and parameter types (`navigation`):

```text
static Plan planReverseRecovery(PoseRequest request)
static Plan planForwardRecovery(PoseRequest request)
static Plan planForwardRecovery(PoseRequest request, BooleanSupplier workAvailable)
static Plan planRecoveryManeuver(PoseRequest request)
static Plan planRecoveryManeuver(PoseRequest request, BooleanSupplier workAvailable)
static Plan planForwardRouteRejoin(RouteRejoinRequest request)
static Plan planRouteRejoin(RouteRejoinRequest request)
static Plan planRouteRejoin(RouteRejoinRequest request, BooleanSupplier workAvailable)
static double forwardRouteMergeAdvance( Vec3 routePosition, Vec3 routeDirection, List<Vec3> routeWaypoints, int firstWaypointIndex, double maximumHeadingChange, double maximumLateralDeviation )
static RouteTarget routeTargetAhead( Vec3 routeOrigin, List<Vec3> routeWaypoints, int nextWaypointIndex, double legProgress, double advance )
static Vec3 forwardRouteSteering( Vec3 position, Vec3 controlTarget, Vec3 legStart, Vec3 corner, Vec3 nextWaypoint, VehicleCapabilities capabilities )
static ForwardRouteControl forwardRouteControl( Vec3 position, Vec3 controlTarget, Vec3 routeOrigin, List<Vec3> routeWaypoints, int nextWaypointIndex, VehicleCapabilities capabilities, double requestedSpeed, double maximumLateralAcceleration, double brakingAcceleration, double responseSeconds, double minimumCornerSpeed )
static ForwardRouteControl forwardSplineControl( WaypointSpline spline, WaypointSpline.Projection projection, Vec3 position, VehicleCapabilities capabilities, double lookahead, double requestedSpeed, double maximumLateralAcceleration, double brakingAcceleration, double responseSeconds, double minimumCornerSpeed )
static ForwardRouteControl forwardSplineControl( WaypointSpline spline, WaypointSpline.Projection projection, Vec3 position, Vec3 forward, VehicleCapabilities capabilities, double lookahead, double requestedSpeed, double maximumLateralAcceleration, double brakingAcceleration, double responseSeconds, double minimumCornerSpeed )
static boolean shouldRefreshReverseRoute( Vec3 vehicleForward, Vec3 targetDirection, double forwardClearance, double requiredClearance )
static boolean shouldRefreshReverseRoute( Vec3 vehicleForward, Vec3 targetDirection, double forwardClearance, double requiredClearance, double reversedDistance, double minimumReverseDistance )
static double remainingManeuverDistance(Vec3 position, List<Curve> curves, int curveIndex)
record ForwardRouteControl( Vec3 steeringDirection, int cornerWaypointIndex, Vec3 corner, double distanceToCorner, double turnRadians, double tangentDistance, double cornerSpeed, double permittedSpeed, double signedCurvature, double steeringFeedForward, boolean turnAhead )
record VehicleCapabilities(double wheelbase, double maximumSteeringRadians, double bodyClearance, double suspensionTravel, double maximumStepHeight, boolean allowReverse)
record PoseRequest(Vec3 start, Vec3 target, Vec3 forward, VehicleCapabilities capabilities, double searchRadius, double stepDistance, int maxExpansions, PoseValidator poseValidator)
record RouteRejoinRequest( Vec3 start, Vec3 forward, Vec3 routePosition, Vec3 routeDirection, double maximumRouteAdvance, VehicleCapabilities capabilities, double searchRadius, double stepDistance, int maxExpansions, PoseValidator poseValidator )
record RouteTarget( Vec3 position, Vec3 direction, int nextWaypointIndex, double legProgress, boolean found )
PoseValidator.boolean isClear(Pose from, Pose to)
record Pose(Vec3 position, Vec3 forward)
record Waypoint(Vec3 position, boolean reverse)
record Curve( Vec3 start, Vec3 end, Vec3 center, Vec3 startTangent, Vec3 endTangent, double signedSweepRadians, boolean reverse )
record Segment(Vec3 from, Vec3 to, boolean reverse, boolean clear)
record Plan(List<Waypoint> waypoints, List<Segment> routeSegments, List<Curve> curves, boolean reachesGoal, boolean partial)
```

[Source: GroundPathPlanner.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/GroundPathPlanner.java)

</details>

<a id="api-groundsupportsafety"></a>
<details>
<summary>GroundSupportSafety — usage and parameters</summary>

All lengths use blocks. The DoublePredicate tests the actual footprint support at that travel distance; a single centre ray is not enough for a wide vehicle. Use the result to bound the next travel request.

```java
double safe = GroundSupportSafety.supportedDistance(maximumDistance,
        sampleSpacing, maximumUnsupportedSpan, supportedAtDistance);
```

Calls and parameter types (`navigation`):

```text
static double supportedDistance( double maximumDistance, double sampleSpacing, double maximumUnsupportedSpan, DoublePredicate supportAtDistance )
```

[Source: GroundSupportSafety.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/GroundSupportSafety.java)

</details>

<a id="api-obstacledetourplanner"></a>
<details>
<summary>ObstacleDetourPlanner — usage and parameters</summary>

Request contains start/rejoin/direction, horizontal/vertical clearance, maximum offset, and vertical/prefer-up policy. The Probe tests a complete swept segment; booleans/work budget bound search. Wait for finished and check rejoinsRoute before committing waypoints.

```java
var plan = ObstacleDetourPlanner.queue(request);
plan.advance(clearSegment, 16, workAvailable);
```

Calls and parameter types (`navigation`):

```text
static QueuedPlan queue(Request request)
static QueuedPlan queueProgressive(Request request)
static QueuedPlan queueProgressive(Request request, java.util.function.Predicate<Vec3> continuationAllowed)
static boolean compatibleTarget(Vec3 origin, Vec3 previousTarget, Vec3 target)
record Request(Vec3 start, Vec3 rejoin, Vec3 travelDirection, double horizontalClearance, double verticalClearance, double maximumOffset, boolean verticalMovement, boolean preferUp)
Probe.boolean clear(Vec3 start, Vec3 end)
PendingProbe.SablePathfinder.TraversalResult validate(Vec3 start, Vec3 end)
QueuedPlan.void advance(Probe probe, int maximumProbes, BooleanSupplier workAvailable)
QueuedPlan.void advancePending(PendingProbe probe, int maximumProbes, BooleanSupplier workAvailable)
QueuedPlan.List<Vec3> waypoints()
QueuedPlan.boolean rejoinsRoute()
QueuedPlan.boolean finished()
```

[Source: ObstacleDetourPlanner.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/ObstacleDetourPlanner.java)

</details>

<a id="api-routeobstaclescan"></a>
<details>
<summary>RouteObstacleScan — usage and parameters</summary>

Retain the scan over actual remaining route segments. Probe returns clearance using the host’s swept hull; the integer limits segments and long limits nanoseconds per advance. Handle a nullable hit without claiming unscanned route sections are clear.

```java
var scan = new RouteObstacleScan(routePoints);
var hit = scan.advance(clearanceProbe, 8, 1_000_000);
```

Calls and parameter types (`navigation`):

```text
RouteObstacleScan(List<Vec3> points)
RouteObstacleScan(List<Vec3> points, LongSupplier clock)
Hit advance(Probe probe, int maximumSegments, long maximumNanos)
int sweep()
Probe.double clearance(Vec3 start, Vec3 end)
record Hit(int segmentIndex, Vec3 position)
```

[Source: RouteObstacleScan.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/RouteObstacleScan.java)

</details>

<a id="api-reactivecollisionavoidance"></a>
<details>
<summary>ReactiveCollisionAvoidance — usage and parameters</summary>

Hull/obstacles/velocity use the same world snapshot. Clearance is blocks and response is seconds. The result guides a bounded response; revalidate with current live geometry before actuating.

```java
var hazard = ReactiveCollisionAvoidance.proximityHazard(worldHull,
        velocity, movingObstacles, clearance, responseSeconds);
```

Calls and parameter types (`navigation`):

```text
static boolean probeMotionDirection(Vec3 velocity, Vec3 travelDirection, double minimumSpeed)
static boolean retainForwardPreference(boolean requested, boolean escapeActive)
static ProximityHazard proximityHazard(List<AABB> bounds, Vec3 velocity, List<MovingObstacle> obstacles, double clearance, double responseSeconds)
static Response resolveProximity(ProximityHazard hazard, List<EscapeCandidate> candidates)
static ProximityEscape resolveVerifiedProximity(ProximityHazard hazard, List<Vec3> directions, Function<Vec3, EscapeCandidate> probe, Function<EscapeCandidate, Double> verify)
static ProximityEscape resolveProximity(ProximityHazard hazard, List<Vec3> directions, Function<Vec3, EscapeCandidate> probe)
static Response resolve(Request request)
static Vec3 steeringDirection( Vec3 travelDirection, Vec3 escapeDirection, double travelClearance, double lookahead, double maximumDeflectionRadians )
record ProximityEscape(Response response, double clearance)
record MovingObstacle(AABB bounds, Vec3 velocity)
record ProximityHazard(Vec3 direction, double clearance, double requiredClearance)
record Request(Vec3 travelDirection, double travelClearance, double minimumClearance, List<EscapeCandidate> candidates)
record EscapeCandidate(Vec3 direction, double clearance)
record Response(boolean hazard, Vec3 escapeDirection, double urgency, double travelClearance, boolean escapeAvailable)
```

[Source: ReactiveCollisionAvoidance.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/ReactiveCollisionAvoidance.java)

</details>

<a id="api-cruisealtitudeescape"></a>
<details>
<summary>CruiseAltitudeEscape — usage and parameters</summary>

Distances use blocks. Probe checks actual clearance from a candidate start/direction/range. Inspect plan.found before using its climb target; absence must remain a blocked route rather than an arbitrary vertical jump.

```java
var plan = CruiseAltitudeEscape.find(position, target, maximumClimb,
        heightStep, requiredTravel, clearanceProbe);
```

Calls and parameter types (`navigation`):

```text
static Plan find(Vec3 position, Vec3 target, double maximumClimb, double step, double requiredTravel, ClearanceProbe probe)
ClearanceProbe.double clearance(Vec3 start, Vec3 direction, double range)
record Plan(boolean found, Vec3 climbTarget, double altitude)
```

[Source: CruiseAltitudeEscape.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/CruiseAltitudeEscape.java)

</details>

<a id="api-orientedhull"></a>
<details>
<summary>OrientedHull — usage and parameters</summary>

From/to describe the planned heading sweep and poseBounds supplies detached AABBs at each sampled pose. Use the returned swept envelope for collision/traffic checks in the same frame.

```java
var swept = OrientedHull.sweptHeadingBounds(from, to, poseBounds);
```

Calls and parameter types (`navigation`):

```text
static List<AABB> sweptHeadingBounds(Vec3 from, Vec3 to, Function<Vec3, List<AABB>> poseBounds)
static Vec3 targetPoint(Collection<Vec3> points, Vec3 right, Vec3 up, Vec3 forward, int rightSelector, int upSelector, int forwardSelector, Vec3 fallback)
```

[Source: OrientedHull.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/OrientedHull.java)

</details>

<a id="api-rigidhull"></a>
<details>
<summary>RigidHull — usage and parameters</summary>

Parts are lists of local corner Vec3 values, anchor/orientation define the requested pose, and margin expands the collision envelope. Capture actual geometry first; this helper performs detached geometry calculations.

```java
var hull = new RigidHull(localParts);
var bounds = hull.relativeBoundsAt(anchor, rotation, margin);
```

Calls and parameter types (`navigation`):

```text
RigidHull(List<? extends List<Vec3>> parts)
List<AABB> relativeBoundsAt(Vec3 anchor, Quaterniondc orientation, double margin)
```

[Source: RigidHull.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/RigidHull.java)

</details>

<a id="api-navigationheading"></a>
<details>
<summary>NavigationHeading — usage and parameters</summary>

Retain per navigation owner. Both angles use the class’s documented convention and seconds determines smoothing cadence. Reset after switching source rather than interpolating across unrelated craft headings.

```java
double heading = smoother.update(sampledHeading, elapsedSeconds);
```

Calls and parameter types (`navigation`):

```text
static double normalize(double heading)
double update(double heading, double seconds)
void reset()
```

[Source: NavigationHeading.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/NavigationHeading.java)

</details>

<a id="api-navigationprogress"></a>
<details>
<summary>NavigationProgress — usage and parameters</summary>

Distances are blocks and motion values use physical seconds. Target may be null for no active destination. ETA is a readout; it does not establish that a route is valid or move the craft.

```java
long eta = NavigationProgress.estimateSeconds(distance, tolerance,
        measuredSpeed, requestedSpeed, acceleration, braking);
var progress = new NavigationProgress(target, distance, eta);
```

Calls and parameter types (`navigation`):

```text
record NavigationProgress(@Nullable Vec3 target, double remainingDistance, long etaSeconds)
boolean active()
static long estimateSeconds(double distance, double tolerance, double actualSpeed, double requestedSpeed, double acceleration, double braking)
public static final NavigationProgress INACTIVE
```

[Source: NavigationProgress.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/NavigationProgress.java)

</details>

<a id="api-navigationmapdata"></a>
<details>
<summary>NavigationMapData — usage and parameters</summary>

Markers use persistent vehicle IDs/current position/heading. Use the actual retained remaining route, not a straight decorative line when the vehicle is following a detour. toTag/fromTag supplies detached display transport.

```java
var route = NavigationMapData.polyline(position, target, remainingWaypoints);
var data = new NavigationMapData(markers, route);
```

Calls and parameter types (`navigation`):

```text
record NavigationMapData(List<Marker> ships, Route route)
static Route polyline(Vec3 position, Vec3 target, List<Vec3> future)
static Route spline(Vec3 position, Vec3 target, WaypointSpline spline, int segment, double fraction)
static Route curves(Vec3 position, Vec3 target, List<GroundPathPlanner.Curve> curves, int first)
CompoundTag toTag()
List<Vec3> routeFrom(Vec3 position)
static NavigationMapData fromTag(CompoundTag tag)
static boolean finite(Vec3 pos)
public static final int MAX_SHIPS
public static final int MAX_POINTS
public static final double ROUTE_HORIZON
record Marker(UUID id, Vec3 position, double heading)
record Route(Vec3 target, List<Vec3> points, boolean spline)
```

[Source: NavigationMapData.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/NavigationMapData.java)

</details>

<a id="api-navigationmapprojection"></a>
<details>
<summary>NavigationMapProjection — usage and parameters</summary>

Dimensions are canvas pixels and span is world blocks. Center/heading define a heading-up map. Use unproject for pointer requests and revalidate the chosen world target on the server.

```java
var projection = new NavigationMapProjection(center, heading, 200, 120, 128);
var point = projection.project(worldPosition);
```

Calls and parameter types (`navigation`):

```text
record NavigationMapProjection(Vec3 center, double heading, int width, int height, double worldSpan)
double scale()
Point project(Vec3 pos)
Vec3 unproject(double x, double y)
boolean contains(Point pos)
Optional<Segment> clip(Vec3 from, Vec3 to)
record Point(double x, double y)
record Segment(Point from, Point to)
```

[Source: NavigationMapProjection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/NavigationMapProjection.java)

</details>

<a id="api-schedulerouteloop"></a>
<details>
<summary>ScheduleRouteLoop — usage and parameters</summary>

Each layer contains candidate values/route cost for one ordered schedule stop. True closes a cyclic route. Use the selected candidate chain under the host schedule policy; it does not execute external schedule instructions.

```java
var selected = ScheduleRouteLoop.select(candidateLayers, true);
```

Calls and parameter types (`navigation`):

```text
static <T> List<Candidate<T>> select( List<? extends List<Candidate<T>>> layers, boolean cyclic )
record Candidate<T>(T value, Vec3 position)
```

[Source: ScheduleRouteLoop.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/ScheduleRouteLoop.java)

</details>

Live planners use loaded observations and a host work budget. Detached planners need a snapshot and callbacks which do not reach back into live block entities. A partial plan is not a verified route to the final destination.

`WorldSurveyApi` captures observations for the library's world survey feature; `WorldSurveyProvider` shares its detached data with graphs/scripts. `SurveyNavigation` performs pure geometry against those surveys and a `FleetSnapshot`. Revalidate before a live movement applies the plan.

`TickWorkBudget` meters actual work through a closeable slice, while `StaggeredWorkQueue` schedules recurring jobs without starving stable jobs when the set changes. Keep the budget shared by the host rather than giving each independent route a fresh full-tick allowance.

## Docking, Traffic, and Logistics

`shipping.NamedDockingOperation<T>` coordinates a named request while your host supplies the actual dock lookup, reservation, movement, connector capture, and release operations:

```java
var operation = new NamedDockingOperation<>(dockHost, 600);
boolean started = operation.start("Home");
```

`dockHost` is your `Host<T>` and `600` is its docking timeout in ticks. Retain the operation, call `tick(gameTick)`, and observe `phase/pending/complete`. `cancel` stops movement and releases through the host. The dock's label is a lookup key, not proof that it is still valid or available.

[ShipDockScheduler](../src/main/java/com/rieno/gadgetsandgizmos/lib/shipping/ShipDockScheduler.java) shares admission across requests. Use `RequestKey` for the owner/channel, `DockSlot` for a dock/berth/resource key, and `VesselEnvelope` for actual craft bounds. `request` returns a `Lease`; check `granted` before entering. Heartbeat/touch retained intent and release it when the request ends.

| Traffic/docking API | Use |
| --- | --- |
| [DockingApproachPath](#api-dockingapproachpath) | Save a corridor/network in the connector's local frame and resolve its world route from the live tip/facing/up. |
| [DockingApproachAxis](#api-dockingapproachaxis), [DockingApproachLanes](#api-dockingapproachlanes) | Keep entrance axes and authored shared lanes consistent. |
| [DockLaneAssignments](#api-docklaneassignments) | Retain the chosen approach/departure lane independently of steering. |
| [DockingDeparturePlan](#api-dockingdepartureplan) | Separate backing out of a connector from forward exit-lane travel. |
| [DockTrafficGeometry](#api-docktrafficgeometry), [DockLaneTraffic](#api-docklanetraffic) | Check swept hull, following/merging/crossing conflicts, obstacles, and occupied clearances. |
| [DockQueuePlanning](#api-dockqueueplanning) | Place a waiting hull behind an entrance without crossing an active lane. |
| [RouteTrafficPriority](#api-routetrafficpriority) | Compare participants under the host's right-of-way policy. |
| [TrafficCoordinator](#api-trafficcoordinator) | Publish FOLLOW/WAIT/MOVE_ASIDE directives from a coherent fleet snapshot. |
| [FleetSnapshot](#api-fleetsnapshot) | Detached vehicle, route, fuel, dock, queue, berth, and survey observations for one planning frame. |

<a id="api-dockingapproachpath"></a>
<details>
<summary>DockingApproachPath — usage and parameters</summary>

Capture stores geometry relative to the actual connector frame. False requests arrival; true departure. Resolve again with live tip/facing/up after movement so an old world corridor is not reused at the wrong location.

```java
var approach = DockingApproachPath.capture(tip, facing, up, entryTarget, controlPoints);
List<Vec3> route = approach.route(tip, facing, up, false);
```

Calls and parameter types (`navigation`):

```text
record DockingApproachPath(double distance, List<Vec3> corridor, SplinePathNetwork network, List<Connection> connections, SplinePathNetwork laneLayout)
DockingApproachPath(double distance, List<Vec3> corridor, SplinePathNetwork network)
DockingApproachPath(double distance, List<Vec3> corridor, SplinePathNetwork network, List<Connection> connections)
DockingApproachPath(double distance, List<Vec3> corridor)
static Vec3 constrainTarget(Vec3 tip, Vec3 facing, Vec3 requested)
boolean configured()
Vec3 target(Vec3 tip, Vec3 facing)
static DockingApproachPath capture(Vec3 tip, Vec3 facing, Vec3 up, Vec3 target, List<Vec3> points)
static DockingApproachPath capture(Vec3 tip, Vec3 facing, Vec3 up, Vec3 target, SplinePathNetwork network)
static DockingApproachPath capture(Vec3 tip, Vec3 facing, Vec3 up, Vec3 target, SplinePathNetwork network, List<Connection> connections)
SplinePathNetwork worldNetwork(Vec3 tip, Vec3 facing, Vec3 up)
static DockingApproachPath captureLanes(Vec3 tip, Vec3 facing, Vec3 up, Vec3 target, SplinePathNetwork lanes)
static DockingApproachPath captureLanes(Vec3 tip, Vec3 facing, Vec3 up, Vec3 target, SplinePathNetwork lanes, SplinePathNetwork traffic)
SplinePathNetwork worldLaneLayout(Vec3 tip, Vec3 facing, Vec3 up)
List<Vec3> worldCorridor(Vec3 tip, Vec3 facing, Vec3 up)
List<Connection> worldConnections(Vec3 tip, Vec3 facing, Vec3 up)
List<Vec3> route(Vec3 tip, Vec3 facing, Vec3 up, boolean departing)
List<Vec3> route(Vec3 tip, Vec3 facing, Vec3 up, boolean departing, Vec3 externalTarget, ToDoubleFunction<List<Vec3>> trafficCost)
List<SplinePathNetwork.Route> routes(Vec3 tip, Vec3 facing, Vec3 up, boolean departing)
List<SplinePathNetwork.Route> routes(Vec3 tip, Vec3 facing, Vec3 up, boolean departing, ToDoubleFunction<List<Vec3>> trafficCost)
List<SplinePathNetwork.Route> routesAt(Vec3 tip, Vec3 facing, Vec3 up, SplinePathNetwork.Snap crossing, boolean departing, ToDoubleFunction<List<Vec3>> trafficCost)
CompoundTag toTag()
static DockingApproachPath fromTag(CompoundTag tag)
static ListTag connectionsTag(List<Connection> connections)
static List<Connection> readConnections(ListTag stored)
public static final double DEFAULT_DISTANCE
public static final int MAX_POINTS
public static final DockingApproachPath DEFAULT
record Connection(UUID junction, List<Vec3> controls)
```

[Source: DockingApproachPath.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockingApproachPath.java)

</details>

<a id="api-dockingapproachaxis"></a>
<details>
<summary>DockingApproachAxis — usage and parameters</summary>

Tip and unit facing use world space; distance is blocks outward from the connector. Project/constrain points and test hull overlap using this same axis, not a client-only visual handle.

```java
var axis = new DockingApproachAxis(tip, facing, approachDistance);
Vec3 entry = axis.endpoint();
```

Calls and parameter types (`navigation`):

```text
record DockingApproachAxis(Vec3 tip, Vec3 facing, double distance)
Vec3 endpoint()
Vec3 project(Vec3 position)
Vec3 closestPoint(Vec3 position)
boolean overlaps(AABB bounds)
boolean overlapsHull(Iterable<AABB> bounds, double clearance)
Vec3 constrain(Vec3 position)
boolean contains(Vec3 position)
DockingApproachAxis followLanes(SplinePathNetwork network)
List<SplinePathNetwork.Snap> intersections(SplinePathNetwork network)
static BoundNetwork bind(SplinePathNetwork network, List<DockingApproachAxis> axes)
public static final double MAX_DISTANCE
public static final double INTERSECTION_TOLERANCE
record BoundNetwork(SplinePathNetwork network, Map<UUID, Integer> locks)
```

[Source: DockingApproachAxis.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockingApproachAxis.java)

</details>

<a id="api-dockingapproachlanes"></a>
<details>
<summary>DockingApproachLanes — usage and parameters</summary>

Axes describe the actual berth row and up its shared frame. The helper retains compatible authored lanes while restoring required connector constraints. Save returned networks after accepted edits.

```java
var lanes = DockingApproachLanes.prepare(savedNetwork, connectorAxes, up);
```

Calls and parameter types (`navigation`):

```text
static SplinePathNetwork defaults(List<DockingApproachAxis> axes, Vec3 up)
static SplinePathNetwork prepare(SplinePathNetwork saved, List<DockingApproachAxis> axes, Vec3 up)
static SplinePathNetwork prepare(SplinePathNetwork saved, List<DockingApproachAxis> axes, Vec3 up, boolean authored)
static boolean structured(SplinePathNetwork network)
static SplinePathNetwork restoreLayout(SplinePathNetwork network)
static int laneIndex(SplinePathNetwork network, UUID path)
static SplinePathNetwork movePoint(SplinePathNetwork network, int lane, int idx, Vec3 requested, Vec3 facing)
static Vec3 constrainPoint(Vec3 original, Vec3 facing, Vec3 requested)
static Vec3 constrainPoint(Vec3 original, List<DockingApproachAxis> axes, Vec3 requested)
static SplinePathNetwork movePoint(SplinePathNetwork network, int lane, int idx, Vec3 requested, List<DockingApproachAxis> axes)
static SplinePathNetwork translate(SplinePathNetwork network, int lane, Vec3 offset, List<DockingApproachAxis> axes)
static SplinePathNetwork translate(SplinePathNetwork network, int lane, Vec3 offset, Vec3 facing)
static SplinePathNetwork resize(SplinePathNetwork network, int count, Vec3 facing)
static SplinePathNetwork insert(SplinePathNetwork network, int lane, int segment, Vec3 position)
static SplinePathNetwork removeColumn(SplinePathNetwork network, int idx, List<DockingApproachAxis> axes)
static SplinePathNetwork removeLane(SplinePathNetwork network, int lane)
static SplinePathNetwork flip(SplinePathNetwork network)
static SplinePathNetwork connected(SplinePathNetwork lanes, Vec3 up)
public static final double DEFAULT_SPACING
public static final int DEFAULT_LANES
```

[Source: DockingApproachLanes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockingApproachLanes.java)

</details>

<a id="api-docklaneassignments"></a>
<details>
<summary>DockLaneAssignments — usage and parameters</summary>

Retain one assignments owner for the relevant dock traffic system. RequestKey identifies ship/channel; committed reflects actual admission and tick refreshes liveness. Release on cancellation/after clearance, not merely because a steering callback returned.

```java
var retained = lanes.assignment(requestKey);
lanes.retain(requestKey, committed, gameTick);
```

Calls and parameter types (`navigation`):

```text
DockLaneAssignments()
DockLaneAssignments(java.util.function.Consumer<UUID> changed)
void expire(long tick, java.util.function.Predicate<RequestKey> active)
Optional<Assignment> assignment(RequestKey owner)
DockTrafficGeometry.Assessment preview(RequestKey owner, UUID dock, DockingApproachPath path, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic, long tick)
DockTrafficGeometry.Assessment approach(RequestKey owner, UUID dock, DockingApproachPath path, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic, boolean committed, long tick)
DockTrafficGeometry.Assessment approach(RequestKey owner, UUID dock, DockingApproachPath path, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic, boolean committed, long tick, List<AABB> worldHull)
Optional<DockingDeparturePlan> departure(RequestKey owner, UUID dock, DockingApproachPath path, Vec3 tip, Vec3 facing, Vec3 up, Vec3 arrival, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic, double braking, long tick)
Optional<DockingDeparturePlan> departure(RequestKey owner, UUID dock, DockingApproachPath path, Vec3 tip, Vec3 facing, Vec3 up, Vec3 arrival, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic, double braking, long tick, List<AABB> worldHull)
void retain(RequestKey owner, boolean committed, long tick)
void observeHull(RequestKey owner, List<AABB> worldHull)
void release(RequestKey owner)
void clear()
record Assignment(UUID dockId, UUID laneId, boolean departing, List<Vec3> controls)
```

[Source: DockLaneAssignments.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockLaneAssignments.java)

</details>

<a id="api-dockingdepartureplan"></a>
<details>
<summary>DockingDeparturePlan — usage and parameters</summary>

Approach resolves the saved corridor and all geometry uses the same live dock frame. The Optional is empty when no verified departure is available. Preserve its backout/exit stages and occupied clearance until the hull has cleared.

```java
var plan = DockingDeparturePlan.select(approach, tip, facing, up,
        arrivalPosition, relativeHull, obstacles, traffic);
```

Calls and parameter types (`navigation`):

```text
record DockingDeparturePlan(Vec3 tip, Vec3 facing, Vec3 up, Vec3 clearancePoint, List<Vec3> exitControls)
boolean backoutReached(Vec3 position, double tolerance)
static DockingDeparturePlan create(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 arrival)
static Optional<DockingDeparturePlan> select(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 arrival, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic)
static Optional<DockingDeparturePlan> select(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 arrival, Vec3 departurePosition, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic)
static Optional<DockingDeparturePlan> selectReady(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 arrival, List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic, double brakingAcceleration)
List<AABB> clearanceBounds(List<AABB> relativeHull)
List<Vec3> reservationControls(List<AABB> relativeHull)
List<AABB> reservationBounds(List<AABB> relativeHull)
java.util.UUID departureBlocker(List<AABB> hull, Collection<DockTrafficGeometry.Obstacle> obstacles, DockTrafficGeometry.Traffic traffic, double brakingAcceleration)
static boolean clear(List<AABB> ship, List<AABB> protectedBounds)
boolean exitClear(List<AABB> occupied, List<AABB> relativeHull)
CompoundTag toTag()
static DockingDeparturePlan fromTag(CompoundTag tag)
```

[Source: DockingDeparturePlan.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockingDeparturePlan.java)

</details>

<a id="api-docktrafficgeometry"></a>
<details>
<summary>DockTrafficGeometry — usage and parameters</summary>

Hull is the craft’s detached relative AABB list and obstacles are current occupied world hulls. The result reports controls/exit distance/blocker; do not interpret a missing scan as unbounded available space.

```java
var assessment = DockTrafficGeometry.assess(approach, tip, facing, up,
        position, relativeHull, obstacles);
```

Calls and parameter types (`navigation`):

```text
static double trafficCost(List<Vec3> controls, List<AABB> hull, Traffic traffic)
static java.util.Optional<SplinePathNetwork.Route> selectRoute(List<SplinePathNetwork.Route> routes, Vec3 position, List<AABB> hull, Traffic traffic)
static UUID dockingBlocker(List<Vec3> leg, List<AABB> hull, Collection<Obstacle> obstacles, Traffic traffic, double seconds)
static java.util.Optional<LaneCursor> laneCursor(SplinePathNetwork network, SplineRouteTraversal route)
static List<AABB> sweptBounds(List<Vec3> route, List<AABB> hull, double margin)
static List<Vec3> routePrefix(List<Vec3> route, double distance)
static SplineRouteTraversal refreshApproach(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, SplineRouteTraversal retained, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles)
static SplineRouteTraversal refreshApproach(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, SplineRouteTraversal retained, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles, Traffic traffic)
static SplineRouteTraversal refreshApproach(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, SplineRouteTraversal retained, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles, Traffic traffic, Vec3 dockingPosition)
static Assessment assess(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles)
static Assessment assess(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles, Vec3 continuingForward)
static Assessment assess(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles, Vec3 continuingForward, boolean waitForTraffic)
static Assessment assess(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles, Vec3 continuingForward, boolean waitForTraffic, Traffic traffic)
static Assessment assess(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles, Vec3 continuingForward, boolean waitForTraffic, Traffic traffic, Vec3 dockingPosition)
static Assessment assessLane(DockingApproachPath approach, Vec3 tip, Vec3 facing, Vec3 up, Vec3 position, List<AABB> hull, Collection<Obstacle> obstacles, Traffic traffic)
static UUID blocker(List<Vec3> route, List<AABB> relativeHull, Collection<Obstacle> obstacles)
static double occupancyCost(List<Vec3> route, List<AABB> hull, Collection<Obstacle> obstacles)
static boolean routesConflict(List<Vec3> first, List<AABB> firstHull, List<Vec3> second, List<AABB> secondHull)
static java.util.Optional<SweepIntersection> sweptIntersection(Vec3 start, Vec3 end, List<AABB> hull, Vec3 otherStart, Vec3 otherEnd, List<AABB> otherHull, double margin)
static double clearance(List<Vec3> route, double range, List<AABB> relativeHull, Collection<Obstacle> obstacles)
static double clearance(Vec3 position, Vec3 direction, double range, List<AABB> relativeHull, Collection<Obstacle> obstacles)
static List<Vec3> remainingRoute(List<Vec3> controls, Vec3 position, double captureRadius)
static double detourCost(SplinePathNetwork network, List<Vec3> controls)
public static final double BLOCKED_COST
record Obstacle(UUID owner, List<AABB> bounds)
record Movement(UUID owner, List<Vec3> controls, List<AABB> hull, double speed)
record Traffic(List<Obstacle> berths, List<Movement> movements)
record Assessment(List<Vec3> controls, double exitDistance, UUID blocker)
record LaneCursor(UUID pathId, boolean reversed, double progress)
record SweepIntersection(double firstFraction, double secondFraction, Vec3 firstPosition, Vec3 secondPosition)
```

[Source: DockTrafficGeometry.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockTrafficGeometry.java)

</details>

<a id="api-docklanetraffic"></a>
<details>
<summary>DockLaneTraffic — usage and parameters</summary>

Routes/hulls use the documented shared frame and represent full travel envelopes. True indicates independently usable lanes; following/merging/crossing conflicts must remain coordinated rather than compared only at their centre lines.

```java
boolean separate = DockLaneTraffic.independent(firstRoute, firstHull,
        secondRoute, secondHull);
```

Calls and parameter types (`navigation`):

```text
static boolean independent(List<Vec3> first, List<AABB> firstHull, List<Vec3> second, List<AABB> secondHull)
```

[Source: DockLaneTraffic.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockLaneTraffic.java)

</details>

<a id="api-dockqueueplanning"></a>
<details>
<summary>DockQueuePlanning — usage and parameters</summary>

Control points define the entrance direction. Queue position, radius/spacing, and bottom clearance place an actual waiting hull behind it. Revalidate the holding point against live obstacles before moving.

```java
Vec3 waiting = DockQueuePlanning.behindEntrance(controls, queuePosition,
        hullRadius, spacing, bottomClearance);
```

Calls and parameter types (`navigation`):

```text
static Vec3 behindEntrance(List<Vec3> controls, int position, double radius, double spacing, double bottomClearance)
```

[Source: DockQueuePlanning.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/DockQueuePlanning.java)

</details>

<a id="api-routetrafficpriority"></a>
<details>
<summary>RouteTrafficPriority — usage and parameters</summary>

Participants are detached current route/motion/priority observations and settings is the host right-of-way policy. Apply per-vehicle decisions from the coherent fleet frame, not separate contradictory local views.

```java
var decisions = RouteTrafficPriority.resolveFleet(participants, settings);
```

Calls and parameter types (`navigation`):

```text
static Decision resolve( Participant subject, Collection<Participant> traffic, Settings settings )
static Decision resolveCoordinated(Participant subject, Collection<Participant> traffic, Settings settings)
static Map<UUID, Decision> resolveFleet(Collection<Participant> traffic, Settings settings)
static boolean requiresRetreat( Decision decision, double liveTravelClearance, double requiredClearance )
static double routeOccupancyCost(List<Vec3> controls, Collection<Participant> traffic, double clearance)
static boolean requestsDetour(Decision decision)
static Vec3 passingOffset(Decision decision, Vec3 travelDirection, double clearance)
static boolean prefersUpperPass(UUID subject, UUID other)
record Participant( UUID vehicleId, Vec3 position, Vec3 velocity, List<Vec3> route, SablePathfinder.RouteMode mode, double clearanceRadius, double verticalClearance, double expectedSpeed, List<AABB> hull )
record Settings( double coordinationDistance, double lookaheadDistance, double minimumTimeSeparation, double clearanceBuffer, double minimumTravelSpeed, double distanceTieTolerance )
record Decision( boolean conflict, boolean yield, UUID otherVehicleId, Encounter encounter, Vec3 conflictPosition, double distanceToConflict, double otherDistanceToConflict, double routeSeparation, double yieldDistance )
Encounter: NONE, CROSSING, SAME_DIRECTION, HEAD_ON
```

[Source: RouteTrafficPriority.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/RouteTrafficPriority.java)

</details>

<a id="api-trafficcoordinator"></a>
<details>
<summary>TrafficCoordinator — usage and parameters</summary>

Retain one coordinator for the participating fleet and close it on shutdown. Snapshot is detached; observe its frame tick and handle FOLLOW/WAIT/MOVE_ASIDE. The live host must revalidate clearance and authority before applying a directive.

```java
traffic.updateAsync(snapshot, settings);
var directive = traffic.directive(vehicleId);
```

Calls and parameter types (`navigation`):

```text
long frameTick()
void setStandoffTiming(long releaseTicks, long durationTicks)
Directive directive(UUID id)
boolean mayBypass(UUID id)
FleetSnapshot snapshot()
UUID refuelingTarget(UUID id)
Map<String, List<UUID>> laneQueues()
void updateAsync(FleetSnapshot next, RouteTrafficPriority.Settings settings)
void updateAsync(FleetSnapshot next, RouteTrafficPriority.Settings settings, EscapeProbe exactProbe)
void close()
void update(long tick, Collection<Vehicle> vehicles, RouteTrafficPriority.Settings settings, EscapeProbe probe)
void invalidate(UUID id, long tick)
public static final long DEFAULT_STANDOFF_RELEASE_TICKS
public static final long DEFAULT_STANDOFF_RELEASE_DURATION
Action: FOLLOW, WAIT, MOVE_ASIDE
Clearance: CLEAR, BLOCKED, PENDING
EscapeProbe.Clearance test(UUID vehicleId, Vec3 start, Vec3 target)
record Lane(String id, double progress)
record Vehicle(RouteTrafficPriority.Participant participant, boolean movable, boolean blocked, boolean reroutable, Lane lane)
record Motion(Vec3 start, Vec3 target, UUID clearingFor, long startedTick)
record Directive(RouteTrafficPriority.Decision traffic, Action action, Motion motion)
```

[Source: TrafficCoordinator.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/TrafficCoordinator.java)

</details>

<a id="api-fleetsnapshot"></a>
<details>
<summary>FleetSnapshot — usage and parameters</summary>

Lists/maps are coherent detached observations for the same tick: vehicles, UUID-keyed telemetry, dock/berth state, and UUID-keyed WorldSurvey. Capture on the owner thread before a planning job; do not embed live world objects in the telemetry.

```java
var snapshot = new FleetSnapshot(gameTick, vehicles, telemetry, docks, surveys);
```

Calls and parameter types (`navigation`):

```text
record FleetSnapshot(long tick, List<TrafficCoordinator.Vehicle> vehicles, Map<UUID, Telemetry> telemetry, List<Dock> docks, Map<UUID, WorldSurvey> surveys, double minimumCruiseHeight)
FleetSnapshot(long tick, List<TrafficCoordinator.Vehicle> vehicles, Map<UUID, Telemetry> telemetry, List<Dock> docks, Map<UUID, WorldSurvey> surveys)
static List<QueueEntry> resolveQueue(List<QueueEntry> queue, Map<UUID, UUID> vehicles)
record Fuel(double ratio, double remainingTicks, boolean infinite)
record Telemetry(Vec3 position, Vec3 velocity, Vec3 heading, Vec3 orientation, Vec3 destination, Fuel fuel, Set<UUID> ownedBodies, Set<UUID> refuelingDocks)
record QueueEntry(UUID vehicleId, long sequence, long queuedAt, boolean assigned, boolean committed)
record Berth(String id, Vec3 position, Vec3 heading, Vec3 up, net.minecraft.world.phys.AABB bounds, boolean airborne)
record Dock(UUID id, Vec3 position, Vec3 velocity, Vec3 heading, Set<String> capabilities, List<QueueEntry> queue, int berths, List<Berth> geometry)
```

[Source: FleetSnapshot.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/navigation/FleetSnapshot.java)

</details>

A berth lease, a lane assignment, and a physical connector lock represent different stages. Retain occupied/exit clearance until the hull has actually cleared it. `observeOccupancy`, `vacateBerth`, `retainExitClearance`, and access invalidation keep the scheduler's model consistent with the real craft.

`TrafficCoordinator.updateAsync` plans against a detached snapshot. The host revalidates movement clearance, applies the directive, and `close`s its coordinator when removed. Do not treat an earlier frame's unblocked route as a permanent reservation.

`shipping.LogisticsBindings` groups item/fluid/fuel/energy endpoints separately from movement controls. `ShipLogisticsRun` stores a named shared resource run with stable endpoints. `FuelBurnTracker` meters depletion separately per resource, keeping FE, item counts, and fluid volumes in distinct units. `RefuelingDiversion` retains the original command while the host docks/replenishes and resumes only when ready. `ScheduleConditionGroups` edits ordered AND conditions and OR branches without dropping their typed configuration.

## Chat, Titles, Names, and Seats

Listen for accepted player chat through the server-owned `chat.ServerChatApi`:

```java
var listener = ServerChatApi.listen(server, message -> {
    ChatArguments.capture("!engine", message.text()).ifPresent(arguments -> handle.accept(arguments));
});
```

`handle` is your command parser callback. Check `message.playerId`/`playerName` with the intended `ChatPlayerFilter` before acting. Close `listener` when its host ends. `intercept` is for a feature deliberately consuming chat; an ordinary observer should use `listen`.

`send`, `sendToPlayers`, and `sendNearby` deliver literal messages to the host-approved audience. `ChatPlayers` parses/formats stable player identifiers and `OnlinePlayerSelection` retains offline identities while editing currently online selections. `ServerTitleApi` supplies title/subtitle/actionbar/timing/clear/reset operations with explicit audience, text, and animation data.

`discovery.INamedBlockEntity` exposes a custom player-facing name. `BlockEntityNames.apply` uses that native contract before retaining a generic discovery label. Names help selection; they are not unique persistent device identities.

`seat.MountedSeatRegistry.register(id, provider)` lets a seat supplied by your mod participate in shared occupancy. Its provider tests a live block and can report occupancy/player seating. `SeatData` exposes `seated` and `player` data ports through the same contract.

`zipline.ZiplineRider` lets an existing entity receive attached/detached/moved callbacks from a powered zipline. `ziplineMoved` receives grip position and travel direction; use them in that entity's own movement lifecycle. `ZiplineHandoffSpline` supplies the shared handoff geometry without prescribing the entity implementation.

## Doors and Hanging Movement

`scm.ShipDoorApi.register(adapter)` makes your own door type available to ship entrance discovery. The `DoorAdapter` declares supported state, root half, facing, and the real `setOpen` operation. Return unsupported for unrelated states and change the actual door through its normal lifecycle.

`ShipDoorControl.replace` retains mapped entrance references. `apply(level, sideMask)` requests the selected sides, while `close` retains closure work for the owner thread. Close the opened entrances before releasing a dock connector or ending the controlling operation. Door discovery uses the live craft's bodies, while the adapter contract avoids a dependency on your door class.

`ScmTarget` stores a stable scoped block target with optional signal position/face/control channel. Use its stable identity functions for maps and deduplication so two independently addressed controls do not collapse into one block-only entry.

`entity.HangingEntityMotion.follow` applies a world grip/gap through the entity's supported hanging path. `feetBelowGrip` and `velocity` supply common geometry, `keepAlive` retains an active player hold, and `release` ends it. This works with `ZiplineRider` callbacks without competing with the player's normal movement packets.

[Wiki Home](README.md)
