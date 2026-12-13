# Gadgets & Gizmos Library Tablet

The tablet APIs let you add apps to Gadgets & Gizmos and other compatible tablet hosts.
Register the app and its server actions through `tablet`, then add its renderer through `client.tablet`.

## Contents

- [App Registration](#app-registration)
- [Client Rendering](#client-rendering)
- [App Data](#app-data)
- [Reader Mode](#reader-mode)
- [Bindings](#bindings)
- [Placed and Projected Tablets](#placed-and-projected-tablets)
- [Notifications and Appearance](#notifications-and-appearance)
- [Host Integration](#host-integration)
- [Renderer Lifecycle and Drafts](#renderer-lifecycle-and-drafts)
- [App Controls and Inventory Views](#app-controls-and-inventory-views)
- [App Access and Entitlements](#app-access-and-entitlements)
- [Launcher, Icons, and Cards](#launcher-icons-and-cards)
- [Wireless Device Ownership](#wireless-device-ownership)

## App Registration

To add an app, give it a stable ID, at least one tab, and a server action handler. Register once during common setup:

```java
var APP = ResourceLocation.fromNamespaceAndPath("yourmod", "tools");
var tab = new TabletTabDefinition("main", Component.literal("Tools"), List.of("ping"));
var app = new TabletAppDefinition(APP, Component.literal("Tools"),
        Component.literal("Tools for your machines."), 0x5BA8D9, List.of(tab));

TabletAppRegistry.register(app, (ctx, action) -> {
    if (!"main".equals(action.tabId()) || !"ping".equals(action.actionId())) {
        return TabletActionHandler.Result.failure(Component.literal("Unknown action"));
    }
    return TabletActionHandler.Result.success(Component.literal("Ready"));
});
```

`APP` is reused in the examples below. Keep its ID and action names the same on the client and server.

`TabletActionContext` supplies the server player, tablet stack, optional target, and source-tablet identity. Validate arguments and target access before changing anything. Return a result so the host can show whether the action succeeded.

| Definition setting | Use |
| --- | --- |
| [tabs](#api-table-0-tabs) | Ordered tabs and the action IDs each exposes. |
| [icon](#api-table-0-icon) | Optional texture; defaults to `textures/gui/apps/<app path>.png` in the app's namespace. |
| [sharedDataKeys](#api-table-0-shareddatakeys) | Keys intentionally shared through the storage API. |
| [builtIn](#api-table-0-builtin) | Host-owned app flag. External apps use the shorter constructors' default of false. |

<a id="api-table-0-tabs"></a>
<details>
<summary>tabs — usage and parameters</summary>

Each tab has a stable string ID, readable title, and action-ID list. Pass the ordered List<TabletTabDefinition> to your app definition; the action names must match the server handlers.

```java
var tab = new TabletTabDefinition("main", Component.literal("Tools"), List.of("pair"));
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletAppDefinition.java)

</details>

<a id="api-table-0-icon"></a>
<details>
<summary>icon — usage and parameters</summary>

iconId is a ResourceLocation for your app texture. Other arguments retain their normal app-definition meanings. The shorter constructor uses the default icon path.

```java
var app = new TabletAppDefinition(appId, title, description, accent, tabs, iconId);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletAppDefinition.java)

</details>

<a id="api-table-0-shareddatakeys"></a>
<details>
<summary>sharedDataKeys — usage and parameters</summary>

The final set declares data keys intentionally shared through the host store. Private per-app data stays on its own updateApp path; declaring a key is not world-target permission.

```java
var app = new TabletAppDefinition(appId, title, description, accent, tabs, iconId, Set.of("Status"));
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletAppDefinition.java)

</details>

<a id="api-table-0-builtin"></a>
<details>
<summary>builtIn — usage and parameters</summary>

The short constructor creates an external app with builtIn false. Keep the host-owned flag for actual built-in applications; external extensions must not use it to bypass entitlement checks.

```java
var externalApp = new TabletAppDefinition(appId, title, description, accent, tabs);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletAppDefinition.java)

</details>

Use `registerIfAbsent` when repeated registration is intended. Ordinary `register` rejects an existing ID.

## Client Rendering

Register your `TabletAppClientRenderer` during client setup:

```java
TabletAppClientRegistry.register(APP, renderer);
```

The renderer creates a `TabletAppClientState` for each screen session. Put its controls, focus, and unsaved text there.

Inside `render`, `ctx` is the supplied `TabletAppClientContext` and `panel` is that state's `TabletAppPanel`:

```java
panel.begin(ctx);
panel.text(ctx, "Machine tools", 8, 8, ctx.width() - 16, 0xFFFFFF);
panel.button(ctx, 8, 28, 90, 20, "Ping", true,
        () -> ctx.actions().send("ping", ""));
```

Forward `mouseClicked` to `panel.click(x, y, button)`. For text fields, forward key/character input too. Use the same state for drawing and input.

`ctx.data()` is the host's copied app snapshot. `ctx.actions()` sends action requests. The host turns the string value into its `TabletAction.arguments` schema, so use the argument names expected by that host.

`ctx.ui()` supplies host dialogs and navigation. For example, from a button callback:

```java
ctx.ui().editText("Name", "", 64,
        value -> ctx.actions().send("rename", value));
ctx.ui().selectTab("main");
```

Register `rename` in the relevant tab and handle it on the server before using that request in your app.

## App Data

Use the host's installed store. On the server, with its verified `tabletId`:

```java
if (TabletStorageApi.available()) {
    TabletStorageApi.storage().updateApp(tabletId, APP, data -> {
        data.putString("Label", "Engine room");
        return data;
    });
}
```

Changing a tag returned by `app(tabletId, APP)` does not save it. Use `updateApp` for mutations and let the host publish the updated snapshot.

Use `updateTablet` for tablet-wide settings. For shared app data, declare its key in `TabletAppDefinition`, then use `shared`/`updateShared`. The unavailable store returns empty data and refuses installation changes; it is not persistence.

## Reader Mode

Reader mode lets an app select a block in the world. It needs two calls: register the server selection action, then ask the client host to begin that action.

### Save a Selected Target

For an app that accepts the targets allowed by its host, register a binding action during common setup:

```java
TabletReaderApps.registerBinding(APP, "pair");
```

Add `pair` to the app tab's action list. The library saves/selects the binding after a successful selection. The first registered reader action supplies the app's default Reader action.

Start it from the renderer's button callback:

```java
panel.button(ctx, 8, 52, 110, 20, "Select Target", !ctx.ui().placed(),
        () -> ctx.ui().beginReader("pair"));
```

`beginReader("pair")` asks the held-tablet host to record the pending action and close its screen. The player then uses the tablet on the target. Setting `READER` alone does not supply the pending action.

### Handle a Selection Yourself

Use a custom registration instead of `registerBinding` when your app needs to check a target or perform work. This variant only accepts block entities implementing [BlockEntityDataProvider](../src/main/java/com/rieno/gadgetsandgizmos/lib/probe/BlockEntityDataProvider.java):

```java
TabletReaderApps.register(APP, "pair", true, selection -> {
    if (!(selection.blockEntity() instanceof BlockEntityDataProvider)) {
        return TabletReaderApps.Result.rejected(
                Component.literal("Select a supported machine"));
    }
    return new TabletReaderApps.Result(true, false,
            Component.literal("Machine selected"));
});
```

`BlockEntityDataProvider` is in `probe`; it is one example of an app-specific eligibility check. Use the contract your app needs.

The `true` argument enables automatic binding storage after success. Register one handler per app/action ID; do not register this and `registerBinding` for the same ID.

The callback runs on the server through the host's Reader dispatch. `selection` supplies the source context, target binding, dimension, state, optional block entity, and clicked face. Use these to perform your app's operation without importing the host screen/item class.

| Result | Behaviour requested from the host |
| --- | --- |
| [accepted()](#api-table-1-accepted) | Succeed and finish selecting. |
| [next()](#api-table-1-next) | Succeed and keep selecting. |
| [rejected(message)](#api-table-1-rejected-message) | Reject the target and keep selecting. |
| [new Result(success, repeat, message)](#api-table-1-new-result-success-repeat-message) | Set both flags and a message explicitly. |

<a id="api-table-1-accepted"></a>
<details>
<summary>accepted() — usage and parameters</summary>

Use inside the server Reader handler after accepting this target. Success finishes selection; binding saving depends on the registration’s saveBinding policy.

```java
return TabletReaderApps.Result.accepted();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletReaderApps.java)

</details>

<a id="api-table-1-next"></a>
<details>
<summary>next() — usage and parameters</summary>

Use after successfully processing this target when the host should keep Reader selection active for another target.

```java
return TabletReaderApps.Result.next();
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletReaderApps.java)

</details>

<a id="api-table-1-rejected-message"></a>
<details>
<summary>rejected(message) — usage and parameters</summary>

The Component explains why this target failed. The result leaves repeat selection enabled; it does not save a successful target.

```java
return TabletReaderApps.Result.rejected(Component.literal("Select a supported machine"));
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletReaderApps.java)

</details>

<a id="api-table-1-new-result-success-repeat-message"></a>
<details>
<summary>new Result(success, repeat, message) — usage and parameters</summary>

The first boolean reports success and the second whether selection repeats. Message is a Component. Host dispatch must apply those flags to its pending action and publish fresh app data.

```java
return new TabletReaderApps.Result(true, false, Component.literal("Machine paired"));
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletReaderApps.java)

</details>

The library saves reader metadata after success. The host shows the result and handles mode changes/reopening. For the Gadgets & Gizmos held tablet, a successful non-repeating selection returns to the app.

To cancel through a supported host UI:

```java
ctx.ui().setInteractionMode(TabletInteractionMode.STANDARD);
```

### Dispatch From Your Own Tablet Host

Existing compatible hosts already do this. For your own host, after verifying the held tablet, pending action, target, access, and reach on the server, create the context and dispatch:

```java
var source = new TabletActionContext(player, tabletStack, scope, localPos,
        false, tabletId, null, null);
var target = new TabletBinding("machine", scope, localPos, "Selected machine");
var context = new TabletReaderApps.Context(source, APP, pendingAction, target,
        dimension, blockState, blockEntity, clickedFace);
var result = TabletReaderApps.selected(APP, context);
```

Here `scope`/`localPos` identify the validated target, `dimension` is its actual dimension ID, and the block/face values come from the server interaction. `tabletId` is the host's saved tablet identity. The shorter `TabletActionContext` constructor leaves `sourceTabletId` null, so it cannot identify the app data to update.

Use `result.success()` and `repeat()` to update the host's pending state. Publish fresh app data and reopen when your flow finishes. Implement `TabletAppClientUi.beginReader` in a custom host; its default is a no-op.

## Bindings

Read the server selection or the copy in a renderer snapshot:

```java
var selected = TabletBindings.selected(tabletId, APP); // Server storage
var visible = TabletBindings.selected(ctx.data());    // Client snapshot
var lastRead = TabletReaderApps.lastTarget(ctx.data());
```

These are separate server/client examples. `selected` can be null before anything is paired.

| Method | Use |
| --- | --- |
| [list](#api-table-2-list) | Read the saved bindings. |
| [save](#api-table-2-save) | Add/update a binding and select it by default. |
| [select](#api-table-2-select) | Select an existing binding by its key. |
| [remove](#api-table-2-remove) | Remove a binding and clear its selection if selected. |

<a id="api-table-2-list"></a>
<details>
<summary>list — usage and parameters</summary>

Use verified tablet UUID and registered app ID on the server. The CompoundTag overload reads the client app snapshot without accessing persistence.

```java
var bindings = TabletBindings.list(tabletId, appId);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletBindings.java)

</details>

<a id="api-table-2-save"></a>
<details>
<summary>save — usage and parameters</summary>

Binding contains type, optional scope, local BlockPos, and label. True also selects it. Keep dimension metadata separately when the host supports cross-dimension targets.

```java
TabletBindings.save(tabletId, appId, binding, true);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletBindings.java)

</details>

<a id="api-table-2-select"></a>
<details>
<summary>select — usage and parameters</summary>

The key comes from an existing saved TabletBinding. Check the result and refresh the snapshot; do not invent a key from a display label.

```java
boolean selected = TabletBindings.select(tabletId, appId, binding.key());
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletBindings.java)

</details>

<a id="api-table-2-remove"></a>
<details>
<summary>remove — usage and parameters</summary>

Remove the actual binding in this app’s saved list. Its selection is cleared if necessary. Validate the player’s permission to edit this tablet first.

```java
TabletBindings.remove(tabletId, appId, binding);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletBindings.java)

</details>

`TabletBinding` stores type, optional sublevel, local position, and label. It does not store a dimension. Successful reader metadata under `ReaderTarget` also includes dimension, face, and block ID. Preserve dimension information if your host supports targets across dimensions.

## Placed and Projected Tablets

Offer an app only when a placed tablet is mounted on a supported block:

```java
TabletContextualApps.register(APP,
        support -> support instanceof BlockEntityDataProvider);
```

A contextual app is hidden from the normal catalogue. Use `ctx.ui().placed()`/`projected()` when a control needs a different interaction flow.

Use `ctx.left()`, `top()`, `width()`, and `height()` for content bounds. Renderers owning a larger frame use `ownsAppSurface`/`ownsTabletSurface` and `ctx.forSurface()`. Keep picking aligned with those same bounds.

`MountedTabletState` stores a placed tablet's tab/presentation. `TabletInventoryLayout` and `TabletMenuInventory` align app inventory controls with real host slots.

## Notifications and Appearance

Post a notification on the server using the host's tablet ID:

```java
TabletNotifications.post(tabletId, APP,
        new TabletNotification("ready", "Machine ready", "Processing finished", 0x5BA8D9));
```

Use a stable notification ID for a condition, then dismiss or clear it when resolved. `TabletAppDescriptions` adds a longer listing; `TabletAppIcons` supplies code-rendered icons.

For hosts with paid apps, `TabletAppPrice`, `TabletAppPurchaseScope`, and the entitlement store describe cost and player/device ownership. Installation, entitlement, and permission to use a target are separate host decisions.

## Host Integration

An extension app uses the installed services. A new tablet host supplies `TabletStorage`, action transport, app snapshots, and per-app [TabletAppClientSession](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientSession.java) state.

Install the server's store with `TabletStorageApi.install(store)` and uninstall that same instance when the server stops. Return detached data and apply updates atomically. Clear client sessions when their tablet/owner changes, retaining drafts only where intended.

## Renderer Lifecycle and Drafts

An app renderer is shared; its `TabletAppClientState` belongs to one screen session. Implement `saveDraft` and `loadDraft` when an unfinished form should survive reopening:

```java
@Override public CompoundTag saveDraft() {
    var draft = new CompoundTag();
    draft.putString("Name", panel.value("name"));
    return draft;
}
```

Here `panel` belongs to that state. Restore the same field ID with `panel.setValue` in `loadDraft`. Draft data is local UI state; accepting a draft still uses the app's server action.

| Renderer hook | Use |
| --- | --- |
| [createScreenState](#api-table-3-createscreenstate) | Create controls, selections, and local drafts for that screen. |
| [render](#api-table-3-render) | Draw against the supplied snapshot and bounds. |
| [refresh](#api-table-3-refresh) | Reconcile an arriving server snapshot without discarding unrelated unfinished text. |
| [mouseClicked](#api-table-3-mouseclicked), [mouseDragged](#api-table-3-mousedragged), [mouseReleased](#api-table-3-mousereleased), [mouseScrolled](#api-table-3-mousescrolled) | Route gestures to those same controls. |
| [keyPressed](#api-table-3-keypressed), [keyReleased](#api-table-3-keyreleased), [chatTyped](#api-table-3-chattyped) | Route focus, shortcuts, key releases, and characters. |
| [ownsAppSurface](#api-table-3-ownsappsurface), [ownsTabletSurface](#api-table-3-ownstabletsurface) | Opt into drawing a larger region; use `ctx.forSurface()` for its matching context. |

<a id="api-table-3-createscreenstate"></a>
<details>
<summary>createScreenState — usage and parameters</summary>

stateFactory creates your existing state implementation, including controls/drafts. Create a fresh state per screen session; the registered renderer itself is shared.

```java
@Override public TabletAppClientState createScreenState() { return stateFactory.get(); }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-render"></a>
<details>
<summary>render — usage and parameters</summary>

Use within the renderer hook with its supplied context and state-owned panel. Coordinates are relative GUI units; begin clears previous-frame hit regions.

```java
panel.begin(ctx);
panel.text(ctx, "Tools", 8, 8, ctx.width() - 16, 0xFFFFFF);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-refresh"></a>
<details>
<summary>refresh — usage and parameters</summary>

refreshState reconciles the copied arriving server data with this screen state. Preserve unrelated unfinished input; refreshing a view is not saving its draft.

```java
@Override public void refresh(TabletAppClientContext ctx, TabletAppClientState state) {
    refreshState.accept(ctx.data(), state);
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-mouseclicked"></a>
<details>
<summary>mouseClicked — usage and parameters</summary>

Inside the hook, forward to the same state-owned panel rendered this frame. Coordinates must match its canvas; return whether it handled the gesture.

```java
return panel.click(mouseX, mouseY, button);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-mousedragged"></a>
<details>
<summary>mouseDragged — usage and parameters</summary>

dragControl is your existing control callback, not a library singleton. Forward only to the active state-owned drag using the coordinates supplied by the renderer hook.

```java
return dragControl.dragTo(mouseX, mouseY, button, deltaX, deltaY);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-mousereleased"></a>
<details>
<summary>mouseReleased — usage and parameters</summary>

releaseControl is your control’s release callback. Forward even when the pointer has left its original hit region so a held drag does not remain stuck.

```java
return releaseControl.release(mouseX, mouseY, button);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-mousescrolled"></a>
<details>
<summary>mouseScrolled — usage and parameters</summary>

scrollControl is your state-owned scrolling callback. Use horizontal/vertical deltas separately and return handled only for its current region.

```java
return scrollControl.scroll(mouseX, mouseY, scrollX, scrollY);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-keypressed"></a>
<details>
<summary>keyPressed — usage and parameters</summary>

Forward to the focused state-owned control. scanCode remains available to custom key bindings; the panel helper accepts keyCode and modifier flags.

```java
return panel.keyPressed(keyCode, modifiers);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-keyreleased"></a>
<details>
<summary>keyReleased — usage and parameters</summary>

releaseKey is your existing three-argument key-release callback. Release held actions even when focus changes; do not infer release from a missing keyPressed call.

```java
return releaseKey.test(keyCode, scanCode, modifiers);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-chattyped"></a>
<details>
<summary>chatTyped — usage and parameters</summary>

codePoint is the typed character supplied by the hook; this is separate from key-code shortcuts. Forward to the focused state-owned text control.

```java
return panel.charTyped(codePoint);
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-ownsappsurface"></a>
<details>
<summary>ownsAppSurface — usage and parameters</summary>

Opt in only when your renderer draws the entire app region. Use ctx.forSurface() to obtain the matching expanded drawing/input context.

```java
@Override public boolean ownsAppSurface() { return true; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

<a id="api-table-3-ownstabletsurface"></a>
<details>
<summary>ownsTabletSurface — usage and parameters</summary>

Opt in when your renderer owns the surrounding tablet frame too. The host uses this to choose chrome/bounds; it does not transfer server authority over the tablet.

```java
@Override public boolean ownsTabletSurface() { return true; }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletAppClientRenderer.java)

</details>

For a new tablet host, retain a `TabletAppClientSession`, bind it to the actual owner/tablet with `bindDrafts(scope, tabletId)`, and obtain app state with `stateFor`. `saveDrafts` retains unfinished fields. `clear` releases the active session; change scope when the server or tablet changes so drafts cannot leak into another device.

## App Controls and Inventory Views

`TabletAppPanel` uses coordinates relative to the current app bounds. `begin` clears the previous frame's hit regions, so call it before declaring the current controls. `begin(ctx, false)` leaves background painting to your renderer.

For a compact text field and save button inside `render`:

```java
panel.input(ctx, "name", 8, 8, 140, "Machine name");
panel.button(ctx, 8, 32, 80, 20, "Save", true,
        () -> ctx.actions().send("rename", panel.value("name")));
```

The field ID is local to this panel state. Register/handle `rename` as described above. `paintedInput` and the `paintedButton` overloads use the same behaviour with custom artwork; `progress`, `wrap`, and `error` supply common readouts.

| API | Use |
| --- | --- |
| [TabletSelectDropdown](#api-tabletselectdropdown) | Index-based single selection. Read `selected` after forwarding its events. |
| [TabletMultiSelectDropdown](#api-tabletmultiselectdropdown) | Checklist of stable option IDs; read `selectedIds`. |
| [TabletSearchDropdown](#api-tabletsearchdropdown) | Search a long string catalogue with bounded scrolling. |
| [TabletLayout](#api-tabletlayout) | Fit/stretch logical app coordinates and project rectangles for drawing and hit testing. |
| [TabletInventoryView](#api-tabletinventoryview) | Page a host's cargo snapshot, retaining offset and selected resource. Its refresh callback requests another server page. |
| [TabletResourceGauge](#api-tabletresourcegauge), [FluidGaugeLayout](#api-fluidgaugelayout) | Draw FE or shared-capacity fluid totals. Fluid segments share one capacity rather than each appearing to have a full tank. |
| [TabletInventoryLayout](#api-tabletinventorylayout), [TabletMenuInventory](#api-tabletmenuinventory) | Place and describe real menu slots. The host owns item movement and the carried stack. |

<a id="api-tabletselectdropdown"></a>
<details>
<summary>TabletSelectDropdown — usage and parameters</summary>

Create the dropdown once in `TabletAppClientState`. `ctx` supplies the canvas; x/y are app GUI coordinates and width is in GUI pixels. Forward `mouseClicked` and `keyPressed` to this same instance. The result is an option index; translate it to your stable server mode ID before sending an edit.

```java
var choice = new TabletSelectDropdown(List.of(
        Component.literal("Manual"), Component.literal("Automatic")));
choice.render(ctx, 8, 8, 120);
int modeIndex = choice.selected();
```

Calls and parameter types (`client.tablet`):

```text
TabletSelectDropdown(List<? extends Component> options)
int selected()
void render(TabletAppClientContext ctx, int x, int y, int width)
boolean mouseClicked(double x, double y, int mouseButton)
boolean keyPressed(int key)
void close()
```

[Source: TabletSelectDropdown.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletSelectDropdown.java)

</details>

<a id="api-tabletmultiselectdropdown"></a>
<details>
<summary>TabletMultiSelectDropdown — usage and parameters</summary>

Each option has a stable ID and displayed label. Retain the control in the app state, forward its click/key events, and send selected IDs through the validated host action. `close()` closes its popup when changing tabs.

```java
var choice = new TabletMultiSelectDropdown(List.of(
        new TabletMultiSelectDropdown.Option("engine", "Engine")));
choice.render(ctx, 8, 8, 140, "Targets");
Set<String> targets = choice.selectedIds();
```

Calls and parameter types (`client.tablet`):

```text
TabletMultiSelectDropdown(List<Option> options)
void render(TabletAppClientContext ctx, int x, int y, int width, String label)
void renderPainted(TabletAppClientContext ctx, GuiTextureRegion normal, GuiTextureRegion selectedTexture, int x, int y, int width, int height, String label)
boolean mouseClicked(double x, double y, int mouseButton)
boolean keyPressed(int key)
Set<String> selectedIds()
void close()
record Option(String id, String label)
```

[Source: TabletMultiSelectDropdown.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletMultiSelectDropdown.java)

</details>

<a id="api-tabletsearchdropdown"></a>
<details>
<summary>TabletSearchDropdown — usage and parameters</summary>

`options` is a list of strings, `selected` is the initial value, x/y/width describe its GUI bounds, and `accept` is a `Consumer<String>`. Forward click, scroll, key, and character events while `isOpen()`; retain it rather than recreating the search text every frame.

```java
var choice = new TabletSearchDropdown(options, selected, x, y, 140, accept);
choice.render(graphics, font);
```

Calls and parameter types (`client.tablet`):

```text
TabletSearchDropdown(List<String> options, String initial, int x, int y, int width, Consumer<String> selected)
boolean isOpen()
void render(GuiGraphics graphics, Font font)
boolean mouseClicked(double mouseX, double mouseY, int button)
boolean mouseScrolled(double amount)
boolean charTyped(char ch)
boolean keyPressed(int key)
```

[Source: TabletSearchDropdown.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletSearchDropdown.java)

</details>

<a id="api-tabletlayout"></a>
<details>
<summary>TabletLayout — usage and parameters</summary>

Constructor dimensions are logical GUI units. `fit` preserves their aspect ratio inside the supplied available bounds; `stretch` permits separate X/Y scales. Use the projected rectangle for both rendering and `contains` hit testing.

```java
var layout = new TabletLayout(256, 160);
var bounds = layout.fit(left, top, availableWidth, availableHeight);
var button = layout.project(bounds, new TabletLayout.Rect(8, 8, 80, 20));
```

Calls and parameter types (`client.tablet`):

```text
record TabletLayout(int logicalWidth, int logicalHeight)
Bounds fit(int left, int top, int availableWidth, int availableHeight)
Bounds stretch(int left, int top, int availableWidth, int availableHeight)
Rect project(Bounds bounds, Rect logical)
record Bounds(int left, int top, int width, int height, double scaleX, double scaleY)
record Rect(int left, int top, int width, int height)
```

[Source: TabletLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletLayout.java)

</details>

<a id="api-tabletinventoryview"></a>
<details>
<summary>TabletInventoryView — usage and parameters</summary>

Retain `inventoryView` in app state. The height is the available GUI height; `requestPage` is an `IntConsumer` asking the server for the selected page offset. The data must be the host cargo snapshot expected by this view. `save/load` retains browsing state, not inventory contents.

```java
inventoryView.render(ctx, panel, ctx.data(), 120, requestPage);
CompoundTag draft = inventoryView.save();
```

Calls and parameter types (`client.tablet`):

```text
int offset()
ResourceLocation selected()
void render(TabletAppClientContext ctx, TabletAppPanel panel, CompoundTag data, int height, IntConsumer refresh)
void move(CompoundTag data, int delta, IntConsumer refresh)
CompoundTag save()
void load(CompoundTag data)
```

[Source: TabletInventoryView.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletInventoryView.java)

</details>

<a id="api-tabletresourcegauge"></a>
<details>
<summary>TabletResourceGauge — usage and parameters</summary>

Amounts/capacities are longs in FE or millibuckets. `fluid` supplies the fluid identity/components used for its appearance. Coordinates and dimensions are GUI pixels. Use one shared capacity when drawing several fluid rows; `fluids` accepts `FluidGaugeLayout` contents.

```java
TabletResourceGauge.energy(graphics, storedFe, capacityFe, x, y, 12, 60);
TabletResourceGauge.fluid(graphics, fluid, amountMb, capacityMb, x + 16, y, 12, 60);
```

Calls and parameter types (`client.tablet`):

```text
static void fluid(GuiGraphics graphics, FluidStack stack, long amount, long capacity, int x, int y, int width, int height)
static void fluids(GuiGraphics graphics, java.util.List<FluidGaugeLayout.FluidAmount> fluids, long capacity, int x, int y, int width, int height)
static void fluidFill(GuiGraphics graphics, FluidStack stack, long amount, long capacity, int x, int y, int width, int height)
static void fluidsFill(GuiGraphics graphics, java.util.List<FluidGaugeLayout.FluidAmount> fluids, long capacity, int x, int y, int width, int height)
static void energy(GuiGraphics graphics, long amount, long capacity, int x, int y, int width, int height)
```

[Source: TabletResourceGauge.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletResourceGauge.java)

</details>

<a id="api-fluidgaugelayout"></a>
<details>
<summary>FluidGaugeLayout — usage and parameters</summary>

The rows come from the host fluid snapshot, the long capacity is shared by all rows, and `100` is the gauge width. Each returned segment has an offset/width and original fluid amount. Use those values without assigning the full capacity to every fluid.

```java
var fluids = FluidGaugeLayout.contents(snapshot.getList("Fluids", Tag.TAG_COMPOUND));
var segments = FluidGaugeLayout.segments(fluids, sharedCapacity, 100);
```

Calls and parameter types (`client.tablet`):

```text
static List<FluidAmount> contents(ListTag rows)
static List<Segment> segments(List<FluidAmount> fluids, long capacity, int width)
record FluidAmount(FluidStack fluid, long amount)
record Segment(FluidAmount contents, int offset, int width)
```

[Source: FluidGaugeLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/FluidGaugeLayout.java)

</details>

<a id="api-tabletinventorylayout"></a>
<details>
<summary>TabletInventoryLayout — usage and parameters</summary>

Width and top offsets are GUI pixels; columns/rows describe the storage grid. Use the resulting storage/player grid coordinates when adding real menu slots and drawing their backgrounds. `split(contentWidth)` supplies the common side-by-side layout.

```java
var layout = TabletInventoryLayout.stacked(176, 8, 90, 9, 3);
```

Calls and parameter types (`tablet`):

```text
record TabletInventoryLayout(Grid storage, Grid inputs, Grid outputs, Grid inventory, Grid hotbar)
static TabletInventoryLayout split(int contentWidth)
static TabletInventoryLayout stacked(int width, int storageTop, int playerTop, int columns, int rows)
record Grid(int left, int top, int columns, int rows)
```

[Source: TabletInventoryLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/tablet/TabletInventoryLayout.java)

</details>

<a id="api-tabletmenuinventory"></a>
<details>
<summary>TabletMenuInventory — usage and parameters</summary>

The host supplies this description of its real native menu. A null result means no supported inventory surface. Use its declared slots/layout; carried-stack changes and transfers stay with that menu rather than app snapshot NBT.

```java
var inventory = ctx.ui().inventory();
if (inventory != null) inventory.renderBackgrounds(ctx.graphics());
```

Calls and parameter types (`client.tablet`):

```text
record TabletMenuInventory(AbstractContainerMenu menu, int left, int top)
void renderBackgrounds(GuiGraphics graphics)
static void background(GuiGraphics graphics, int x, int y)
```

[Source: TabletMenuInventory.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tablet/TabletMenuInventory.java)

</details>

Close open dropdowns when changing tabs. A rendered inventory snapshot is for browsing; transfers go through the host's real inventory/menu path.

## App Access and Entitlements

`TabletAppAccess.canUse` accepts a built-in app or checks the installed entitlement store for an external app under the selected purchase scope:

```java
boolean allowed = TabletAppAccess.canUse(app, purchaseScope, playerId, tabletId);
```

`app` is the registered definition, `purchaseScope` is the host's selected `TabletAppPurchaseScope`, and the UUIDs are authenticated identities. Check this on the server before launch/use; hiding a launcher icon is only presentation.

`TabletAppPrice` describes an item ID/count, with `FREE` for no charge. `TabletAppEntitlementStore` supplies `owns`, `grant`, and `revoke`. A host installs its persistent store through `TabletAppEntitlementApi.install` and uninstalls that same instance on shutdown. These APIs do not take payment themselves: the host validates and completes the transaction before granting ownership.

A free external app still follows the host's entitlement policy; `TabletAppPrice.FREE` does not itself install or grant it. The unavailable entitlement store denies external ownership checks.

Installation is separate from entitlement. A purchased app still needs installation on the chosen tablet, and neither purchase nor installation grants permission to a machine in the world.

## Launcher, Icons, and Cards

`TabletAppDescriptions` supplies catalogue text independently of a renderer. `TabletAppIcons` supplies custom client drawing; `TabletAppIconStyle` configures fallback colour/item artwork. A host synchronizing styles uses `TabletAppIconStyles.apply` and clears them when leaving that server.

`TabletLauncherThemes` discovers launcher artwork in `textures/gui/apps/screens` and theme metadata in `tablet/launcher_themes`. `TabletLauncherResources` and `TabletLauncherLayout` resolve and arrange the chosen client presentation. Keep namespaced resources in your own pack/mod.

Record launches through the live store so a host's frequent-app list can use them:

```java
TabletAppUsage.recordLaunch(TabletStorageApi.storage(), tabletId, APP);
```

`mostUsed(installed, settings, limit)` ranks the installed definitions against that tablet's settings. Call `recordLaunch` for an accepted launch rather than each rendered frame.

For a control-card app, `ControlCardStyle` stores size/colour/icon separately from live control values. `ControlCardGrid.arrange(sizes, columns)` packs their spans. `ClockCardSettings` adds digital/analogue and world/real-time settings and serializes with `toTag/fromTag`.

The painted tablet renderers are reusable presentations for host-supplied snapshots: `PaintedBlockInspectorRenderer`, `PaintedContainerRenderer`, `PaintedControlCardsRenderer`, `PaintedDeviceCardsRenderer`, `PaintedMediaPlayerRenderer`, and `PaintedVehicleDashboardRenderer`. `PortableDisplayRenderer` adds output selection and normalized input. Use a renderer with its expected host frame/actions; registering one does not create those server services.

## Wireless Device Ownership

`device.WirelessDevices` retains device IDs and tablet ownership in server saved data, independently of a block's current position:

```java
var devices = WirelessDevices.get(server);
boolean bound = devices.bind(deviceId, tabletId, "yourmod:speaker", "Bridge speaker");
devices.observe(deviceId, liveBlockEntity);
```

`deviceId` is a persistent identity belonging to the device; `tabletId` belongs to the authorized tablet. `observe` records the currently loaded instance. `loaded(deviceId)` can return null while it is absent.

Use `devices(tabletId)` to list that tablet's devices and `unbind(deviceId, tabletId)` to remove a matching binding. `hosts`/`forHost` connect tablet ownership to compatible host identities. Keep identity when moving the same device; generate a new identity for a new independent copy.

[Wiki Home](README.md)
