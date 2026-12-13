# Gadgets & Gizmos Library UI

Use the UI APIs to add controls to existing screens or expose a block as a display source.
Client controls are in `client.ui` and texture helpers in `client.render`. Tablet-specific controls are covered in [Tablet](tablet.md).

## Contents

- [Dialogs](#dialogs)
- [Painted Controls](#painted-controls)
- [Display Sources](#display-sources)
- [Projected and Hologram Surfaces](#projected-and-hologram-surfaces)
- [Display Connections and Virtual Sources](#display-connections-and-virtual-sources)
- [Display Frames, Widgets, and Picking](#display-frames-widgets-and-picking)
- [Screens, Controls, and Canvas Transforms](#screens-controls-and-canvas-transforms)
- [Block and Item Presentations](#block-and-item-presentations)
- [Colour Effects, Particles, and Exhaust](#colour-effects-particles-and-exhaust)
- [Holograms, Terrain, and Plots](#holograms-terrain-and-plots)
- [Projected Screens and Render Resources](#projected-screens-and-render-resources)
- [Media Playback and Sound](#media-playback-and-sound)
- [Guided Tutorials](#guided-tutorials)
- [Menu Targets and Config Controls](#menu-targets-and-config-controls)
- [Additional Render Extension Points](#additional-render-extension-points)

## Dialogs

Create a `TextInputModal` inside your screen when a name needs editing:

```java
modal = new TextInputModal(font, Component.literal("Rename"),
        Component.literal("Name"), currentName, 64, rename, closeModal);
```

Here `rename` is your `Consumer<String>` for the accepted value, and `closeModal` clears the modal. If the value belongs to a server object, send its normal validated edit request.

Draw the modal after your screen's content:

```java
modal.render(graphics, width, height, mouseX, mouseY, partialTick);
```

Forward mouse/key/character events to the active modal before the background controls. For example, in `mouseClicked`:

```java
if (modal != null) {
    modal.mouseClicked(x, y, button);
    return true;
}
```

Consume background gestures while the modal is open, including misses outside its controls. Forward drag/release/scroll when the chosen dialog uses them.

## Painted Controls

`GuiTextureRegion` describes a region in your atlas. The source dimensions and draw dimensions are separate:

```java
var region = new GuiTextureRegion(texture, 256, 256, 0, 0, 16, 16);
region.draw(graphics, x, y, 32, 32);
```

`texture` is your existing `ResourceLocation`. This draws its top-left 16×16 region at 32×32 GUI pixels.

Make a resizable frame from that region with `PaintedGuiStyle.slice`:

```java
var panel = PaintedGuiStyle.slice(region, 4, 4, 4, 4);
panel.draw(graphics, x, y, width, height);
```

`GuiNineSlice` retains corners/edges while resizing the centre. `PaintedGuiStyle` combines panel, field, and button artwork. Use the same canvas transform for drawing and hit testing.

For colour controls, `ColorGradient` supplies three RGB stops and `ColorRamp` retains ARGB/opacity:

```java
var gradient = new ColorRamp(List.of(0xFF2050FF, 0xFF50FF90, 0xFFFFFF20));
int color = gradient.sample(progress);
```

`progress` is a value from 0 through 1. The colour classes are in `color`. `ColorPickerModal` and `ColorGradientEditor` provide the editing controls.

## Display Sources

Use `display.AccDisplaySourceRegistry` to make your existing block selectable by compatible displays. `block` is its resolved registered block:

```java
AccDisplaySourceRegistry.register(sourceId, block, (target, width, height) -> {
    var lines = new ListTag();
    lines.add(StringTag.valueOf("Machine ready"));
    var payload = new CompoundTag();
    payload.put("Lines", lines);
    return DisplayFrameEnvelope.create(payload, new CompoundTag(), width, height);
});
```

`sourceId` is your namespaced registration ID. Register during common setup. The source must have a live block entity, and the receiving host must understand the returned payload. `Lines` is a shared text shape; arbitrary NBT is not a renderer registration.

Implement `AccDisplaySource.interact`/`input` for an interactive source. The host validates requests on the server before forwarding them. Keep coordinates consistent with the source canvas.

## Projected and Hologram Surfaces

`FramebufferGuiRenderer` owns an offscreen GUI texture. Keep it with its live owner, request updates with explicit GUI/pixel sizes, and close it when removed.

`display.HologramPlane` supplies placement, canvas conversion, picking, and serialization for a rectangular world canvas:

```java
var plane = new HologramPlane(center, right, up, 2, 1);
var hit = plane.intersect(eye, direction.normalize(), 8);
if (hit != null && hit.inside()) {
    var point = plane.canvasPoint(hit);
}
```

The positions/directions share one coordinate frame; the direction must be nonzero. Use `canvasLayout` for rendering the same canvas and `WorldSpaces` when the owner moves.

## Display Connections and Virtual Sources

`AccDisplayConnectionRegistry` classifies live external source/target blocks through predicates. It is useful when a connection is supplied by a block you own without making that block a [ControlComputer](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlComputer.java) or [ControlDisplay](../src/main/java/com/rieno/gadgetsandgizmos/lib/control/ControlDisplay.java):

```java
AccDisplayConnectionRegistry.registerSource(sourceId, acceptsSource);
AccDisplayConnectionRegistry.registerTarget(targetId, acceptsTarget);
```

The IDs are your namespaced type registrations and the predicates test a live block entity. Classification and frame production are separate: use [AccDisplaySourceRegistry](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/AccDisplaySourceRegistry.java) for a block which supplies an actual frame. Dynamic registration can use the `IfAbsent` forms and `unregister` when the feature is withdrawn.

For a source without a physical block, [VirtualDisplaySources](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/VirtualDisplaySources.java) retains it in its owning server:

```java
var registration = VirtualDisplaySources.register(server, sourceUuid,
        frameSource, inputHandler, allowedPlayer);
var reference = VirtualDisplaySources.reference(sourceUuid);
```

`frameSource` supplies a `CompoundTag` for requested pixel dimensions. `inputHandler` receives an authorized player and `ScriptInput`; `allowedPlayer` is your server-side predicate. Keep and close `registration` when the source ends. A UUID reference is not permission to read another player's private display.

`TerminalSources` resolves a block's shared terminal frame/input contract. `DisplayPreviewSources` supplies supported previews and `DisplaySourceSelection` resolves a saved selection before automatic preferences. `DisplayLinkInbox`, `DisplayLinkOutput`, and `DisplayLinkData` retain the library's text/frame exchange shape; use their public value boundary rather than an external display-link adapter.

## Display Frames, Widgets, and Picking

`DisplayFrameEnvelope` keeps payload and presentation separate. Use `payload(envelope)` for source data and `presentation(envelope)` for layout settings; do not write into a borrowed source tag. Pixel dimensions belong to the receiving raster request.

`PresentationLayout` serializes presentation elements without graph topology or executable state. `PortPropertyBindings` associates a widget property with a port without changing the saved binding representation.

| Display/layout API | Use |
| --- | --- |
| [DisplayRasterSize](#api-displayrastersize), [DisplayDistancePolicy](#api-displaydistancepolicy) | Select a bounded raster for a physical surface and its observation distance. |
| [DisplaySurfaceLayout](#api-displaysurfacelayout), [DisplaySurfaceSpan](#api-displaysurfacespan), [ConnectedSurfaceLayout](#api-connectedsurfacelayout) | Share one display's physical tile grid and per-tile connections. |
| [DisplayContentLayout](#api-displaycontentlayout), [DisplayTextScale](#api-displaytextscale), [SurfaceFit](#api-surfacefit) | Fit content/text into the visible surface without stretching its logical coordinates. |
| [DisplaySurfaceProjection](#api-displaysurfaceprojection) | Convert a block-local hit into a normalized point on the complete connected display. |
| [DisplayWidgetProjection](#api-displaywidgetprojection) | Fit widget bounds and invert scale/rotation for pointer input. |
| [WidgetElementLayout](#api-widgetelementlayout), [WidgetCanvasProjection](#api-widgetcanvasprojection) | Resolve authored canvas transforms consistently before rendering or picking. |
| [WidgetCanvasPicking](#api-widgetcanvaspicking) | Pick the topmost visible eligible element with those same transforms. |
| [WidgetControlValues](#api-widgetcontrolvalues) | Derive a slider value from a validated fraction and server-owned widget definition. |
| [DropdownOptions](#api-dropdownoptions), [ElementInspectorLayout](#api-elementinspectorlayout) | Share dropdown choices and inspector geometry between editors/renderers. |
| [HudStyleCatalog](#api-hudstylecatalog) | Stable control/progress/dropdown style IDs and normalized amounts. |
| [ShipInformationDisplayModes](#api-shipinformationdisplaymodes) | Shared identifiers for supported ship-information presentations. |

<a id="api-displayrastersize"></a>
<details>
<summary>DisplayRasterSize — usage and parameters</summary>

The first pair is the requested source pixel size; the second pair bounds texture allocation. Use the returned dimensions for the capture/render request so the aspect ratio survives the cap.

```java
var raster = DisplayRasterSize.fit(1920, 1080, 1024, 1024);
```

Calls and parameter types (`display`):

```text
record DisplayRasterSize(int width, int height)
static DisplayRasterSize fit(int width, int height, int maxWidth, int maxHeight)
```

[Source: DisplayRasterSize.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplayRasterSize.java)

</details>

<a id="api-displaydistancepolicy"></a>
<details>
<summary>DisplayDistancePolicy — usage and parameters</summary>

Retain a `DisplayDistancePolicy` with your configured distance thresholds. Pass squared world distance and whether distance policy is enabled. Handle `LIVE`, `STATIC`, and `HIDDEN` separately: retain the last texture for static mode rather than continuing live captures.

```java
var mode = policy.mode(distanceSquared, enabled);
```

Calls and parameter types (`display`):

```text
record DisplayDistancePolicy(double liveRange, double renderRange)
Mode mode(double distanceSquared, boolean enabled)
Mode: LIVE, STATIC, HIDDEN
```

[Source: DisplayDistancePolicy.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplayDistancePolicy.java)

</details>

<a id="api-displaysurfacelayout"></a>
<details>
<summary>DisplaySurfaceLayout — usage and parameters</summary>

The strings are the host’s saved background setting and selected source/display mode. Use the result consistently when painting/occluding the surface; do not infer opacity from whether an arbitrary source tag happens to be empty.

```java
boolean opaque = DisplaySurfaceLayout.opaqueBackground(backgroundState, displayMode);
```

Calls and parameter types (`display`):

```text
static boolean opaqueBackground(String state, String mode)
public static final int PIXELS_PER_BLOCK
public static final int BORDER_PIXELS
public static final int TASKBAR_PIXELS
public static final String AUTO
public static final List<String> MODES
```

[Source: DisplaySurfaceLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplaySurfaceLayout.java)

</details>

<a id="api-displaysurfacespan"></a>
<details>
<summary>DisplaySurfaceSpan — usage and parameters</summary>

`seed` is a loaded display position, `screenRight` the horizontal screen direction, and `matches` tests compatible loaded neighbours. The integer bounds discovery; return false for unavailable positions rather than loading chunks inside the predicate.

```java
var span = DisplaySurfaceSpan.discover(seed, screenRight, matches, 64);
var blocks = span.members();
```

Calls and parameter types (`display`):

```text
record DisplaySurfaceSpan(BlockPos origin, Direction right, int width)
static DisplaySurfaceSpan discover(BlockPos seed, Direction right, Predicate<BlockPos> matches, int limit)
List<BlockPos> members()
```

[Source: DisplaySurfaceSpan.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplaySurfaceSpan.java)

</details>

<a id="api-connectedsurfacelayout"></a>
<details>
<summary>ConnectedSurfaceLayout — usage and parameters</summary>

The constructor describes three columns by two rows. `cells` partitions a GUI/surface rectangle; each returned cell supplies bounds and neighbour connection bits for the shared atlas-index helpers.

```java
var tiles = new ConnectedSurfaceLayout(3, 2).cells(0, 0, 300, 200);
```

Calls and parameter types (`display`):

```text
record ConnectedSurfaceLayout(int columns, int rows)
static int rectangularAtlasIndex(int connections)
static int horizontalAtlasIndex(int connections)
List<Cell> cells(int x, int y, int width, int height)
public static final int LEFT
public static final int RIGHT
public static final int UP
public static final int DOWN
record Cell(int x, int y, int width, int height, int connections)
```

[Source: ConnectedSurfaceLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/ConnectedSurfaceLayout.java)

</details>

<a id="api-displaycontentlayout"></a>
<details>
<summary>DisplayContentLayout — usage and parameters</summary>

Authored position/size use canvas units; raster size uses pixels and rotation uses degrees. Use the same resolved layout for drawing and inverse pointer conversion rather than scaling each path independently.

```java
var content = DisplayContentLayout.resolve(x, y, width, height, scale,
        rotationDegrees, canvasWidth, canvasHeight, rasterWidth, rasterHeight);
double[] local = content.point(pointerX, pointerY);
```

Calls and parameter types (`display`):

```text
record DisplayContentLayout(float x, float y, int width, int height, float scale, float rotation)
static DisplayContentLayout resolve(double x, double y, double width, double height, double scale, double rotation, double canvasWidth, double canvasHeight, int surfaceWidth, int surfaceHeight)
static DisplayContentLayout fill(int width, int height)
double[] point(double px, double py)
```

[Source: DisplayContentLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplayContentLayout.java)

</details>

<a id="api-displaytextscale"></a>
<details>
<summary>DisplayTextScale — usage and parameters</summary>

Supply available pixels, measured longest line width, number of lines, and the font’s line height. The returned scale/top/visible-line count bounds linked text. `read(frame)` resolves its saved text scale without changing camera/terminal scaling.

```java
var text = DisplayTextScale.layout(width, height, longestLinePixels,
        lineCount, font.lineHeight, requestedScale);
```

Calls and parameter types (`display`):

```text
static double normalize(double val)
static double read(CompoundTag frame)
static boolean supportsFrame(CompoundTag frame)
static int canvasSize(int size, double scale)
static Layout layout(int width, int height, int longestLine, int lineCount, int fontHeight, double requestedScale)
public static final String KEY
public static final double DEFAULT
public static final double MINIMUM
public static final double MAXIMUM
public static final double STEP
record Layout(double scale, double lineHeight, double top, int maximumLineWidth, int visibleLines)
```

[Source: DisplayTextScale.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplayTextScale.java)

</details>

<a id="api-surfacefit"></a>
<details>
<summary>SurfaceFit — usage and parameters</summary>

The source dimensions and target rectangle dimensions must share their intended units. `true` preserves aspect ratio. Use the returned media rectangle and inverse point mapping together, including any letterbox margins.

```java
var fit = SurfaceFit.fit(sourceWidth, sourceHeight, width, height, true);
double[] sourcePoint = fit.point(pointerX, pointerY);
```

Calls and parameter types (`display`):

```text
record SurfaceFit(double x, double y, double width, double height, double scaleX, double scaleY)
static SurfaceFit fit(double sourceWidth, double sourceHeight, double width, double height, boolean preserveAspect)
double[] point(double px, double py)
```

[Source: SurfaceFit.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/SurfaceFit.java)

</details>

<a id="api-displaysurfaceprojection"></a>
<details>
<summary>DisplaySurfaceProjection — usage and parameters</summary>

The positions identify the root/clicked physical display blocks. `localHit` is the hit in that screen’s local block frame; columns/rows describe the complete connected screen. The result is normalized across the network, not just the clicked tile.

```java
var point = DisplaySurfaceProjection.normalizedPoint(rootPos, clickedPos,
        screenRight, localHit, columns, rows);
```

Calls and parameter types (`display`):

```text
static Point normalizedPoint( BlockPos rootPosition, BlockPos clickedPosition, Direction screenRight, Vec3 localHitPosition, int screenWidth, int screenHeight )
static Point normalizedPoint( BlockPos rootPosition, BlockPos clickedPosition, Direction screenRight, Vec3 localHitPosition, int screenWidth, int screenHeight, int pixelsPerBlock, int borderPixels )
static VisiblePoint normalizedVisiblePoint( BlockPos rootPosition, BlockPos clickedPosition, Direction screenRight, Vec3 localHitPosition, int screenWidth, int screenHeight, int pixelsPerBlock, int borderPixels, int visiblePixelsPerRow, int sourceTopPixels)
record Point(double x, double y)
record VisiblePoint(double x, double y, boolean inside)
```

[Source: DisplaySurfaceProjection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplaySurfaceProjection.java)

</details>

<a id="api-displaywidgetprojection"></a>
<details>
<summary>DisplayWidgetProjection — usage and parameters</summary>

Bounds and pointer use the same surface pixels. The inverse removes the widget’s scale/rotation; test `point.isInside(bounds)` before calculating fractions or forwarding input.

```java
var bounds = DisplayWidgetProjection.fit(x, y, width, height, surfaceWidth, surfaceHeight);
var point = DisplayWidgetProjection.unproject(bounds, pointerX, pointerY, scale, rotationDegrees);
```

Calls and parameter types (`display`):

```text
static Bounds fit(int x, int y, int width, int height, int surfaceWidth, int surfaceHeight)
static double maximumScale(Bounds bounds, int surfaceWidth, int surfaceHeight, double rotationDegrees)
static Point unproject(Bounds bounds, double pointerX, double pointerY, double scale, double rotationDegrees)
record Bounds(int x, int y, int width, int height)
record Point(double x, double y)
```

[Source: DisplayWidgetProjection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DisplayWidgetProjection.java)

</details>

<a id="api-widgetelementlayout"></a>
<details>
<summary>WidgetElementLayout — usage and parameters</summary>

`data` is the authored element tag and canvas dimensions are logical units. The boolean constrains placement to that canvas. Use the resolved bounds/rotation/scale for both paint and pick.

```java
var element = WidgetElementLayout.resolve(data, canvasWidth, canvasHeight, true);
var local = element.unproject(pointerX, pointerY);
```

Calls and parameter types (`display`):

```text
static Element resolve(CompoundTag data, int canvasWidth, int canvasHeight, boolean constrain)
record Element(DisplayWidgetProjection.Bounds bounds, double scale, double rotation)
```

[Source: WidgetElementLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/WidgetElementLayout.java)

</details>

<a id="api-widgetcanvasprojection"></a>
<details>
<summary>WidgetCanvasProjection — usage and parameters</summary>

`data` is the owner’s authored canvas tag; dimensions are logical canvas units. Apply resizing through the host’s validated edit path and then resolve its physical layout again. It does not resize an already allocated framebuffer itself.

```java
int width = WidgetCanvasProjection.canvasWidth(data);
int height = WidgetCanvasProjection.canvasHeight(data);
WidgetCanvasProjection.resizeCanvas(data, 320, 180);
```

Calls and parameter types (`display`):

```text
static int canvasWidth(net.minecraft.nbt.CompoundTag data)
static int canvasHeight(net.minecraft.nbt.CompoundTag data)
static Layout layout(boolean hologram, int canvasWidth, int canvasHeight, int surfaceWidth, int surfaceHeight, double sizeX, double sizeY, double offsetX, double offsetY, double offsetZ, double rotation, int pixelsPerBlock)
static @Nullable Hit intersect(Vec3 eye, Vec3 direction, double reach, Vec3 topLeft, Vec3 right, Vec3 down, Layout layout, int pixelsPerBlock)
static void resizeCanvas(net.minecraft.nbt.CompoundTag data, int width, int height)
record Layout(double x, double y, double z, double width, double height, int canvasWidth, int canvasHeight, double rotation)
record Hit(double distance, double x, double y)
```

[Source: WidgetCanvasProjection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/WidgetCanvasProjection.java)

</details>

<a id="api-widgetcanvaspicking"></a>
<details>
<summary>WidgetCanvasPicking — usage and parameters</summary>

`elements` is the authored `ListTag`, pointer values are canvas coordinates, `resolveElement` supplies each currently resolved tag, and `interactive` selects eligible elements. Null means no hit; the returned element is the topmost matching visible target.

```java
var hit = WidgetCanvasPicking.pick(elements, canvasWidth, canvasHeight,
        pointerX, pointerY, true, resolveElement, interactive);
```

Calls and parameter types (`display`):

```text
static @Nullable Hit pick(ListTag elements, int width, int height, double x, double y, boolean constrain, UnaryOperator<CompoundTag> resolve, Predicate<CompoundTag> accepts)
record Hit(CompoundTag element, double x, double y)
```

[Source: WidgetCanvasPicking.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/WidgetCanvasPicking.java)

</details>

<a id="api-widgetcontrolvalues"></a>
<details>
<summary>WidgetControlValues — usage and parameters</summary>

Use the server-owned widget tag and a pointer fraction derived from a validated hit. The helper applies authored bounds/step rules; send pointer intent rather than trusting a client-provided arbitrary value.

```java
double value = WidgetControlValues.slider(serverElement, fraction);
```

Calls and parameter types (`display`):

```text
static double slider(CompoundTag element, double fraction)
```

[Source: WidgetControlValues.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/WidgetControlValues.java)

</details>

<a id="api-dropdownoptions"></a>
<details>
<summary>DropdownOptions — usage and parameters</summary>

`value` is the source `GraphValue` containing choices. Keys/labels stay distinct from original typed values. Validate the selected key against this current list before applying it.

```java
var options = DropdownOptions.entries(value);
var selected = DropdownOptions.find(options, selectedKey);
if (selected != null) apply.accept(selected.value());
```

Calls and parameter types (`display`):

```text
static boolean accepts(String type)
static List<Option> entries(GraphValue source)
static Option find(List<Option> options, String key)
static String selectedKey(List<Option> options, GraphValue value)
static String label(List<Option> options, GraphValue value, String fallback)
public static final String PROPERTY
record Option(String key, String label, GraphValue value)
```

[Source: DropdownOptions.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/DropdownOptions.java)

</details>

<a id="api-elementinspectorlayout"></a>
<details>
<summary>ElementInspectorLayout — usage and parameters</summary>

The type is the authored widget type string. Use the returned row geometry for both inspector painting and its mouse regions. Feature-specific fields such as text wrapping should follow `hasTextWrap()` rather than guessed offsets.

```java
var rows = ElementInspectorLayout.forType(elementType);
int labelOffset = rows.colorLabelOffset("color");
```

Calls and parameter types (`display`):

```text
record ElementInspectorLayout(boolean hasFontControls, boolean pairedStyles, int fontSizeOffset, int colorOffset, int fontStyleOffset)
static ElementInspectorLayout forType(String type)
int colorLabelOffset(String key)
boolean hasTextWrap()
int fontStyleWidth(int contentWidth)
```

[Source: ElementInspectorLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/ElementInspectorLayout.java)

</details>

<a id="api-hudstylecatalog"></a>
<details>
<summary>HudStyleCatalog — usage and parameters</summary>

Use the widget’s type and saved/requested style ID. Options return stable IDs and readable labels; `style` normalizes a request to a supported choice. Persist IDs, not translated labels.

```java
var styles = HudStyleCatalog.options(widgetType);
String style = HudStyleCatalog.style(widgetType, requestedId);
```

Calls and parameter types (`display`):

```text
static boolean supports(String type)
static List<Option> options(String type)
static DropdownStyle dropdownStyle(String requested)
static ControlStyle controlStyle(String requested)
static ProgressStyle progressStyle(String requested)
static String style(String type, String requested)
static boolean checkbox(String requested)
static double amount(double value, double minimum, double maximum)
public static final List<Option> CONTROL_OPTIONS
public static final List<Option> PROGRESS_OPTIONS
public static final List<Option> DROPDOWN_OPTIONS
record Option(String id, String label)
DropdownStyle: NEUMORPHIC, GLASSMORPHIC, MATERIAL, FLAT
ControlStyle: MATERIAL_FILLED, MATERIAL_OUTLINED, NEUMORPHIC_RAISED, NEUMORPHIC_INSET, SKEUOMORPHIC_BEVELED, SKEUOMORPHIC_GLASS
ProgressStyle: SOLID, MATERIAL_ROUNDED, MATERIAL_OUTLINED, GRADIENT, GRADIENT_ROUNDED, SEGMENTED, STRIPED, NEUMORPHIC, RADIAL, RADIAL_GRADIENT, RADIAL_SEGMENTED, PIE, HALF_CIRCLE, HALF_GRADIENT
```

[Source: HudStyleCatalog.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/HudStyleCatalog.java)

</details>

<a id="api-shipinformationdisplaymodes"></a>
<details>
<summary>ShipInformationDisplayModes — usage and parameters</summary>

Pass actual host service availability for the last two booleans. Keep a stable saved mode ID even when its source is unavailable; show the readable `label(mode)` and handle unavailable data explicitly.

```java
String mode = ShipInformationDisplayModes.normalize(savedMode);
boolean available = ShipInformationDisplayModes.isAvailable(mode, scheduleActive, pilotPresent);
```

Calls and parameter types (`display`):

```text
static List<String> ids()
static boolean contains(String mode)
static String normalize(String mode)
static String label(String mode)
static boolean isStaticText(String mode)
static boolean requiresActiveService(String mode)
static boolean isAvailable(String mode, boolean scheduleActive, boolean pilotPresent)
public static final String DEFAULT
public static final String PASSENGER_RUNNING_TEXT
public static final String TRAIN_DESTINATION_SIMPLE
public static final String TRAIN_DESTINATION_EXTENDED
public static final String TRAIN_DESTINATION_DETAILED
public static final String PLATFORM_RUNNING_TEXT
public static final String PLATFORM_TABLE
public static final String PLATFORM_FOCUS
public static final String DEPARTURE_BOARD_TABLE
public static final String STATIC_TEXT_SIMPLE
public static final String STATIC_TEXT_RICH
```

[Source: ShipInformationDisplayModes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/display/ShipInformationDisplayModes.java)

</details>

After finding the server-owned slider element and validating the pointer against it:

```java
double requested = WidgetControlValues.slider(element, horizontalFraction);
```

`element` is the authoritative authored widget and the fraction comes from the validated hit. Accept a pointer request, then derive its value on the server. A client-supplied arbitrary output value skips the authored limits/step rules.

`DisplayFrameDemand` merges visible consumers without a static presentation cancelling a live request. `DisplayFrameSchedule.shouldRender` combines dirty/mode/live state with the frame interval. Retain the last frame when no update is due; do not regenerate a complete display in every tile's render callback.

## Screens, Controls, and Canvas Transforms

The controls are independent of any one machine screen. Add them to your existing screen and forward events using the same origin/scale used for rendering.

| Need | APIs in `client.ui` |
| --- | --- |
| A resizable menu/window | [WindowScreen](#api-windowscreen), [ScaledMenuScreen](#api-scaledmenuscreen), [GuiCanvasTransform](#api-guicanvastransform), [UiRegions](#api-uiregions), [GuiFocusGuard](#api-guifocusguard). |
| Inline text and numbers | [InlineTextEditor](#api-inlinetexteditor), [InlineTextArea](#api-inlinetextarea), [InlineNumberField](#api-inlinenumberfield), [PaintedEditBox](#api-paintededitbox). |
| Lists and selection | [ChoiceDropdown](#api-choicedropdown), [GuiDropdownControl](#api-guidropdowncontrol), [PaintedSelectionGrid](#api-paintedselectiongrid), [PaintedSelectionModal](#api-paintedselectionmodal), [PaintedListModal](#api-paintedlistmodal), [PaintedEditableListModal](#api-paintededitablelistmodal), [SelectionFilter](#api-selectionfilter). |
| Numeric controls | [SteppedSlider](#api-steppedslider), [DualThumbSlider](#api-dualthumbslider), [PaintedSliderStyle](#api-paintedsliderstyle), [PaintedRangeSliderStyle](#api-paintedrangesliderstyle). |
| Checkboxes and allow/deny | [CompactCheckbox](#api-compactcheckbox), [AllowDenyControl](#api-allowdenycontrol). |
| Content selection | [ItemPickerScreen](#api-itempickerscreen), [PlayerSelectModal](#api-playerselectmodal), [SoundPickerModal](#api-soundpickermodal), [TexturePickerModal](#api-texturepickermodal), [ImageSourceModal](#api-imagesourcemodal), [LinkFrequencyModal](#api-linkfrequencymodal). |
| Item search/drawing | [ItemSearchQuery](#api-itemsearchquery), [ItemCountRenderer](#api-itemcountrenderer), [ItemIconButton](#api-itemiconbutton), [LayeredItemRenderer](#api-layereditemrenderer), [PlayerInventoryCursor](#api-playerinventorycursor). |
| Modal frames and dialogs | [HelpModalStyle](#api-helpmodalstyle), [HelpModalAppearance](#api-helpmodalappearance), [TextInputModal](#api-textinputmodal), [TextInputScreen](#api-textinputscreen), [PlainTextModal](#api-plaintextmodal), [FileDialogs](#api-filedialogs). |
| Scrolling and notices | [GuiScrollbar](#api-guiscrollbar), [ListScrollState](#api-listscrollstate), [PersistentToastStack](#api-persistenttoaststack), [ViewportNotice](#api-viewportnotice), [ShortcutBanner](#api-shortcutbanner), [ShortcutsModal](#api-shortcutsmodal), [CursorHintButton](#api-cursorhintbutton). |
| Shared HUD painting | [HudWidgetRenderer](#api-hudwidgetrenderer), [HudWidgetPaint](#api-hudwidgetpaint), [WidgetCanvasRenderer](#api-widgetcanvasrenderer), [HudControlRenderer](#api-hudcontrolrenderer), [HudDropdownRenderer](#api-huddropdownrenderer), [HudDropdownScreen](#api-huddropdownscreen), [HudTextLayout](#api-hudtextlayout). |
| Feature workspaces/previews | [ControllerPanels](#api-controllerpanels), [DisplayFramePreview](#api-displayframepreview), [HologramPlaneCanvasRenderer](#api-hologramplanecanvasrenderer), [GraphPortInspector](#api-graphportinspector), [GraphProfilerPanel](#api-graphprofilerpanel), [ComputeMonitorPainter](#api-computemonitorpainter), [ScmPidPanel](#api-scmpidpanel), [WorkerRecipeDisplay](#api-workerrecipedisplay). |

<a id="api-windowscreen"></a>
<details>
<summary>WindowScreen — usage and parameters</summary>

Implement this method on your existing `WindowScreen` subclass. Its constructor takes a title; call `setWindowSize(width, height)` in your setup. The content draws before vanilla widgets; use the centered window origin supplied by the screen.

```java
@Override protected void renderWindow(GuiGraphics graphics, int mouseX, int mouseY, float tick) {
    drawContent.accept(graphics);
}
```

Calls and parameter types (`client.ui`):

```text
WindowScreen(Component title)
void setWindowSize(int width, int height)
boolean isPauseScreen()
void init()
void renderBackground(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
void renderWindow(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
protected int guiLeft
protected int guiTop
```

[Source: WindowScreen.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/WindowScreen.java)

</details>

<a id="api-scaledmenuscreen"></a>
<details>
<summary>ScaledMenuScreen — usage and parameters</summary>

This is the extension hook in an existing `ScaledMenuScreen<M>`. Its constructor receives menu, player inventory, title, and logical canvas size. The hook receives canvas coordinates after scaling; return whether your control handled it and preserve native slot handling for misses.

```java
@Override protected boolean canvasClicked(double x, double y, int button) {
    return controls.mouseClicked(x, y, button);
}
```

Calls and parameter types (`client.ui`):

```text
ScaledMenuScreen(M menu, Inventory inventory, Component title, int canvasWidth, int canvasHeight)
void init()
int canvasHeight()
TabletLayout preferredCanvasSize()
TabletLayout.Bounds viewport()
int getGuiLeft()
int getGuiTop()
int getXSize()
int getYSize()
void render(GuiGraphics graphics, int mouseX, int mouseY, float tick)
void renderBackground(GuiGraphics graphics, int mouseX, int mouseY, float tick)
void renderSlot(GuiGraphics graphics, Slot slot)
void renderSlotHighlight(GuiGraphics graphics, Slot slot, int mouseX, int mouseY, float tick)
boolean isHovering(int x, int y, int width, int height, double mouseX, double mouseY)
void renderLabels(GuiGraphics graphics, int mouseX, int mouseY)
boolean mouseClicked(double x, double y, int btn)
boolean canvasClicked(double x, double y, int btn)
boolean mouseReleased(double x, double y, int btn)
boolean canvasReleased(double x, double y, int btn)
boolean mouseDragged(double x, double y, int btn, double dx, double dy)
boolean canvasDragged(double x, double y, int btn, double dx, double dy)
boolean mouseScrolled(double x, double y, double sx, double sy)
boolean canvasScrolled(double x, double y, double sx, double sy)
```

[Source: ScaledMenuScreen.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ScaledMenuScreen.java)

</details>

<a id="api-guicanvastransform"></a>
<details>
<summary>GuiCanvasTransform — usage and parameters</summary>

The first pair is logical canvas size, the second viewport size, and padding is GUI pixels. Apply the same transform when drawing, then use these inverse coordinates for control input.

```java
var transform = GuiCanvasTransform.fit(320, 180, screenWidth, screenHeight, 8);
double x = transform.localX(mouseX);
double y = transform.localY(mouseY);
```

Calls and parameter types (`client.ui`):

```text
record GuiCanvasTransform(int x, int y, float scale)
static GuiCanvasTransform fit(int canvasWidth, int canvasHeight, int viewportWidth, int viewportHeight, int padding)
static GuiCanvasTransform fit(int canvasWidth, int canvasHeight, int viewportWidth, int viewportHeight, int padding, float preferredScale)
GuiCanvasTransform positioned(int desiredX, int desiredY, int canvasWidth, int canvasHeight, int viewportWidth, int viewportHeight, int padding)
double localX(double screenX)
double localY(double screenY)
double screenX(double localX)
double screenY(double localY)
```

[Source: GuiCanvasTransform.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/GuiCanvasTransform.java)

</details>

<a id="api-uiregions"></a>
<details>
<summary>UiRegions — usage and parameters</summary>

`drawControls` is the synchronous drawing pass; marks must occur inside it to enter that recording. Names identify controls under the prefix and `graphics` carries their actual pose. The result supplies regions/text for tutorial or inspector picking.

```java
var recording = UiRegions.capture("settings", drawControls);
UiRegions.mark(graphics, "speed", x, y, width, height);
```

Calls and parameter types (`client.ui`):

```text
static Map<String, TutorialRegion> record(String prefix, Runnable draw)
static Recording capture(String prefix, Runnable draw)
static boolean recording()
static void mark(GuiGraphics graphics, String name, double x, double y, double width, double height)
static void markText(GuiGraphics graphics, String name, double x, double y, double width, double height, String text)
static String slug(String text)
record Recording(Map<String, TutorialRegion> regions, Map<String, String> texts)
```

[Source: UiRegions.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/UiRegions.java)

</details>

<a id="api-guifocusguard"></a>
<details>
<summary>GuiFocusGuard — usage and parameters</summary>

Retain a guard with the screen. `nextControl` is a `GuiEventListener` or null; the boolean changes only when focus identity changes. Avoid committing/reopening an inline editor just because a parent repeats the same focus assignment.

```java
if (focusGuard.update(nextControl)) {
    applyFocus.accept(nextControl);
}
```

Calls and parameter types (`client.ui`):

```text
boolean update(GuiEventListener next)
```

[Source: GuiFocusGuard.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/GuiFocusGuard.java)

</details>

<a id="api-inlinetexteditor"></a>
<details>
<summary>InlineTextEditor — usage and parameters</summary>

The limit is characters, `accept` receives the completed string, and `cancel` discards that edit. Bounds use the screen’s current canvas/scale. Retain the editor and forward input/render calls until it closes.

```java
var editor = new InlineTextEditor(font, Component.literal("Name"),
        initial, 64, accept, cancel);
editor.setBounds(x, y, 140, scale);
```

Calls and parameter types (`client.ui`):

```text
InlineTextEditor(Font font, Component message, String text, int maximumLength, Consumer<String> accepted, Runnable cancelled)
void setBounds(int x, int y, int width, float scale)
void setDecorated(boolean decorated)
void setTextColor(int color)
void setFilter(Predicate<String> filter)
void setResponder(Consumer<String> responder)
void setValidator(Predicate<String> validator)
boolean isValid()
void setRightAligned(boolean rightAligned)
boolean isOpen()
void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
boolean mouseClicked(double mouseX, double mouseY, int button)
boolean mouseDragged(double mouseX, double mouseY, int button)
boolean mouseReleased(double mouseX, double mouseY, int button)
boolean keyPressed(int keyCode, int scanCode, int modifiers)
boolean charTyped(char codePoint, int modifiers)
void accept()
void cancel()
```

[Source: InlineTextEditor.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/InlineTextEditor.java)

</details>

<a id="api-inlinetextarea"></a>
<details>
<summary>InlineTextArea — usage and parameters</summary>

`changed` receives draft text and `finished` closes the edit. Width/line height are GUI units and eight is the number of visible lines. Enter inserts a line; forward drag/scroll/key/character events to preserve selection and scrolling.

```java
var editor = new InlineTextArea(font, initial, 4096, changed, finished);
editor.setBounds(x, y, 240, font.lineHeight, 8);
```

Calls and parameter types (`client.ui`):

```text
InlineTextArea(Font font, String initial, int maximumLength, Consumer<String> changed, Runnable finished)
static List<Line> wrap(Font font, String text, int width)
static List<String> wrapText(Font font, String text, int width)
void setBounds(int x, int y, int width, int lineHeight, int visibleLines)
void setColors(int color, int selectionColor)
boolean isOpen()
String value()
boolean contains(double mx, double my)
int scroll()
void render(GuiGraphics graphics)
boolean mouseClicked(double mx, double my, int button)
boolean mouseDragged(double mx, double my)
void mouseReleased()
boolean mouseScrolled(double amount)
boolean keyPressed(int key, int modifiers)
boolean charTyped(char ch, int modifiers)
void finish()
record Line(int start, int end)
```

[Source: InlineTextArea.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/InlineTextArea.java)

</details>

<a id="api-inlinenumberfield"></a>
<details>
<summary>InlineNumberField — usage and parameters</summary>

Bounds/inset are GUI pixels; min/max bound the value and `false` permits fractions. Supply a `DoubleSupplier`, value-to-Component label, value-to-String format, and validated `DoubleConsumer` setter. Retain it so focus/drag/edit state survives rendering.

```java
var field = new InlineNumberField(x, y, 100, 20, font, 4,
        0, 256, false, readValue, label, format, writeValue);
```

Calls and parameter types (`client.ui`):

```text
InlineNumberField(int x, int y, int width, int height, Font font, int textInset, double min, double max, boolean wholeNumbers, DoubleSupplier selected, DoubleFunction<Component> label, DoubleFunction<String> format, DoubleConsumer changed)
boolean editing()
void commit()
void setFocused(boolean focused)
boolean mouseClicked(double mouseX, double mouseY, int button)
void onClick(double mouseX, double mouseY)
void onDrag(double mouseX, double mouseY, double dragX, double dragY)
void onRelease(double mouseX, double mouseY)
boolean keyPressed(int key, int scanCode, int modifiers)
boolean charTyped(char codePoint, int modifiers)
void renderWidget(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
void updateWidgetNarration(NarrationElementOutput output)
```

[Source: InlineNumberField.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/InlineNumberField.java)

</details>

<a id="api-paintededitbox"></a>
<details>
<summary>PaintedEditBox — usage and parameters</summary>

`paintField` is a `Painter` receiving graphics, bounds, focus, and hover. It paints the chrome while vanilla text/cursor/selection remain intact. Add the field to the screen’s normal widget/input lifecycle.

```java
var field = new PaintedEditBox(font, x, y, 140, 20,
        Component.literal("Name"), paintField);
```

Calls and parameter types (`client.ui`):

```text
PaintedEditBox(Font font, int x, int y, int width, int height, Component message, Painter painter)
void renderWidget(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
Painter.void draw(GuiGraphics graphics, int x, int y, int width, int height, boolean focused, boolean hovered)
```

[Source: PaintedEditBox.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PaintedEditBox.java)

</details>

<a id="api-choicedropdown"></a>
<details>
<summary>ChoiceDropdown — usage and parameters</summary>

Create `ChoiceDropdown(font, colors)` once. Options contain stable value, label, and item icon; anchor bounds place the popup and screen dimensions keep it inside the viewport. Forward popup input before background controls and close on owner/tab changes.

```java
dropdown.open("Mode", options, x, y, 120, 20,
        screenWidth, screenHeight, option -> choose.accept(option.value()));
```

Calls and parameter types (`client.ui`):

```text
ChoiceDropdown(Font font, Colors colors)
void open(String title, List<Option> options, int anchorX, int anchorY, int anchorWidth, int anchorHeight, int screenWidth, int screenHeight, Consumer<Option> pick)
void close()
boolean isOpen()
boolean contains(double mx, double my)
void render(GuiGraphics graphics, int mouseX, int mouseY)
boolean mouseClicked(double mouseX, double mouseY, int button)
boolean mouseScrolled(double mouseX, double mouseY, double scrollY)
boolean keyPressed(int key)
boolean charTyped(char ch)
record Option(String value, String label, ItemStack icon)
record Colors(int panel, int border, int text, int muted, int accent, int hover)
```

[Source: ChoiceDropdown.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ChoiceDropdown.java)

</details>

<a id="api-guidropdowncontrol"></a>
<details>
<summary>GuiDropdownControl — usage and parameters</summary>

This paints the selected text/arrow compartments; it does not own popup state. `colors` is the shared `Colors` record. Use `layout` for matching hit geometry and `filterOptions` for a simple string search.

```java
GuiDropdownControl.drawContents(graphics, font, selectedLabel,
        x, y, 120, 20, scale, colors);
```

Calls and parameter types (`client.ui`):

```text
static List<String> filterOptions(List<String> options, String query)
static Layout layout(int x, int y, int width, int height, double scale)
static void drawContents(GuiGraphics graphics, Font font, String value, int x, int y, int width, int height, double scale, Colors colors)
static void drawContents(GuiGraphics graphics, Font font, String value, int x, int y, int width, int height, double scale, Colors colors, boolean centeredValue)
record Colors(int arrowBackground, int divider, int value, int arrow)
record Layout(int valueLeft, int valueRight, int arrowLeft, int arrowCenter, int textY)
```

[Source: GuiDropdownControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/GuiDropdownControl.java)

</details>

<a id="api-paintedselectiongrid"></a>
<details>
<summary>PaintedSelectionGrid — usage and parameters</summary>

Supply the grid/card artwork and functions mapping your entry to its label, `ItemStack`, tooltip, and `ItemSearchQuery.Entry`. Retain the grid, render with the current `GuiCanvasTransform`, and forward clicks with a `Consumer<Entry>` for selection.

```java
var grid = new PaintedSelectionGrid<Entry>(appearance, label, icon, tooltip, searchable);
grid.open(font);
grid.setEntries(entries);
```

Calls and parameter types (`client.ui`):

```text
PaintedSelectionGrid(Appearance appearance, Function<T, Component> label, Function<T, ItemStack> icon, Function<T, List<Component>> tooltip, Function<T, ItemSearchQuery.Entry> searchable)
void open(Font font)
void setEntries(List<T> entries)
List<T> filteredEntries()
PaintedSelectionGrid<T> withThumbnails(ThumbnailRenderer<T> renderer)
void ensureVisible(Predicate<T> match)
void setSearchFocused(boolean focused)
void mouseReleased()
void mouseScrolled(double amount)
void mouseDragged(GuiCanvasTransform transform, double y, int button)
void keyPressed(int key, int scan, int modifiers)
void charTyped(char ch, int modifiers)
void render(GuiGraphics graphics, Font font, GuiCanvasTransform transform, int mouseX, int mouseY, Predicate<T> selected, Component empty)
boolean mouseClicked(GuiCanvasTransform transform, double screenX, double screenY, int button, Consumer<T> choose)
static Region entryBounds(Region grid, GuiTextureRegion background, int slot)
static void drawCard(GuiGraphics graphics, Font font, CardAppearance appearance, Region bounds, ItemStack icon, Component label, boolean selected, double mouseX, double mouseY)
public static final int COLUMNS
public static final int ROWS
public static final int VISIBLE_ENTRIES
ThumbnailRenderer.void draw(GuiGraphics graphics, Region bounds, T entry)
record CardAppearance(GuiTextureRegion background, GuiTextureRegion tick, Region checkbox, Region icon, Region label)
record Appearance(CardAppearance card, Region grid, Region search, Region scrollbar)
```

[Source: PaintedSelectionGrid.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PaintedSelectionGrid.java)

</details>

<a id="api-paintedselectionmodal"></a>
<details>
<summary>PaintedSelectionModal — usage and parameters</summary>

Entries contain stable IDs and presentation/search data. `true` permits multiple choices, `accepted` receives selected IDs, and `closed` releases the modal. Use `Appearance.standard("yourmod")` when supplying that standard artwork; forward all popup events to this retained instance.

```java
var modal = new PaintedSelectionModal(appearance, font, title,
        entries, initialIds, true, accepted, closed);
```

Calls and parameter types (`client.ui`):

```text
PaintedSelectionModal(Appearance appearance, Font font, Component title, List<Entry> entries, Collection<String> initial, boolean multiple, Consumer<List<String>> accepted, Runnable closed)
boolean isOpen()
List<String> selectedIds()
PaintedSelectionModal withThumbnails(PaintedSelectionGrid.ThumbnailRenderer<Entry> renderer)
void setEntries(List<Entry> entries)
void render(GuiGraphics graphics, Font font, int width, int height, int mouseX, int mouseY)
boolean mouseClicked(int width, int height, double x, double y, int button)
boolean mouseDragged(int width, int height, double y, int button)
boolean mouseReleased()
boolean mouseScrolled(double amount)
boolean charTyped(char ch, int modifiers)
boolean keyPressed(int key, int scan, int modifiers)
void accept()
void close()
record Entry(String id, Component label, ItemStack icon, ItemSearchQuery.Entry searchable, List<Component> tooltip)
record Appearance(GuiTextureRegion panel, PaintedSelectionGrid.Appearance grid, Region title, Region footer, Region accept, Region close)
```

[Source: PaintedSelectionModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PaintedSelectionModal.java)

</details>

<a id="api-paintedlistmodal"></a>
<details>
<summary>PaintedListModal — usage and parameters</summary>

The appearance defines panel/row textures and regions; mapping functions supply each entry’s text/help. Render with current viewport bounds and pass selection/close callbacks to `mouseClicked`. `withSelection` adds check-state artwork without taking ownership of your selection model.

```java
var list = new PaintedListModal<Entry>(appearance, label, tooltip);
list.setEntries(entries);
```

Calls and parameter types (`client.ui`):

```text
PaintedListModal(Appearance appearance, Function<T, Component> label, Function<T, List<Component>> tooltip)
void setEntries(List<T> entries)
PaintedListModal<T> withSelection(Predicate<T> selected, GuiTextureRegion checked, GuiTextureRegion unchecked)
PaintedListModal<T> withSelection(Predicate<T> selected, GuiTextureRegion checked, GuiTextureRegion unchecked, int labelInset)
void resetScroll()
Region screenBounds(int width, int height)
void render(GuiGraphics graphics, Font font, int width, int height, int mouseX, int mouseY, Component title, Component empty, Component footer, Component closeHint)
boolean mouseClicked(int width, int height, double mouseX, double mouseY, int button, Consumer<T> selected, Runnable closed)
boolean mouseDragged(int width, int height, double mouseY, int button)
boolean mouseReleased()
boolean mouseScrolled(int width, int height, double mouseX, double mouseY, double amount)
boolean keyPressed(int keyCode, Runnable closed)
record Region(int x, int y, int width, int height)
record Layout(Region title, Region entries, Region close, Region footer, Region scrollbar, int rowGap)
record Colors(int backdrop, int primary, int muted, int footer, int track, int thumb)
record Appearance(GuiTextureRegion panel, GuiTextureRegion row, Layout layout, Colors colors)
```

[Source: PaintedListModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PaintedListModal.java)

</details>

<a id="api-paintededitablelistmodal"></a>
<details>
<summary>PaintedEditableListModal — usage and parameters</summary>

`entryActions` implements label/name/icon plus rename/remove on your existing entries. The appearance contains shared row/control geometry. Render and forward modal input with the same viewport; those callbacks must use the host’s validated save/delete path.

```java
var list = new PaintedEditableListModal<Entry>(appearance, entryActions);
list.setEntries(entries);
```

Calls and parameter types (`client.ui`):

```text
PaintedEditableListModal(Appearance appearance, Entries<T> source)
void setEntries(List<T> entries)
void reset()
boolean isRenaming()
Region screenBounds(int width, int height)
void render(GuiGraphics graphics, Font font, int width, int height, int mouseX, int mouseY, float partialTick, Labels labels)
boolean mouseClicked(Font font, int width, int height, double mouseX, double mouseY, int button, Runnable closed)
boolean mouseDragged(int width, int height, double mouseX, double mouseY, int button)
boolean mouseReleased(double mouseX, double mouseY, int button)
boolean mouseScrolled(int width, int height, double mouseX, double mouseY, double amount)
boolean keyPressed(int keyCode, int scanCode, int modifiers, Runnable closed)
boolean charTyped(char codePoint, int modifiers)
Entries.Component label(T entry)
Entries.String name(T entry)
Entries.ItemStack icon(T entry)
Entries.void rename(T entry, String name)
Entries.void remove(T entry)
record Labels(Component title, Component header, Component empty, Component footer, Component rename, Component remove, Component close)
record Layout(Region title, Region header, Region entries, Region close, Region footer, Region scrollbar, int rowGap)
record RowLayout(Placement icon, Placement label, Placement rename, Placement remove)
record Placement(int x, int y, int width, int height)
record Appearance(GuiTextureRegion panel, GuiTextureRegion row, GuiTextureRegion rename, GuiTextureRegion renameHover, GuiTextureRegion remove, Layout layout, RowLayout rowLayout, PaintedListModal.Colors colors)
```

[Source: PaintedEditableListModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PaintedEditableListModal.java)

</details>

<a id="api-selectionfilter"></a>
<details>
<summary>SelectionFilter — usage and parameters</summary>

Retain the enum selection with the browser. Pass whether the current entry is selected; the filter tests that state only, independently of text/item search. Its enum constants are listed below.

```java
filter = filter.next();
boolean visible = filter.matches(entrySelected);
```

Calls and parameter types (`client.ui`):

```text
ALL
SELECTED
UNSELECTED
boolean matches(boolean selected)
SelectionFilter next()
```

[Source: SelectionFilter.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/SelectionFilter.java)

</details>

<a id="api-steppedslider"></a>
<details>
<summary>SteppedSlider — usage and parameters</summary>

Bounds are GUI pixels; min/max/step/initial are in your setting’s units. `changed` receives accepted step values. Retain the widget and use `synchronize` for server refresh without recreating its drag state.

```java
var slider = new SteppedSlider(x, y, 140, 20,
        0, 100, 5, initial, value -> Component.literal(value + "%"), changed);
```

Calls and parameter types (`client.ui`):

```text
SteppedSlider(int x, int y, int width, int height, double min, double max, double step, double initial, DoubleFunction<Component> label, DoubleConsumer changed)
SteppedSlider(int x, int y, int width, int height, double min, double max, double step, double initial, DoubleFunction<Component> label, DoubleConsumer changed, PaintedSliderStyle style)
double selected()
double fraction()
void synchronize(double val)
void renderWidget(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
void onClick(double mouseX, double mouseY)
void onDrag(double mouseX, double mouseY, double dragX, double dragY)
boolean keyPressed(int key, int scanCode, int modifiers)
void updateMessage()
void applyValue()
```

[Source: SteppedSlider.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/SteppedSlider.java)

</details>

<a id="api-dualthumbslider"></a>
<details>
<summary>DualThumbSlider — usage and parameters</summary>

Constructor arguments are domain min/max and initial lower/upper. Pointer input is normalized 0–1, sensitivity scales movement, and step quantizes values. End with `endDrag`; painting is separate from this retained ordered range model.

```java
var range = new DualThumbSlider(0, 100, 20, 80);
range.beginDrag(pointerFraction, true);
range.dragTo(pointerFraction, 1, 5);
```

Calls and parameter types (`client.ui`):

```text
DualThumbSlider(double minimum, double maximum, double lower, double upper)
double lower()
double upper()
double lowerFraction()
double upperFraction()
Thumb selectedThumb()
boolean dragging()
void setRange(double lower, double upper)
boolean setLower(double val)
boolean setUpper(double val)
Thumb nearestThumb(double fraction)
boolean beginDrag(double fraction, boolean jumpToPointer)
boolean dragTo(double fraction, double sensitivity, double step)
boolean endDrag()
Thumb: LOWER, UPPER
```

[Source: DualThumbSlider.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/DualThumbSlider.java)

</details>

<a id="api-paintedsliderstyle"></a>
<details>
<summary>PaintedSliderStyle — usage and parameters</summary>

`style` is your saved artwork/crop configuration. Use the same rail bounds for paint and inverse fraction; `fraction` is normalized, not the setting’s raw value. Feed it through the owning slider’s range/step policy.

```java
style.draw(graphics, x, y, width, height, slider.fraction(), hovered);
double fraction = style.fractionAt(mouseX, x, width);
```

Calls and parameter types (`client.ui`):

```text
record PaintedSliderStyle(GuiTextureRegion fill, GuiTextureRegion thumb, int thumbWidth)
int thumbLeft(int x, int width, double fraction)
double fractionAt(double mouseX, int x, int width)
void draw(GuiGraphics graphics, int x, int y, int width, int height, double fraction, boolean highlighted)
```

[Source: PaintedSliderStyle.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PaintedSliderStyle.java)

</details>

<a id="api-paintedrangesliderstyle"></a>
<details>
<summary>PaintedRangeSliderStyle — usage and parameters</summary>

The style defines artwork and axis; `range` is the retained `DualThumbSlider`. Use `contains/isOverThumb` with these same bounds before beginning a drag, then forward the fraction into the range model.

```java
style.draw(graphics, x, y, width, height, range, range.selectedThumb());
double fraction = style.fractionAt(mouseX, mouseY, x, y, width, height);
```

Calls and parameter types (`client.ui`):

```text
record PaintedRangeSliderStyle(GuiTextureRegion fill, GuiTextureRegion lowerThumb, GuiTextureRegion upperThumb, Axis axis, boolean reversed)
double fractionAt(double mouseX, double mouseY, int x, int y, int width, int height)
boolean contains(double mouseX, double mouseY, int x, int y, int width, int height)
boolean isOverThumb(double mouseX, double mouseY, int x, int y, int width, int height, double fraction)
void draw(GuiGraphics graphics, int x, int y, int width, int height, DualThumbSlider slider, DualThumbSlider.Thumb highlighted)
Axis: HORIZONTAL, VERTICAL
```

[Source: PaintedRangeSliderStyle.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PaintedRangeSliderStyle.java)

</details>

<a id="api-compactcheckbox"></a>
<details>
<summary>CompactCheckbox — usage and parameters</summary>

The BooleanSupplier reads current owner state; `changed` receives the requested boolean. Add it to the existing screen’s widget lifecycle. An optional `Appearance` supplies checked/unchecked artwork and label gap.

```java
var checkbox = new CompactCheckbox(x, y, 120, 20,
        Component.literal("Enabled"), font, () -> enabled, changed);
```

Calls and parameter types (`client.ui`):

```text
CompactCheckbox(int x, int y, int width, int height, Component label, Font font, BooleanSupplier selected, Consumer<Boolean> changed)
CompactCheckbox(int x, int y, int width, int height, Component label, Font font, BooleanSupplier selected, Consumer<Boolean> changed, Appearance appearance)
boolean selected()
void setRightAligned(boolean val)
void onPress()
void renderWidget(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
void updateWidgetNarration(NarrationElementOutput output)
record Appearance(GuiTextureRegion unchecked, GuiTextureRegion checked, int gap)
```

[Source: CompactCheckbox.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/CompactCheckbox.java)

</details>

<a id="api-allowdenycontrol"></a>
<details>
<summary>AllowDenyControl — usage and parameters</summary>

`right` is the selector row’s right edge and y its vertical coordinate. Check the row’s actual hit bounds before calling `selectsAllow`; send the requested policy through the host rather than treating every background click as an edit.

```java
AllowDenyControl.draw(graphics, font, right, y, allow);
boolean requestedAllow = AllowDenyControl.selectsAllow(mouseX, right);
```

Calls and parameter types (`client.ui`):

```text
static void draw(GuiGraphics graphics, Font font, int right, int y, boolean allow)
static boolean selectsAllow(double mouseX, int right)
public static final int WIDTH
```

[Source: AllowDenyControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/AllowDenyControl.java)

</details>

<a id="api-itempickerscreen"></a>
<details>
<summary>ItemPickerScreen — usage and parameters</summary>

Open on the client. `parent` is the screen to restore, selected ID is a registered item, and `accept` receives a `ResourceLocation`. The inventory factory instead works with actual stack/component choices; picking a registry entry does not grant an item.

```java
Minecraft.getInstance().setScreen(new ItemPickerScreen(parent, selectedItemId, accept));
```

Calls and parameter types (`client.ui`):

```text
ItemPickerScreen(Screen parent, ResourceLocation selected, Consumer<ResourceLocation> accept)
ItemPickerScreen(Screen parent, ResourceLocation selected, Consumer<ResourceLocation> accept, Predicate<ItemStack> allowed, String title)
static void setDefaultAppearance(PaintedSelectionModal.Appearance appearance)
static PaintedSelectionModal.Appearance defaultAppearance()
static ItemPickerScreen inventory(Screen parent, List<ItemStack> choices, ItemStack selected, Consumer<ItemStack> accept, String title)
static List<PaintedSelectionModal.Entry> registryEntries()
static List<PaintedSelectionModal.Entry> registryEntries(Predicate<ItemStack> allowed)
static List<String> registrySelection(List<PaintedSelectionModal.Entry> entries, ItemStack selected)
static List<PaintedSelectionModal.Entry> inventoryEntries(List<ItemStack> choices)
static List<String> inventorySelection(List<PaintedSelectionModal.Entry> entries, ItemStack selected)
void init()
void renderBackground(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
boolean mouseClicked(double x, double y, int button)
boolean mouseDragged(double x, double y, int button, double dx, double dy)
boolean mouseReleased(double x, double y, int button)
boolean mouseScrolled(double x, double y, double sx, double sy)
boolean charTyped(char ch, int modifiers)
boolean keyPressed(int key, int scan, int modifiers)
void onClose()
void removed()
boolean isPauseScreen()
```

[Source: ItemPickerScreen.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ItemPickerScreen.java)

</details>

<a id="api-playerselectmodal"></a>
<details>
<summary>PlayerSelectModal — usage and parameters</summary>

Initial identifiers are saved player names/UUID strings. `accepted` receives the resulting list and `closed` releases the modal. Retain it, use `renderStyled`, and forward its events; verify the selected audience on the server.

```java
var modal = new PlayerSelectModal(initialPlayerIds, "Everyone", accepted, closed);
```

Calls and parameter types (`client.ui`):

```text
PlayerSelectModal(Collection<String> initial, String emptyLabel, Consumer<List<String>> accepted, Runnable closed)
boolean isOpen()
static String selectionLabel(Collection<String> players, String emptyLabel)
@Deprecated public void render(GuiGraphics graphics, Font font, int width, int height, ColorPickerModal.Chrome chrome, int mouseX, int mouseY)
void renderStyled(GuiGraphics graphics, Font font, int width, int height, Appearance appearance, int mouseX, int mouseY)
boolean mouseClicked(double x, double y, int button)
boolean mouseScrolled(double amount)
boolean keyPressed(int key, int scan, int modifiers)
boolean charTyped(char ch, int modifiers)
void accept()
void cancel()
PanelRenderer.void draw(GuiGraphics graphics, int x, int y, int width, int height)
ButtonRenderer.void draw(GuiGraphics graphics, Font font, int x, int y, int width, int height, String label, boolean hovered)
FieldRenderer.void draw(GuiGraphics graphics, int x, int y, int width, int height, boolean focused)
record Appearance(PanelRenderer panel, ButtonRenderer button, FieldRenderer field, int titleColor, int nameColor, int mutedColor, int accentColor, int row, int rowHovered)
```

[Source: PlayerSelectModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PlayerSelectModal.java)

</details>

<a id="api-soundpickermodal"></a>
<details>
<summary>SoundPickerModal — usage and parameters</summary>

Artwork describes the grid/control regions; IDs are sound resources. Retain and forward input until accepted/closed, and call `close()` on removal so its local preview stops. Selection does not start a permanent world sound.

```java
var modal = new SoundPickerModal(appearance, font, selectedSound, accepted, closed);
```

Calls and parameter types (`client.ui`):

```text
SoundPickerModal(Appearance appearance, Font font, ResourceLocation initial, Consumer<ResourceLocation> accepted, Runnable closed)
SoundPickerModal(Appearance appearance, Font font, List<SoundCatalog.Entry> entries, SoundPreview preview, ResourceLocation initial, Consumer<ResourceLocation> accepted, Runnable closed)
boolean isOpen()
void render(GuiGraphics graphics, Font font, int width, int height, int mouseX, int mouseY, float partialTick)
boolean mouseClicked(int width, int height, double mouseX, double mouseY, int button)
boolean mouseDragged(int width, int height, double mouseY, int button)
boolean mouseReleased()
boolean mouseScrolled(double amount)
boolean keyPressed(int key, int scan, int modifiers)
boolean charTyped(char ch, int modifiers)
void accept()
void close()
record EntryLayout(Region checkbox, Region icon, Region label)
record Layout(Region title, Region search, Region grid, Region scrollbar, Region footer, Region accept, Region cancel, EntryLayout entry)
record Appearance(GuiTextureRegion panel, GuiTextureRegion entry, GuiTextureRegion tick, Layout layout)
```

[Source: SoundPickerModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/SoundPickerModal.java)

</details>

<a id="api-texturepickermodal"></a>
<details>
<summary>TexturePickerModal — usage and parameters</summary>

`resources` is the client resource manager and the selected/result values are texture IDs. The returned `PaintedSelectionModal` owns search/selection state; forward its events and release it on close/resource changes.

```java
var modal = TexturePickerModal.open(appearance, font, title,
        resources, selectedTexture, accepted, closed);
```

Calls and parameter types (`client.ui`):

```text
static List<PaintedSelectionModal.Entry> catalog(ResourceManager resources)
static PaintedSelectionModal open(PaintedSelectionModal.Appearance appearance, Font font, Component title, ResourceManager resources, ResourceLocation initial, Consumer<ResourceLocation> accepted, Runnable closed)
```

[Source: TexturePickerModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/TexturePickerModal.java)

</details>

<a id="api-imagesourcemodal"></a>
<details>
<summary>ImageSourceModal — usage and parameters</summary>

`apply` receives the selected source string; `upload` opens your host-approved upload path and `close` releases the modal. Render with viewport/style and forward events. `validUrl` validates shape only; downloading/storage still follows the host policy.

```java
var modal = new ImageSourceModal(initialUrl, apply, upload, close);
```

Calls and parameter types (`client.ui`):

```text
ImageSourceModal(String initial, Consumer<String> apply, Runnable upload, Runnable close)
ImageSourceModal withAppearance(TextureAppearance appearance)
void render(GuiGraphics graphics, Font font, int screenWidth, int screenHeight, int mouseX, int mouseY, HelpModalStyle style)
boolean mouseClicked(double mouseX, double mouseY, int button)
static boolean validUrl(String source)
boolean keyPressed(int key, int scan, int modifiers)
boolean charTyped(char val, int modifiers)
boolean mouseDragged(double mouseX, double mouseY, int button, double dragX, double dragY)
boolean mouseReleased(double mouseX, double mouseY, int button)
record TextureAppearance(GuiTextureRegion panel, GuiTextureRegion button, int titleColor, int promptColor)
```

[Source: ImageSourceModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ImageSourceModal.java)

</details>

<a id="api-linkfrequencymodal"></a>
<details>
<summary>LinkFrequencyModal — usage and parameters</summary>

`first/second` are frequency template stacks, zero selects the first slot initially, and `changed` receives both selected templates. The background is a `GuiTextureRegion`. Retain the modal; these are ghost choices, not player-item consumption.

```java
var modal = new LinkFrequencyModal(background, first, second, 0, changed);
```

Calls and parameter types (`client.ui`):

```text
LinkFrequencyModal(GuiTextureRegion background, ItemStack first, ItemStack second, int selected, BiConsumer<ItemStack, ItemStack> changed)
LinkFrequencyModal(GuiTextureRegion background, GuiTextureRegion redSlot, GuiTextureRegion blueSlot, ItemStack first, ItemStack second, int selected, BiConsumer<ItemStack, ItemStack> changed)
static void frame(GuiGraphics graphics, Font font, GuiTextureRegion background, int x, int y, String title, int color)
static PaintedSelectionModal itemPicker(Font font, ItemStack selected, java.util.function.Consumer<ItemStack> accept, Runnable closed)
boolean isOpen()
void render(GuiGraphics graphics, Font font, int width, int height, int mouseX, int mouseY)
boolean mouseClicked(Font font, int width, int height, double x, double y, int button)
boolean keyPressed(int key, int scan, int modifiers)
boolean charTyped(char ch, int modifiers)
boolean mouseScrolled(double amount)
boolean mouseDragged(int width, int height, double y, int button)
boolean mouseReleased()
boolean mouseReleased(double x, double y, int button)
```

[Source: LinkFrequencyModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/LinkFrequencyModal.java)

</details>

<a id="api-itemsearchquery"></a>
<details>
<summary>ItemSearchQuery — usage and parameters</summary>

The ID/stack describe a real catalogue entry. Compile once per changed query, then test entries. The shared parser supports name/mod/tag search consistently without requiring a recipe-viewer integration.

```java
var entry = ItemSearchQuery.item(itemId, stack);
boolean visible = ItemSearchQuery.compile("@minecraft iron").test(entry);
```

Calls and parameter types (`client.ui`):

```text
static Entry item(ResourceLocation id, ItemStack stack)
static Predicate<Entry> compile(String query)
record Entry(String id, String name, String mod, List<String> tags)
```

[Source: ItemSearchQuery.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ItemSearchQuery.java)

</details>

<a id="api-itemcountrenderer"></a>
<details>
<summary>ItemCountRenderer — usage and parameters</summary>

The count is long and the origin is a sixteen-pixel item slot. `label(count)` supplies the same abbreviated text if you need to measure it. Draw after the item icon; the number is display data, not a mutable stack count.

```java
ItemCountRenderer.render(graphics, font, totalCount, slotX, slotY);
```

Calls and parameter types (`client.ui`):

```text
static String label(long count)
static void render(GuiGraphics graphics, Font font, long count, int x, int y)
```

[Source: ItemCountRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ItemCountRenderer.java)

</details>

<a id="api-itemiconbutton"></a>
<details>
<summary>ItemIconButton — usage and parameters</summary>

Bounds are GUI pixels, message supplies accessibility text, icon is an `ItemStack`, and the callback runs the existing UI action. Add it to the screen’s widget lifecycle.

```java
var button = new ItemIconButton(x, y, 20, 20,
        Component.literal("Choose item"), icon, pressed -> openPicker.run());
```

Calls and parameter types (`client.ui`):

```text
ItemIconButton(int x, int y, int width, int height, Component message, ItemStack icon, OnPress onPress)
void renderString(GuiGraphics graphics, Font font, int color)
```

[Source: ItemIconButton.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ItemIconButton.java)

</details>

<a id="api-layereditemrenderer"></a>
<details>
<summary>LayeredItemRenderer — usage and parameters</summary>

Coordinates/size are GUI pixels. This fits the item within the surrounding control’s layer. Use a presentation stack and let the menu handle actual inventory operations.

```java
LayeredItemRenderer.renderVisible(graphics, stack, x, y, 24);
```

Calls and parameter types (`client.ui`):

```text
static void render(GuiGraphics graphics, ItemStack stack, int x, int y)
static void renderVisible(GuiGraphics graphics, ItemStack stack, int x, int y)
static void renderVisible(GuiGraphics graphics, ItemStack stack, int x, int y, int size)
```

[Source: LayeredItemRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/LayeredItemRenderer.java)

</details>

<a id="api-playerinventorycursor"></a>
<details>
<summary>PlayerInventoryCursor — usage and parameters</summary>

Use the current active menu. Slot/button are its actual player inventory interaction; the helper retains native carried-stack synchronization. Ghost targets copy the carried template instead of consuming it. Return the carried stack through `returnCarried` when your flow closes.

```java
var cursor = PlayerInventoryCursor.current();
ItemStack carried = cursor.carried();
boolean handled = cursor.click(inventorySlot, button);
```

Calls and parameter types (`client.ui`):

```text
static PlayerInventoryCursor current()
ItemStack carried()
boolean click(int inventorySlot, int button)
boolean returnCarried()
boolean renderedByHost()
```

[Source: PlayerInventoryCursor.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PlayerInventoryCursor.java)

</details>

<a id="api-helpmodalstyle"></a>
<details>
<summary>HelpModalStyle — usage and parameters</summary>

The record parameters below name the panel/border/text/accent colour roles; values are ARGB. Retain one style and pass it to the modal’s render method for consistent chrome.

```java
var style = new HelpModalStyle(0xFF17212D, 0xFF202D3B, 0xFF3B4F69,
        0xFFEAF2FF, 0xFF91A4BC, 0xFFAEBEFF);
```

Calls and parameter types (`client.ui`):

```text
record HelpModalStyle(int background, int panel, int border, int text, int muted, int accent)
public static final HelpModalStyle DEFAULT
```

[Source: HelpModalStyle.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HelpModalStyle.java)

</details>

<a id="api-helpmodalappearance"></a>
<details>
<summary>HelpModalAppearance — usage and parameters</summary>

`appearance` is the configured panel artwork/layout record. The dimensions are the current GUI viewport; use its transform for both drawing and pointer input so a scaled painted modal’s hit regions stay aligned.

```java
GuiCanvasTransform transform = appearance.transform(screenWidth, screenHeight);
```

Calls and parameter types (`client.ui`):

```text
record HelpModalAppearance(GuiTextureRegion panel, int headerHeight, int footerHeight, int titleColor, int footerColor, float preferredScale)
GuiCanvasTransform transform(int width, int height)
record Region(int x, int y, int width, int height)
```

[Source: HelpModalAppearance.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HelpModalAppearance.java)

</details>

<a id="api-textinputmodal"></a>
<details>
<summary>TextInputModal — usage and parameters</summary>

Title/label are Components, initial is the current string, and 64 is the character limit. The consumer receives accepted text; the Runnable closes it. Render after background controls and forward key/character/mouse input to the retained modal first.

```java
var modal = new TextInputModal(font, title, Component.literal("Name"),
        initial, 64, accepted, closed);
```

Calls and parameter types (`client.ui`):

```text
TextInputModal(Font font, Component title, Component label, String initial, int limit, Consumer<String> confirmed, Runnable closed)
void appearance(HelpModalStyle style, Painter painter)
void texture(TextureAppearance appearance)
void confirmLabel(Component label)
String value()
void value(String val)
void render(GuiGraphics graphics, int width, int height, int mouseX, int mouseY, float partialTick)
boolean mouseClicked(double x, double y, int button)
boolean mouseDragged(double x, double y, int button, double dx, double dy)
boolean charTyped(char ch, int modifiers)
boolean keyPressed(int key, int scan, int modifiers)
Surface: PANEL, HEADER, BUTTON
Painter.void draw(GuiGraphics graphics, Surface surface, int x, int y, int width, int height, boolean hovered)
record TextureAppearance(com.rieno.gadgetsandgizmos.lib.client.render.GuiTextureRegion panel, Bounds input, Bounds cancel, Bounds accept, int titleY, int labelX, int labelY, int titleColor, int labelColor, float scale)
record Bounds(int x, int y, int width, int height)
```

[Source: TextInputModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/TextInputModal.java)

</details>

<a id="api-textinputscreen"></a>
<details>
<summary>TextInputScreen — usage and parameters</summary>

Use this in your existing `TextInputScreen` subclass after constructing its `EditBox`. The base constructor takes parent/title/initial text/confirm callback/character limit. `initializeInput` applies shared focus/accept behaviour; `confirm` completes through the supplied callback.

```java
initializeInput(addRenderableWidget(field));
```

Calls and parameter types (`client.ui`):

```text
TextInputScreen(Screen parent, Component title, String initialText, Consumer<String> onConfirm, int maximumLength)
Screen parent()
void initializeInput(EditBox field)
void confirm()
boolean keyPressed(int keyCode, int scanCode, int modifiers)
void onClose()
void renderBackground(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
boolean isPauseScreen()
```

[Source: TextInputScreen.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/TextInputScreen.java)

</details>

<a id="api-plaintextmodal"></a>
<details>
<summary>PlainTextModal — usage and parameters</summary>

Content is local text/Markdown. Retain the modal and forward its scrolling, selection, clipboard, and close events. `setContent` refreshes an existing presentation without discarding the owning screen.

```java
var modal = new PlainTextModal(title, content, Component.literal("Copy"))
        .withMarkdown();
```

Calls and parameter types (`client.ui`):

```text
PlainTextModal(Component title, String content, Component copyLabel)
void setContent(String content)
PlainTextModal withAppearance(TextureAppearance appearance)
PlainTextModal withAction(Component label, Runnable action)
PlainTextModal withMarkdown()
void render(GuiGraphics graphics, Font font, int width, int height, int mouseX, int mouseY, HelpModalStyle style)
boolean mouseClicked(int width, int height, double mouseX, double mouseY, int button, Runnable close)
boolean mouseDragged(int width, int height, double mouseY)
boolean mouseReleased()
boolean mouseScrolled(double amount)
boolean keyPressed(int key, Runnable close)
record TextureAppearance(HelpModalAppearance frame, GuiTextureRegion copyButton, HelpModalAppearance.Region content, HelpModalAppearance.Region copy)
```

[Source: PlainTextModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PlainTextModal.java)

</details>

<a id="api-filedialogs"></a>
<details>
<summary>FileDialogs — usage and parameters</summary>

The path is a client-side suggestion, the strings describe its file filter, and `chosen` receives a selected Path on the client thread. Write the export in that callback with normal I/O error handling; the native dialog itself runs off the render thread.

```java
FileDialogs.save("Export graph", suggestedPath, "*.json", "JSON files", chosen);
```

Calls and parameter types (`client.ui`):

```text
static void save(String title, Path suggested, String pattern, String description, Consumer<Path> chosen)
```

[Source: FileDialogs.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/FileDialogs.java)

</details>

<a id="api-guiscrollbar"></a>
<details>
<summary>GuiScrollbar — usage and parameters</summary>

Create with track/thumb colours or textures and retain it. Configure integer scroll limits and GUI bounds, then forward click/drag/release. Read `value()` after input; maximum is an offset, not total item count.

```java
scrollbar.configure(x, y, 8, height, maximumOffset, currentOffset);
scrollbar.render(graphics);
```

Calls and parameter types (`client.ui`):

```text
GuiScrollbar(GuiTextureRegion track, GuiTextureRegion thumb)
GuiScrollbar(int trackColor, int thumbColor)
void configure(int x, int y, int width, int height, int maximum, int value)
void configure(int x, int y, int width, int height, int maximum, int value, int thumbHeight)
int value()
double fraction()
boolean contains(double mouseX, double mouseY)
void render(GuiGraphics graphics)
void render(GuiGraphics graphics, int trackColor, int thumbColor)
boolean mouseClicked(double mouseX, double mouseY, int button)
boolean mouseDragged(double mouseY, int button)
boolean mouseReleased()
void reset()
```

[Source: GuiScrollbar.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/GuiScrollbar.java)

</details>

<a id="api-listscrollstate"></a>
<details>
<summary>ListScrollState — usage and parameters</summary>

Retain the scroll state. Row height and viewport height are pixels; scrolling is pixel-based and includes partial rows. Use `rowOffset(index)` when drawing and `ensureVisible(index)` for keyboard selection.

```java
scroll.configure(entries.size(), 20, viewportHeight);
scroll.scrollBy(20);
int first = scroll.firstVisibleIndex();
```

Calls and parameter types (`client.ui`):

```text
void configure(int count, int rowHeight, int viewportHeight)
int offset()
int maximumOffset()
int firstVisibleIndex()
int rowOffset(int index)
double fraction()
void scrollBy(int pixels)
void scrollToFraction(double fraction)
void ensureVisible(int index)
```

[Source: ListScrollState.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ListScrollState.java)

</details>

<a id="api-persistenttoaststack"></a>
<details>
<summary>PersistentToastStack — usage and parameters</summary>

Messages are strings, horizontal bounds/bottom are screen pixels, and row height/gap bound the stack above the toolbar. The Background callback paints each notice. The returned edge lets surrounding layout reserve space.

```java
int top = PersistentToastStack.draw(graphics, font, messages,
        left, right, bottom, 20, 4, 0xFFFFFFFF, background);
```

Calls and parameter types (`client.ui`):

```text
static int draw(GuiGraphics graphics, Font font, List<String> messages, int left, int right, int bottom, int rowHeight, int gap, int color, Background background)
Background.void draw(GuiGraphics graphics, int x, int y, int width)
```

[Source: PersistentToastStack.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/PersistentToastStack.java)

</details>

<a id="api-viewportnotice"></a>
<details>
<summary>ViewportNotice — usage and parameters</summary>

Messages are Components and width is the available screen strip. Retain layout until text/width changes. Draw outside the viewport’s pan/zoom transform so the notice remains readable.

```java
var layout = ViewportNotice.layout(font, messages, width);
ViewportNotice.render(graphics, font, layout, x, y, background, accent, textColor);
```

Calls and parameter types (`client.ui`):

```text
static Layout layout(Font font, List<Component> messages, int width)
static void render(GuiGraphics graphics, Font font, Layout layout, int x, int y, int background, int accent, int text)
record Layout(List<FormattedCharSequence> lines, int width, int height)
```

[Source: ViewportNotice.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ViewportNotice.java)

</details>

<a id="api-shortcutbanner"></a>
<details>
<summary>ShortcutBanner — usage and parameters</summary>

Each Shortcut has a key label and action Component. Width is the reserved strip; scale affects measurement and painting. Use `layout.height()` to leave space below viewport content.

```java
var layout = ShortcutBanner.layout(font, shortcuts, width, 1, keyColor, textColor);
ShortcutBanner.render(graphics, font, layout, x, bottom, width, background, border);
```

Calls and parameter types (`client.ui`):

```text
static Layout layout(Font font, List<Shortcut> shortcuts, int width, float scale, int keyColor, int textColor)
static void render(GuiGraphics graphics, Font font, Layout layout, int x, int bottom, int width, int background, int border)
record Shortcut(String keys, Component action)
record Layout(List<FormattedCharSequence> lines, float scale, int height)
```

[Source: ShortcutBanner.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ShortcutBanner.java)

</details>

<a id="api-shortcutsmodal"></a>
<details>
<summary>ShortcutsModal — usage and parameters</summary>

The constructor takes displayed shortcuts, optionally separate contextual/all lists. Retain it and forward render/mouse/scroll/key input with the same bounds and close callback.

```java
var modal = new ShortcutsModal(title, List.of(
        new ShortcutsModal.Shortcut("Ctrl+S", Component.literal("Save"))));
```

Calls and parameter types (`client.ui`):

```text
ShortcutsModal(Component title, List<Shortcut> shortcuts)
ShortcutsModal(Component title, List<Shortcut> contextual, List<Shortcut> all)
ShortcutsModal withAppearance(TextureAppearance appearance)
void render(GuiGraphics graphics, Font font, int width, int height, int mouseX, int mouseY, HelpModalStyle style)
boolean mouseClicked(int width, int height, double mouseX, double mouseY, int button, Runnable close)
boolean mouseDragged(int width, int height, double mouseY)
boolean mouseReleased()
boolean mouseScrolled(double amount)
boolean keyPressed(int key, Runnable close)
record Shortcut(String keys, Component description)
record TextureAppearance(HelpModalAppearance frame, GuiTextureRegion entry, int dividerX, HelpModalAppearance.Region content)
```

[Source: ShortcutsModal.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ShortcutsModal.java)

</details>

<a id="api-cursorhintbutton"></a>
<details>
<summary>CursorHintButton — usage and parameters</summary>

Call during the existing screen’s initialization. Width/height are the current GUI viewport; the helper supplies the persistent cursor-help toggle and placement. Reinitialize with a resized screen.

```java
addRenderableWidget(CursorHintButton.create(font, width, height));
```

Calls and parameter types (`client.ui`):

```text
static Button create(Font font, int screenWidth, int screenHeight)
```

[Source: CursorHintButton.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/CursorHintButton.java)

</details>

<a id="api-hudwidgetrenderer"></a>
<details>
<summary>HudWidgetRenderer — usage and parameters</summary>

The style carries palette/font/control presets. Size is authored canvas units and fraction is normalized progress. A surface canvas uses the same layout for world rendering; interaction remains the server host’s responsibility.

```java
var canvas = HudWidgetRenderer.gui(graphics, font);
HudWidgetRenderer.draw(canvas, font, "progress", style,
        140, 20, "Fuel", fraction, true, false);
```

Calls and parameter types (`client.ui`):

```text
static void transform(PoseStack poses, WidgetElementLayout.Element element)
static void draw(Canvas canvas, Font font, String type, Style style, int width, int height, String text, double amount, boolean active, boolean hovered)
static void dropdown(Canvas canvas, Font font, Style style, int width, int height, String text, HudStyleCatalog.DropdownStyle preset, boolean open, boolean hovered)
static void wrappedText(Canvas canvas, Font font, Style style, HudControlRenderer.Rect bounds, String text)
static void placeholder(Canvas canvas, Font font, String text, int width, int height)
static Canvas gui(GuiGraphics graphics, Font font)
static Canvas surface(PoseStack poses, MultiBufferSource buffers, Font font, float depth, float layerStep, float textDepth, int light)
static Canvas litSurface(PoseStack poses, MultiBufferSource buffers, Font font, float depth, float layerStep, float textDepth, int light)
Canvas.void text(Component text, double x, double y, float scale, int color)
record Style(HudControlRenderer.Palette palette, double fontSize, String fontStyle, int textColor, HudStyleCatalog.ControlStyle control, HudStyleCatalog.ProgressStyle progress, boolean checkbox, GuiNineSlice textInput)
```

[Source: HudWidgetRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HudWidgetRenderer.java)

</details>

<a id="api-hudwidgetpaint"></a>
<details>
<summary>HudWidgetPaint — usage and parameters</summary>

`paints` maps element paint roles to `ColorRamp`; `painter` draws through the supplied canvas/style pair. The boolean requests box treatment. Keep the same canvas dimensions as the element’s normal renderer.

```java
HudWidgetPaint.draw(canvas, font, width, style, paints, true, painter);
```

Calls and parameter types (`client.ui`):

```text
static void draw(HudWidgetRenderer.Canvas canvas, Font font, int width, HudWidgetRenderer.Style style, Map<String, ColorRamp> paints, boolean box, BiConsumer<HudWidgetRenderer.Canvas, HudWidgetRenderer.Style> painter)
static void quad(HudControlRenderer.Canvas canvas, double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, ColorPaint paint, int layer)
static Component text(Font font, Component text, ColorRamp ramp, double x, float scale, double width)
```

[Source: HudWidgetPaint.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HudWidgetPaint.java)

</details>

<a id="api-widgetcanvasrenderer"></a>
<details>
<summary>WidgetCanvasRenderer — usage and parameters</summary>

`layout` is `WidgetCanvasProjection.Layout`, elements are the authored ListTag, and resolve supplies current element data. The boolean constrains layout; painter draws each transformed element. Use this same authored geometry for picking.

```java
WidgetCanvasRenderer.render(poses, layout, elements, true, resolve, painter);
```

Calls and parameter types (`client.ui`):

```text
static boolean preview(GuiGraphics graphics, GraphValue val, int x, int y, int width, int height, ElementPainter painter)
static boolean preview(GuiGraphics graphics, GraphValue val, int x, int y, int width, int height, Frame frame, FramePainter background, ElementPainter painter)
static void render(PoseStack poses, WidgetCanvasProjection.Layout canvas, ListTag elements, boolean constrain, UnaryOperator<CompoundTag> resolve, ElementPainter painter)
record Frame(int left, int top, int right, int bottom)
FramePainter.void draw(GuiGraphics graphics, int canvasWidth, int canvasHeight)
ElementPainter.void draw(CompoundTag element, int width, int height)
```

[Source: WidgetCanvasRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/WidgetCanvasRenderer.java)

</details>

<a id="api-hudcontrolrenderer"></a>
<details>
<summary>HudControlRenderer — usage and parameters</summary>

The canvas can be GUI or textured world output. `bounds` is a Rect in that canvas, palette supplies colours/radius, and fraction is normalized. This paints a control; the host owns its value and input.

```java
HudControlRenderer.progress(canvas, bounds, palette,
        HudStyleCatalog.ProgressStyle.SOLID, fraction);
```

Calls and parameter types (`client.ui`):

```text
static void panel(Canvas canvas, Rect bounds, Palette palette)
static Canvas gui(GuiGraphics graphics)
static Canvas textured(VertexConsumer vertices, Matrix4f pose, float depth, float layerStep, int light)
static void panel(Canvas canvas, Rect bounds, int background, int border, double borderWidth, double radius)
static void panel(Canvas canvas, Rect bounds, ColorPaint background, ColorPaint border, double borderWidth, double radius)
static Rect button(Canvas canvas, Rect bounds, Palette colors, ControlStyle style, boolean pressed, boolean hovered)
static Rect toggle(Canvas canvas, Rect bounds, Palette colors, ControlStyle style, boolean active, boolean hovered, boolean checkbox)
static void slider(Canvas canvas, Rect bounds, Palette colors, ControlStyle style, double requestedAmount, boolean hovered)
static Rect progress(Canvas canvas, Rect bounds, Palette colors, ProgressStyle style, double requestedAmount, boolean vertical)
static Rect progress(Canvas canvas, Rect bounds, Palette colors, ProgressStyle style, double requestedAmount)
Canvas.void quad(double x1, double y1, double x2, double y2, double x3, double y3, double x4, double y4, int color, int layer)
Canvas.default ColorPaint paint(String property, int fallback)
record Rect(double x, double y, double width, double height)
record Palette(int background, int accent, int gradient, int track, int border, double borderWidth, double radius, double scale)
```

[Source: HudControlRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HudControlRenderer.java)

</details>

<a id="api-huddropdownrenderer"></a>
<details>
<summary>HudDropdownRenderer — usage and parameters</summary>

Use the same canvas/bounds/palette as other HUD controls. The booleans select visual states; keep the actual open popup and chosen option in the host UI model.

```java
HudDropdownRenderer.control(canvas, bounds, palette,
        HudStyleCatalog.DropdownStyle.FLAT, open, hovered);
```

Calls and parameter types (`client.ui`):

```text
static HudControlRenderer.Rect control(HudControlRenderer.Canvas canvas, HudControlRenderer.Rect bounds, HudControlRenderer.Palette palette, HudStyleCatalog.DropdownStyle style, boolean open, boolean hovered)
static void panel(HudControlRenderer.Canvas canvas, HudControlRenderer.Rect bounds, HudControlRenderer.Palette palette, HudStyleCatalog.DropdownStyle style, boolean hovered)
```

[Source: HudDropdownRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HudDropdownRenderer.java)

</details>

<a id="api-huddropdownscreen"></a>
<details>
<summary>HudDropdownScreen — usage and parameters</summary>

`options` supplies the current typed option list, selectedKey is stable, and anchor is a canvas Rect. The consumer receives a chosen key. Open on the client and validate that key against current server options before editing.

```java
var popup = new HudDropdownScreen(parent, options, selectedKey, "Mode",
        style, HudStyleCatalog.DropdownStyle.FLAT, anchor, selection);
```

Calls and parameter types (`client.ui`):

```text
HudDropdownScreen(Screen parent, Supplier<List<DropdownOptions.Option>> options, String selected, String prompt, HudWidgetRenderer.Style style, HudStyleCatalog.DropdownStyle preset, HudControlRenderer.Rect anchor, Consumer<String> selection)
void render(GuiGraphics graphics, int mouseX, int mouseY, float partialTick)
boolean mouseClicked(double mouseX, double mouseY, int button)
boolean mouseScrolled(double mouseX, double mouseY, double horizontal, double vertical)
boolean keyPressed(int key, int scan, int modifiers)
void onClose()
boolean isPauseScreen()
```

[Source: HudDropdownScreen.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HudDropdownScreen.java)

</details>

<a id="api-hudtextlayout"></a>
<details>
<summary>HudTextLayout — usage and parameters</summary>

Font style is its authored style string, width/minimum height are logical units, scale is text scale, and `true` wraps. Measure and draw with the same font/canvas; rebuild when text or width changes.

```java
var text = HudTextLayout.create(font, message, "", width, 20, 1, true);
text.draw(canvas, font, 0xFFFFFFFF);
```

Calls and parameter types (`client.ui`):

```text
record HudTextLayout(List<Component> lines, float scale, int height)
static HudTextLayout create(Font font, String text, String fontStyle, int width, int minimumHeight, double scale, boolean wrap)
void draw(HudWidgetRenderer.Canvas canvas, Font font, int color)
```

[Source: HudTextLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HudTextLayout.java)

</details>

<a id="api-controllerpanels"></a>
<details>
<summary>ControllerPanels — usage and parameters</summary>

Bounds are GUI pixels; the booleans choose hover, active, and green presentation. This is painting only: use matching hit bounds and the host’s validated action callback.

```java
ControllerPanels.renderTextButton(graphics, font, x, y, 100, 20,
        Component.literal("Apply"), hovered, enabled, true);
```

Calls and parameter types (`client.ui`):

```text
static void renderTextButton(GuiGraphics graphics, Font font, int x, int y, int width, int height, Component text, boolean hovered, boolean active, boolean green)
static void renderTextButton(GuiGraphics graphics, Font font, int x, int y, int width, int height, Component text, boolean hovered, boolean active, boolean green, int activeTextColor, int inactiveTextColor)
static void renderTextButton(GuiGraphics graphics, Font font, int x, int y, int width, int height, Component text, boolean hovered, boolean active, boolean green, int activeTextColor, int inactiveTextColor, boolean darkenWhenInactive)
public static final ResourceLocation SPRITE_TEXTURE
public static final ResourceLocation PANEL_TEXTURE
public static final ResourceLocation CONTROLS_TEXTURE
public static final int BANNER_TITLE_COLOR
public static final int LABEL_COLOR
```

[Source: ControllerPanels.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ControllerPanels.java)

</details>

<a id="api-displayframepreview"></a>
<details>
<summary>DisplayFramePreview — usage and parameters</summary>

`frame` is the host’s copied display envelope. Bounds are GUI pixels and the preview shares the source’s fitted media/terminal/camera layout. Use `point` for matching pointer mapping and release live capture demand when hidden.

```java
if (DisplayFramePreview.supports(frame)) {
    DisplayFramePreview.draw(graphics, font, frame, x, y, width, height);
}
```

Calls and parameter types (`client.ui`):

```text
static void register(ResourceLocation format, Renderer renderer)
static boolean supports(CompoundTag frame)
static GraphPortInspector.GuiPreview preview(CompoundTag frame)
static GraphPortInspector.GuiPreview preview(CompoundTag frame, com.rieno.gadgetsandgizmos.lib.view.ViewCaptureProfile profile)
static double[] point(CompoundTag frame, int width, int height, double x, double y)
static void draw(GuiGraphics graphics, Font font, CompoundTag frame, int x, int y, int width, int height)
Renderer.void draw(GuiGraphics graphics, Font font, CompoundTag frame, int x, int y, int width, int height)
```

[Source: DisplayFramePreview.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/DisplayFramePreview.java)

</details>

<a id="api-hologramplanecanvasrenderer"></a>
<details>
<summary>HologramPlaneCanvasRenderer — usage and parameters</summary>

The saved HologramPlane supplies world placement; elements are the authored canvas ListTag, resolve supplies current values, and painter draws an element. Use `surface` to create a canvas sharing its fixed pixel/world scale.

```java
HologramPlaneCanvasRenderer.render(poses, plane, elements, resolve, painter);
```

Calls and parameter types (`client.ui`):

```text
static HudWidgetRenderer.Canvas surface(PoseStack poses, MultiBufferSource buffers, Font font)
static int light(boolean emissive, int ambient)
static HudWidgetRenderer.Canvas surface(PoseStack poses, MultiBufferSource buffers, Font font, boolean emissive, int ambient)
static void render(PoseStack poses, HologramPlane plane, ListTag elements, UnaryOperator<CompoundTag> resolve, WidgetCanvasRenderer.ElementPainter painter)
public static final float CONTENT_DEPTH
```

[Source: HologramPlaneCanvasRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/HologramPlaneCanvasRenderer.java)

</details>

<a id="api-graphportinspector"></a>
<details>
<summary>GraphPortInspector — usage and parameters</summary>

`inspection` is a detached `GraphPortInspection` and `imagePreview` implements its bounded image callback. Supply real viewport/mouse coordinates so the bubble remains on screen. This must not evaluate effectful graph nodes just to draw a preview.

```java
GraphPortInspector.render(graphics, font, screenWidth, screenHeight,
        mouseX, mouseY, inspection, style, imagePreview);
```

Calls and parameter types (`client.ui`):

```text
static void render(GuiGraphics graphics, Font font, int screenWidth, int screenHeight, int mouseX, int mouseY, GraphPortInspection port, HelpModalStyle style, ImagePreview images)
static void render(GuiGraphics graphics, Font font, int screenWidth, int screenHeight, int mouseX, int mouseY, GraphPortInspection port, Appearance appearance, ImagePreview images)
static void render(GuiGraphics graphics, Font font, int screenWidth, int screenHeight, int mouseX, int mouseY, GraphPortInspection port, Appearance appearance, ImagePreview images, GuiPreview preview)
Bubble.Bubble()
Bubble.Rect bounds()
Bubble.State state()
Bubble.void follow(double x, double y, boolean moving)
Bubble.void codeEditing(Consumer<String> changed, List<String> completions)
Bubble.void peripherals(List<com.rieno.gadgetsandgizmos.lib.script.ScriptPeripheral> vals)
Bubble.void guiPreview(GuiPreview preview)
Bubble.void terminalInput(Consumer<com.rieno.gadgetsandgizmos.lib.script.ScriptInput> input)
Bubble.void blur()
Bubble.boolean editing()
Bubble.boolean terminalFocused()
Bubble.boolean keyPressed(int key)
Bubble.boolean keyPressed(int key, int modifiers)
Bubble.boolean charTyped(char ch)
Bubble.boolean charTyped(char ch, int modifiers)
Bubble.boolean keyReleased(int key)
Bubble.List<String> path()
Bubble.boolean contains(double x, double y)
Bubble.void hide()
Bubble.void render(GuiGraphics graphics, Font font, int screenWidth, int screenHeight, int anchorX, int anchorY, GraphPortInspection port, Appearance appearance, ImagePreview images, boolean interactive, int mouseX, int mouseY, List<Rect> occupied, Runnable closed)
Bubble.void renderGraph(GuiGraphics graphics, Font font, Rect canvas, GraphViewport viewport, State initial, GraphPortInspection port, Appearance appearance, ImagePreview images, int mouseX, int mouseY, Consumer<State> changed, Runnable closed)
Bubble.void renderGraph(GuiGraphics graphics, Font font, Rect canvas, GraphViewport viewport, State initial, GraphPortInspection port, Appearance appearance, ImagePreview images, int mouseX, int mouseY, Consumer<State> changed, Runnable closed, float depth, float depthScale)
Bubble.boolean mouseClicked(double x, double y, int button)
Bubble.boolean mouseDragged(double x, double y, int button)
Bubble.boolean mouseReleased()
Bubble.boolean mouseScrolled(double x, double y, double amount)
Bubble.boolean mouseScrolled(double x, double y, double horizontal, double vertical, boolean shift)
GuiPreview.void draw(GuiGraphics graphics, Font font, Rect bounds)
GuiPreview.default boolean showWithData()
GuiPreview.default double[] point(Rect bounds, double x, double y)
record Appearance(HelpModalStyle style, int titleColor, FramePainter frame, ControlPainter control, Component title, Font titleFont, Font codeFont)
FramePainter.void draw(GuiGraphics graphics, int x, int y, int width, int height, int titleHeight)
ControlPainter.void draw(GuiGraphics graphics, Rect bounds, boolean hovered)
ImagePreview.boolean draw(GuiGraphics graphics, GraphValue value, int x, int y, int width, int height)
ImagePreview.default boolean drawWidget(GuiGraphics graphics, GraphValue value, int x, int y, int width, int height)
record Rect(int x, int y, int width, int height)
```

[Source: GraphPortInspector.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/GraphPortInspector.java)

</details>

<a id="api-graphprofilerpanel"></a>
<details>
<summary>GraphProfilerPanel — usage and parameters</summary>

Retain the panel; `profile` is the host’s GraphProfile snapshot. Bounds are GUI pixels and colours are ARGB. `nodes` supplies readable node labels; forward click/scroll for selection without evaluating the graph.

```java
panel.update(profile);
panel.render(graphics, font, x, y, width, height, text, muted, accent);
```

Calls and parameter types (`client.ui`):

```text
boolean simulated()
GraphProfile profile()
void clear()
String label(String id)
int color(String id)
void update(GraphProfile profile)
void nodes(Map<String, String> names)
boolean click(double mouseX, double mouseY, int x, int y, int width)
void scroll(double amount)
void render(GuiGraphics graphics, Font font, int x, int y, int width, int height, int primary, int secondary, int accent)
static void drawIcon(GuiGraphics graphics, int x, int y, int color)
```

[Source: GraphProfilerPanel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/GraphProfilerPanel.java)

</details>

<a id="api-computemonitorpainter"></a>
<details>
<summary>ComputeMonitorPainter — usage and parameters</summary>

The snapshot is `ComputeMonitorSnapshot`, columns selects monitor organization, and dimensions are canvas units. Capture compute data on its owner thread, then paint the detached snapshot on GUI or world canvas.

```java
ComputeMonitorPainter.draw(canvas, font, snapshot, columns, width, height);
```

Calls and parameter types (`client.ui`):

```text
static void draw(HudWidgetRenderer.Canvas canvas, Font font, ComputeMonitorSnapshot snapshot, int columns, int width, int height)
```

[Source: ComputeMonitorPainter.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ComputeMonitorPainter.java)

</details>

<a id="api-scmpidpanel"></a>
<details>
<summary>ScmPidPanel — usage and parameters</summary>

The suppliers read current tuning and copied telemetry. `changed` saves/sends an accepted edit; `numberEditor` supplies the host’s number dialog. Retain and forward dropdown/drag/scroll input rather than sharing mutable panel state between controllers.

```java
var panel = new ScmPidPanel(font, tuning, telemetry, changed, numberEditor);
```

Calls and parameter types (`client.ui`):

```text
ScmPidPanel(Font font, Supplier<ScmPidTuning> tuning, Supplier<CompoundTag> telemetry, Runnable changed, NumberEditor editor)
void theme(Theme theme, ButtonPainter buttons, PanelPainter panels)
boolean dropdownOpen()
void closeDropdown()
void renderDropdown(GuiGraphics graphics, int mx, int my)
boolean keyPressed(int key)
boolean charTyped(char ch)
void render(GuiGraphics graphics, int x, int y, int width, int height, int mouseX, int mouseY)
boolean mouseClicked(double mx, double my, int button)
boolean mouseDragged(double mx, double my)
void mouseReleased()
boolean mouseScrolled(double mx, double my, double amount)
NumberEditor.void edit(String label, double current, Consumer<Double> accept)
ButtonPainter.void draw(GuiGraphics graphics, int x, int y, int width, String label, int mouseX, int mouseY, boolean selected, boolean dropdown)
PanelPainter.void draw(GuiGraphics graphics, int x, int y, int width, int height)
record Theme(int text, int muted, int accent, int panel, int border, int hover, int canvas)
```

[Source: ScmPidPanel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/ScmPidPanel.java)

</details>

<a id="api-workerrecipedisplay"></a>
<details>
<summary>WorkerRecipeDisplay — usage and parameters</summary>

Use the current level’s registry/recipes to obtain recipe ID, readable name, and preview icon. Save/select `entry.recipeId()`; a translated label or thumbnail is not the persistent recipe identity.

```java
var entries = WorkerRecipeDisplay.entries(level);
```

Calls and parameter types (`client.ui`):

```text
static List<Entry> entries(Level level)
record Entry(ResourceLocation recipeId, Component name, ItemStack icon)
```

[Source: WorkerRecipeDisplay.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/WorkerRecipeDisplay.java)

</details>

`GuiButtonPainter` and `PaintedGuiStyle` share artwork; `GuiControlPreviews` draws previews using that style. `ViewportHelpButtons` and `EquipmentSlotScrollHandler` supply the corresponding small controls. Keep a single control instance for its focus/drag state rather than recreating it during rendering.

`GuiRenderLayer` orders overlapping UI work. `GuiFonts` and the text render helpers resolve display fonts; resource reload can replace those resources. A clipped/transformed canvas needs a matching inverse pointer transform before forwarding mouse events.

## Block and Item Presentations

An existing host can expose layered visuals through `blockentity.BlockEntityModelLayers`, `BlockEntityItemLayers`, and `BlockEntityLightLayers`. These describe content; they do not register a new block.

For example, the relevant method in a model-layer provider can return an existing component state:

```java
@Override public List<BlockEntityModelLayers.Layer> modelLayers() {
    return List.of(new BlockEntityModelLayers.Layer(componentState, componentOffset));
}
```

`componentState` is the contained block state and `componentOffset` its model-local offset. `partialModelLayers` describes a namespaced partial model/facing instead. Item layers also carry orientation/scale, and light layers describe small indicator faces without adding block-state variants.

`client.render.BlockEntityModelLayerRenderer` draws these layers. `EmbeddedBlockRenderer` draws embedded content using its own state/offset. `ModelParts.request/render` loads/draws independent baked parts. `EmissiveModelParts` separates selected tint groups so their indicator colours can change independently from chunk geometry.

Register an existing item's custom renderer while retaining its baked geometry:

```java
CustomItemModels.register(modBus, modelId, itemSupplier, rendererSupplier);
```

All arguments belong to your existing client registration. `original(modelId)` retrieves the original baked model for the renderer's base pass. Keep client renderer classes out of common initialization.

| Visual API | Use |
| --- | --- |
| [GuiBlockPreview](#api-guiblockpreview), [GuiImagePreview](#api-guiimagepreview), [ItemFluidPreview](#api-itemfluidpreview) | Fit a block/state, loaded/resource image, or contained fluid into a GUI preview. |
| [GuiTextureRegion](#api-guitextureregion), [GuiNineSlice](#api-guinineslice), [GuiLineRenderer](#api-guilinerenderer), [GuiShapeRenderer](#api-guishaperenderer), [GuiTextShadows](#api-guitextshadows) | Shared GUI textures, analytic shapes, lines, and readable text. |
| [GuiPoseScissor](#api-guiposescissor), [GuiFramebufferScissor](#api-guiframebufferscissor), [ScreenLineClipper](#api-screenlineclipper) | Clip in the current pose/framebuffer or line coordinate system. |
| [PanelRenderPose](#api-panelrenderpose), [TexturedQuadWriter](#api-texturedquadwriter) | Place a physical panel and write its textured geometry. |
| [client.model.ConnectedSurfaceAtlas](#api-connectedsurfaceatlas), [ConnectedSurfaceModel](#api-connectedsurfacemodel), [AnchoredLinkModel](#api-anchoredlinkmodel) | Library-owned surface/link model layout. |
| [HeadwearRenderSource](#api-headwearrendersource), [AccessoryHeadwearRenderer](#api-accessoryheadwearrenderer), [ProfileHeadItemRenderer](#api-profileheaditemrenderer), [HeadOffsetArmorModel](#api-headoffsetarmormodel) | Host-supplied worn/profile-head presentation. |
| [profile.PlayerSkinLookup](#api-playerskinlookup), [PlayerSkinCache](#api-playerskincache), [PlayerSkinLayers](#api-playerskinlayers) | Resolve player skin data and its render layers. |
| [item.ProfileHeadItem](#api-profileheaditem), [BundledSupporterHeadStack](#api-bundledsupporterheadstack), [ItemModelOffset](#api-itemmodeloffset), [ItemFoilRenderScope](#api-itemfoilrenderscope) | Item-level profile appearance, transforms, and scoped foil rendering. |

<a id="api-guiblockpreview"></a>
<details>
<summary>GuiBlockPreview — usage and parameters</summary>

The registered state supplies the preview model; coordinates/size are GUI pixels. This does not construct or register a live block entity.

```java
GuiBlockPreview.render(graphics, blockState, x, y, 32);
```

Calls and parameter types (`client.render`):

```text
static void render(GuiGraphics graphics, BlockState state, int x, int y, int size)
```

[Source: GuiBlockPreview.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiBlockPreview.java)

</details>

<a id="api-guiimagepreview"></a>
<details>
<summary>GuiImagePreview — usage and parameters</summary>

Retain `images` as a `GuiImagePreview`. The texture ID names a loaded/resource image and the bounds fit it without stretching. Handle false as unavailable; `clear` discards the owner’s cached image state.

```java
boolean drawn = images.draw(graphics, textureId, x, y, width, height);
```

Calls and parameter types (`client.render`):

```text
boolean draw(GuiGraphics graphics, ResourceLocation texture, int x, int y, int width, int height)
void clear()
```

[Source: GuiImagePreview.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiImagePreview.java)

</details>

<a id="api-itemfluidpreview"></a>
<details>
<summary>ItemFluidPreview — usage and parameters</summary>

Create `ItemFluidPreview<K>(texture, fluidBounds, fillFraction)` once. The stable owner retains motion, palette is `DensityColorPalette`, and time is consistent animation time. Render on the client with the current item display context and packed light/overlay.

```java
preview.render(owner, displayContext, model, palette, false, time,
        poses, buffers, itemRenderer, light, overlay);
```

Calls and parameter types (`client.render`):

```text
ItemFluidPreview(ResourceLocation texture, AABB bounds, float fill)
@SubscribeEvent(priority = EventPriority.HIGHEST) public static void beginFrame(RenderFrameEvent.Pre evt)
void render(K owner, ItemDisplayContext ctx, BakedModel model, DensityColorPalette palette, boolean emissive, double time, PoseStack pose, MultiBufferSource buffers, PartialItemModelRenderer renderer, int light, int overlay)
void render(K owner, ItemDisplayContext ctx, BakedModel model, WeightedColorGradient colors, boolean emissive, double time, PoseStack pose, MultiBufferSource buffers, PartialItemModelRenderer renderer, int light, int overlay)
```

[Source: ItemFluidPreview.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ItemFluidPreview.java)

</details>

<a id="api-guitextureregion"></a>
<details>
<summary>GuiTextureRegion — usage and parameters</summary>

The constructor takes full texture dimensions, source U/V, and source width/height in pixels. The draw dimensions are independent GUI pixels; this example enlarges a 16-pixel icon to 32.

```java
var icon = new GuiTextureRegion(texture, 256, 256, 0, 0, 16, 16);
icon.draw(graphics, x, y, 32, 32);
```

Calls and parameter types (`client.render`):

```text
record GuiTextureRegion(ResourceLocation texture, int textureWidth, int textureHeight, int u, int v, int width, int height)
void draw(GuiGraphics graphics, int x, int y)
void draw(GuiGraphics graphics, int x, int y, int drawWidth, int drawHeight)
void drawRecolored(GuiGraphics graphics, int x, int y, int drawWidth, int drawHeight, int rgb, int sourceRgb)
void drawFitted(GuiGraphics graphics, int x, int y, int drawWidth, int drawHeight)
void drawHorizontallyTiled(GuiGraphics graphics, int x, int y, int drawWidth, int drawHeight, int leftWidth, int rightWidth)
void drawTiled(GuiGraphics graphics, int x, int y, int drawWidth, int drawHeight, int tileWidth, int tileHeight)
```

[Source: GuiTextureRegion.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiTextureRegion.java)

</details>

<a id="api-guinineslice"></a>
<details>
<summary>GuiNineSlice — usage and parameters</summary>

The four borders divide a GuiTextureRegion into corner/edge/centre regions. The returned GuiNineSlice preserves those edges while drawing a resized GUI panel; `centerBounds` identifies its inner content area.

```java
var panel = PaintedGuiStyle.slice(region, 4, 4, 4, 4);
panel.draw(graphics, x, y, 200, 100);
```

Calls and parameter types (`client.render`):

```text
record GuiNineSlice(GuiTextureRegion topLeft, GuiTextureRegion top, GuiTextureRegion topRight, GuiTextureRegion left, GuiTextureRegion center, GuiTextureRegion right, GuiTextureRegion bottomLeft, GuiTextureRegion bottom, GuiTextureRegion bottomRight)
void draw(GuiGraphics graphics, int x, int y, int width, int height)
Area centerBounds(int x, int y, int width, int height)
void draw(GuiGraphics graphics, int x, int y, int width, int height, double borderScale)
void paint(Painter painter, int x, int y, int width, int height, double borderScale)
record Area(int x, int y, int width, int height)
Painter.void draw(GuiTextureRegion region, int x, int y, int width, int height)
```

[Source: GuiNineSlice.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiNineSlice.java)

</details>

<a id="api-guilinerenderer"></a>
<details>
<summary>GuiLineRenderer — usage and parameters</summary>

Endpoints are GUI coordinates. Use `drawClipped` with explicit left/top/right/bottom when a viewport owns the clip. The renderer emits line geometry without a rectangle per pixel.

```java
GuiLineRenderer.draw(graphics, x1, y1, x2, y2, 0xFF50A0FF);
```

Calls and parameter types (`client.render`):

```text
static void add(VertexConsumer vertices, Matrix4f pose, double x1, double y1, double x2, double y2, double width, int color)
static void drawClipped(GuiGraphics graphics, int x1, int y1, int x2, int y2, int left, int top, int right, int bottom, int color)
static void draw(GuiGraphics graphics, int x1, int y1, int x2, int y2, int color)
```

[Source: GuiLineRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiLineRenderer.java)

</details>

<a id="api-guishaperenderer"></a>
<details>
<summary>GuiShapeRenderer — usage and parameters</summary>

Bounds/radius are GUI units and colour is ARGB. Use `withRasterScale` when rendering inside an independently scaled raster so its antialiasing follows the real pixel scale.

```java
GuiShapeRenderer.roundedRect(graphics, x, y, 120, 20, 4, 0xFF203040);
```

Calls and parameter types (`client.render`):

```text
static void registerShader(RegisterShadersEvent evt) throws IOException
static void withRasterScale(double x, double y, Runnable draw)
static void roundedRect(GuiGraphics graphics, double x, double y, double width, double height, double radius, int color)
static void topRoundedRect(GuiGraphics graphics, double x, double y, double width, double height, double radius, int color)
static void circle(GuiGraphics graphics, double x, double y, double radius, int color)
static void diamond(GuiGraphics graphics, double x, double y, double radius, int color)
static void roundedShadow(GuiGraphics graphics, double x, double y, double width, double height, double radius, double blur, int color)
```

[Source: GuiShapeRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiShapeRenderer.java)

</details>

<a id="api-guitextshadows"></a>
<details>
<summary>GuiTextShadows — usage and parameters</summary>

`drawLabels` is the synchronous GUI drawing pass. The helper chooses shadow treatment from text brightness within that scope. `manage(screen)` or `registerScreens(owner, packageName)` identifies participating screens; do not register another mod’s package indiscriminately.

```java
GuiTextShadows.withPolicy(drawLabels);
```

Calls and parameter types (`client.render`):

```text
static synchronized void registerScreens(ResourceLocation owner, String packageName)
static synchronized boolean isManagedScreen(Screen screen)
static synchronized <T extends Screen> T manage(T screen)
static void withPolicy(Runnable draw)
static boolean isActive(Screen screen)
static boolean shouldShadow(int color)
```

[Source: GuiTextShadows.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiTextShadows.java)

</details>

<a id="api-guiposescissor"></a>
<details>
<summary>GuiPoseScissor — usage and parameters</summary>

Bounds use the current local canvas and are transformed to screen coordinates. The closeable scope restores the parent clip even on failure. Draw and hit-test within the same visible rectangle.

```java
try (var clip = GuiPoseScissor.push(graphics, left, top, right, bottom)) {
    drawContent.run();
}
```

Calls and parameter types (`client.render`):

```text
static GuiPoseScissor push(GuiGraphics graphics, int left, int top, int right, int bottom)
static ScreenRectangle bounds(Matrix4f pose, int left, int top, int right, int bottom)
void close()
```

[Source: GuiPoseScissor.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiPoseScissor.java)

</details>

<a id="api-guiframebufferscissor"></a>
<details>
<summary>GuiFramebufferScissor — usage and parameters</summary>

The first bounds are logical GUI coordinates; the two size pairs describe logical canvas and offscreen framebuffer pixels. Disable after this draw so later passes do not inherit the clip.

```java
GuiFramebufferScissor.enable(graphics, left, top, right, bottom,
        guiWidth, guiHeight, textureWidth, textureHeight);
try { drawContent.run(); } finally { GuiFramebufferScissor.disable(graphics); }
```

Calls and parameter types (`client.render`):

```text
static Bounds bounds(int left, int top, int right, int bottom, int guiWidth, int guiHeight, int framebufferWidth, int framebufferHeight)
static void enable(GuiGraphics graphics, int left, int top, int right, int bottom, int guiWidth, int guiHeight, int framebufferWidth, int framebufferHeight)
static void disable(GuiGraphics graphics)
record Bounds(int x, int y, int width, int height)
```

[Source: GuiFramebufferScissor.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GuiFramebufferScissor.java)

</details>

<a id="api-screenlineclipper"></a>
<details>
<summary>ScreenLineClipper — usage and parameters</summary>

Endpoints may be outside the pixel viewport. Null means no visible intersection; the returned segment retains the visible part, including a line leading toward an offscreen endpoint.

```java
var clipped = ScreenLineClipper.clip(x1, y1, x2, y2, left, top, right, bottom);
if (clipped != null) drawSegment.accept(clipped);
```

Calls and parameter types (`client.render`):

```text
static @Nullable Segment clip(double x1, double y1, double x2, double y2, int left, int top, int right, int bottom)
record Segment(double x1, double y1, double x2, double y2)
```

[Source: ScreenLineClipper.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ScreenLineClipper.java)

</details>

<a id="api-panelrenderpose"></a>
<details>
<summary>PanelRenderPose — usage and parameters</summary>

Origin is the physical BlockPos, center is its panel position, facing chooses the horizontal attachment face, and offset separates it from backing geometry. Keep push/pop exception-safe in the actual renderer.

```java
poses.pushPose();
PanelRenderPose.apply(poses, origin, center, facing, offset);
drawPanel.run();
poses.popPose();
```

Calls and parameter types (`client.render`):

```text
static void apply(PoseStack poses, BlockPos origin, Vec3 center, Direction facing, double offset)
```

[Source: PanelRenderPose.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/PanelRenderPose.java)

</details>

<a id="api-texturedquadwriter"></a>
<details>
<summary>TexturedQuadWriter — usage and parameters</summary>

Corners are Vec3 values in the supplied pose frame. UV bounds are normalized; light values/overlay use Minecraft packed render values. The VertexConsumer must use the intended textured render type.

```java
TexturedQuadWriter.drawDoubleSided(poses.last(), vertices, a, b, c, d,
        0, 1, 0, 1, lightFrom, lightTo, overlay);
```

Calls and parameter types (`client.render`):

```text
static void drawDoubleSided(PoseStack.Pose pose, VertexConsumer consumer, Vec3 a, Vec3 b, Vec3 c, Vec3 d, float minU, float maxU, float minV, float maxV, int lightFrom, int lightTo, int overlay)
```

[Source: TexturedQuadWriter.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/TexturedQuadWriter.java)

</details>

<a id="api-connectedsurfaceatlas"></a>
<details>
<summary>ConnectedSurfaceAtlas — usage and parameters</summary>

IDs select the original sprite and connected atlas. The pattern chooses its tile layout. Supply the behaviour to ConnectedSurfaceModel; custom patch providers map explicit face/atlas regions when the standard pattern is insufficient.

```java
var atlas = new ConnectedSurfaceAtlas(sourceSprite, connectedSprite,
        ConnectedSurfaceAtlas.Pattern.HORIZONTAL);
```

Calls and parameter types (`client.model`):

```text
ConnectedSurfaceAtlas(ResourceLocation source, ResourceLocation target, Pattern pattern)
ConnectedSurfaceAtlas(ResourceLocation source, ResourceLocation target, Pattern pattern, @Nullable PatchProvider patches)
boolean matches(BakedQuad quad)
List<BakedQuad> map(BlockState state, BakedQuad quad, int mask, int touching)
static int omni(boolean u, boolean d, boolean l, boolean r, boolean tl, boolean tr, boolean bl, boolean br)
Pattern: OMNIDIRECTIONAL, HORIZONTAL, PERIMETER
PatchProvider.List<Patch> patches(BlockState state, Direction face, int connections)
record Patch(Region face, Region atlas, @Nullable ResourceLocation sprite)
record Region(float minU, float minV, float maxU, float maxV)
```

[Source: ConnectedSurfaceAtlas.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/model/ConnectedSurfaceAtlas.java)

</details>

<a id="api-connectedsurfacemodel"></a>
<details>
<summary>ConnectedSurfaceModel — usage and parameters</summary>

Wrap the baked model during your model-baking integration. `atlas` is the configured ConnectedSurfaceAtlas; the wrapper samples neighbour ModelData and maps matching faces. Keep the original model as its base.

```java
BakedModel connected = new ConnectedSurfaceModel(original, atlas);
```

Calls and parameter types (`client.model`):

```text
ConnectedSurfaceModel(BakedModel model, ConnectedSurfaceAtlas... behaviours)
ModelData getModelData(BlockAndTintGetter reader, BlockPos pos, BlockState state, ModelData data)
List<BakedQuad> getQuads(@Nullable BlockState state, @Nullable Direction side, RandomSource rand, ModelData data, @Nullable RenderType renderType)
```

[Source: ConnectedSurfaceModel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/model/ConnectedSurfaceModel.java)

</details>

<a id="api-anchoredlinkmodel"></a>
<details>
<summary>AnchoredLinkModel — usage and parameters</summary>

Wrap the original baked link model during client baking. The wrapper supplies its anchored model-data/quad behaviour; normal block/model registration remains in your mod.

```java
BakedModel linked = new AnchoredLinkModel(original);
```

Calls and parameter types (`client.model`):

```text
AnchoredLinkModel(BakedModel original)
ModelData getModelData(BlockAndTintGetter level, BlockPos pos, BlockState state, ModelData data)
List<BakedQuad> getQuads(BlockState state, Direction side, RandomSource random, ModelData data, RenderType layer)
```

[Source: AnchoredLinkModel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/model/AnchoredLinkModel.java)

</details>

<a id="api-headwearrendersource"></a>
<details>
<summary>HeadwearRenderSource — usage and parameters</summary>

Pass the entity currently being rendered. A supporting entity implements `headwearSource` to point to the intended live wearer; use the resolved source consistently when selecting accessory appearance.

```java
LivingEntity source = HeadwearRenderSource.resolve(renderedEntity);
```

Calls and parameter types (`client.render`):

```text
public interface HeadwearRenderSource
LivingEntity headwearSource()
static LivingEntity resolve(LivingEntity rendered)
```

[Source: HeadwearRenderSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HeadwearRenderSource.java)

</details>

<a id="api-accessoryheadwearrenderer"></a>
<details>
<summary>AccessoryHeadwearRenderer — usage and parameters</summary>

The texture identifies armor artwork and the function supplies its per-item head offset. Render with the actual wearer and parent entity model. The `hat` factory instead accepts a partial-model supplier for that optional model path.

```java
var headwear = AccessoryHeadwearRenderer.armor(texture, stack -> offsetPixels);
headwear.render(stack, wearer, parentModel, poses, buffers, light);
```

Calls and parameter types (`client.render`):

```text
static AccessoryHeadwearRenderer armor(ResourceLocation texture, ToDoubleFunction<ItemStack> offset)
static AccessoryHeadwearRenderer hat(Supplier<PartialModel> model, ToDoubleFunction<ItemStack> offset)
void render(ItemStack stack, LivingEntity wearer, EntityModel<?> parent, PoseStack poses, MultiBufferSource buffers, int light)
static void renderHat(PartialModel hat, LivingEntity wearer, HumanoidModel<?> model, PoseStack poses, MultiBufferSource buffers, int light, float height)
static void transformHat(HumanoidModel<?> model, PoseStack poses, boolean armor, float height)
```

[Source: AccessoryHeadwearRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/AccessoryHeadwearRenderer.java)

</details>

<a id="api-profileheaditemrenderer"></a>
<details>
<summary>ProfileHeadItemRenderer — usage and parameters</summary>

Return/use these extensions from your existing item client registration. The renderer reads the stack’s profile/texture presentation; it does not modify server ownership or start a profile lookup every frame.

```java
IClientItemExtensions extensions = ProfileHeadItemRenderer.extensions();
```

Calls and parameter types (`client.render`):

```text
ProfileHeadItemRenderer()
static IClientItemExtensions extensions()
void renderByItem(ItemStack stack, ItemDisplayContext ctx, PoseStack pose, MultiBufferSource buf, int light, int overlay)
```

[Source: ProfileHeadItemRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ProfileHeadItemRenderer.java)

</details>

<a id="api-headoffsetarmormodel"></a>
<details>
<summary>HeadOffsetArmorModel — usage and parameters</summary>

The float offset is in model pixels. Reuse the wrapper with the supported humanoid model and current pose/light/overlay rather than changing that shared base model’s saved transform.

```java
var shifted = new HeadOffsetArmorModel(humanoidModel, 2);
shifted.renderToBuffer(poses, vertices, light, overlay, color);
```

Calls and parameter types (`client.render`):

```text
HeadOffsetArmorModel(HumanoidModel<?> model, float offsetPixels)
void renderToBuffer(PoseStack poseStack, VertexConsumer buffer, int light, int overlay, int color)
```

[Source: HeadOffsetArmorModel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HeadOffsetArmorModel.java)

</details>

<a id="api-playerskinlookup"></a>
<details>
<summary>PlayerSkinLookup — usage and parameters</summary>

The UUID identifies an authenticated profile; the result is a CompletableFuture<LookupResult>. Handle unavailable/failed lookup and dispatch accepted state changes to the owner thread. `lookup(name)` first normalizes a supplied player name.

```java
var pending = PlayerSkinLookup.lookupUuid(playerId);
```

Calls and parameter types (`profile`):

```text
static CompletableFuture<LookupResult> lookup(String playerName)
static CompletableFuture<LookupResult> lookupUuid(UUID id)
static String normalizePlayerName(String playerName)
static LookupResult fromProfile(GameProfile profile)
record LookupResult(boolean found, String playerName, String skinUrl, boolean slim, Status status, String message, GameProfile profile)
Status: RESOLVED, PLAYER_DOES_NOT_EXIST, UNAVAILABLE
```

[Source: PlayerSkinLookup.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/profile/PlayerSkinLookup.java)

</details>

<a id="api-playerskincache"></a>
<details>
<summary>PlayerSkinCache — usage and parameters</summary>

Retain a PlayerSkinCache with the visual owner. UUID chooses the profile and fallback supplies appearance until available. `clear()` releases retained lookup/render state when the owner changes.

```java
var skin = skins.skin(playerId, fallbackSkin);
```

Calls and parameter types (`client.render`):

```text
PlayerSkinCache()
PlayerSkin skin(UUID id, PlayerSkin fallback)
void clear()
```

[Source: PlayerSkinCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/PlayerSkinCache.java)

</details>

<a id="api-playerskinlayers"></a>
<details>
<summary>PlayerSkinLayers — usage and parameters</summary>

Use the same player model/texture and a draw callback accepting each VertexConsumer. The helper preserves the relevant base/skin layer presentation; the callback draws geometry using the current entity pose.

```java
PlayerSkinLayers.render(playerModel, texture, baseVertices, buffers, drawModel);
```

Calls and parameter types (`client.render`):

```text
static RenderType baseRenderType(ResourceLocation texture)
static void render(PlayerModel<?> model, ResourceLocation texture, VertexConsumer baseBuffer, MultiBufferSource buffers, Consumer<VertexConsumer> draw)
```

[Source: PlayerSkinLayers.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/PlayerSkinLayers.java)

</details>

<a id="api-profileheaditem"></a>
<details>
<summary>ProfileHeadItem — usage and parameters</summary>

`item` is your existing ProfileHeadItem subclass, stack is its real item, and resolvedProfile is PlayerSkinLookup.LookupResult. Apply through a validated server edit and save the stack. The base constructor takes Item.Properties and your player-name tag key.

```java
item.setProfile(stack, resolvedProfile);
String name = item.playerName(stack);
```

Calls and parameter types (`item`):

```text
ProfileHeadItem(Properties props, String nameTag)
String playerName(ItemStack stack)
@Nullable PlayerSkinLookup.LookupResult skin(ItemStack stack)
void setProfile(ItemStack stack, PlayerSkinLookup.LookupResult res)
ItemStack headStack(ItemStack stack)
Component getName(ItemStack stack)
void inventoryTick(ItemStack stack, Level level, Entity entity, int slot, boolean selected)
InteractionResult useOn(UseOnContext ctx)
InteractionResult useProfileOn(UseOnContext ctx, PlayerSkinLookup.LookupResult skin)
void onProfileUnavailable(UseOnContext ctx, PlayerSkinLookup.Status status)
```

[Source: ProfileHeadItem.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/item/ProfileHeadItem.java)

</details>

<a id="api-bundledsupporterheadstack"></a>
<details>
<summary>BundledSupporterHeadStack — usage and parameters</summary>

Use a packaged texture ID and display name. `setTexture` updates that appearance on an existing supported stack; it is separate from a player-account skin lookup.

```java
ItemStack head = BundledSupporterHeadStack.create(texture, Component.literal("Creator"));
```

Calls and parameter types (`item`):

```text
static ItemStack create(ResourceLocation texture, Component displayName)
static void setTexture(ItemStack stack, ResourceLocation texture)
static @Nullable ResourceLocation texture(@Nullable ItemStack stack)
static @Nullable String creatorModId(@Nullable ItemStack stack)
```

[Source: BundledSupporterHeadStack.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/item/BundledSupporterHeadStack.java)

</details>

<a id="api-itemmodeloffset"></a>
<details>
<summary>ItemModelOffset — usage and parameters</summary>

The key identifies item-owned data, min/max bound steps, and float scales pixels per step. Save/sync the real stack after a change; readSteps provides the same bounded setting for rendering.

```java
var offset = new ItemModelOffset("HeadOffset", -8, 8, 0.5F);
boolean changed = offset.adjustSteps(stack, 1);
```

Calls and parameter types (`item`):

```text
ItemModelOffset(String key, int minSteps, int maxSteps, float pixelsPerStep)
int readSteps(ItemStack stack)
boolean writeSteps(ItemStack stack, int steps)
boolean adjustSteps(ItemStack stack, int delta)
float offsetPixels(ItemStack stack)
```

[Source: ItemModelOffset.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/item/ItemModelOffset.java)

</details>

<a id="api-itemfoilrenderscope"></a>
<details>
<summary>ItemFoilRenderScope — usage and parameters</summary>

The Item selects the scoped override and the Runnable draws synchronously. The scope restores foil policy after drawing; do not retain it across another frame or use it as a saved item property.

```java
ItemFoilRenderScope.withoutFoil(item, drawBaseModel);
```

Calls and parameter types (`item`):

```text
static @Nullable Boolean overrideFor(Item item)
static void withoutFoil(Item item, Runnable render)
```

[Source: ItemFoilRenderScope.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/item/ItemFoilRenderScope.java)

</details>

`BlockTelemetryOverlays.register(id, priority, provider)` adds look-at text for supported block entities. Return no lines outside your target family. `BlockHoverOverlay` supplies the selected source and `interaction.BlockHoverDetails/BlockHoverTargets` shares the common hover contract. `NameplateVisibility` and `NameplateVisibilityEvents` control library nameplate visibility; they are separate from a device's actual identity or access rules.

## Colour Effects, Particles, and Exhaust

`color.ColorEffectTarget` is the extension contract for a block which accepts the library's colour presets. `ColorEffectState` retains an optional preset independently of its native machine settings. `ColorEffectContext` and `ColorEffectParticles` carry it into an effect's rendering path.

Create a bounded gradient preset:

```java
var preset = ColorEffectPreset.fromColors(List.of(0x40A0FF, 0xFFFFFF), false);
target.applyColorEffect(preset);
```

`target` is your supported [ColorEffectTarget](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/ColorEffectTarget.java); apply a real saved change through its normal server setter. `Mode` distinguishes default, solid, gradient, and cycle. `sample` evaluates animation with explicit time/progress/age, and `write/read` preserves the saved preset.

| Colour API | Use |
| --- | --- |
| [ColorGradient](#api-colorgradient), [WeightedColorGradient](#api-weightedcolorgradient), [ColorRamp](#api-colorramp), [ColorStopEditor](#api-colorstopeditor) | Fixed/weighted stops, ARGB ramps, and stop editing. |
| [ColorOpacity](#api-coloropacity), [ColorPaint](#api-colorpaint) | Compose opacity, gradients, mixing, and style shading before sampling geometry. |
| [DensityColorPalette](#api-densitycolorpalette), [OpaqueColorAverage](#api-opaquecoloraverage), [TextureColorAverage](#api-texturecoloraverage) | Derive density/texture colour representations using the intended opacity rule. |
| [DyeColorRecipe](#api-dyecolorrecipe), [inventory.PaletteDyeStorage](#api-palettedyestorage) | Shared dye/paint recipe and stored palette behaviour. |
| [client.render.ColorEffectSurfaceRenderer](#api-coloreffectsurfacerenderer) | Draw a preset on an already-positioned rectangular surface. |

<a id="api-colorgradient"></a>
<details>
<summary>ColorGradient — usage and parameters</summary>

Constructor colours are RGB stops and sample progress is normalized 0–1. The overload accepts explicit middle/end progress for a non-uniform transition.

```java
var gradient = new ColorGradient(0x2040FF, 0x40FF80, 0xFFFF20);
int rgb = gradient.sample(0.5F);
```

Calls and parameter types (`color`):

```text
record ColorGradient(int startColor, int middleColor, int endColor)
int sample(float progress)
int sample(float progress, float middleProgress, float endProgress)
static int blend(int from, int to, float ratio)
static int rgb(float red, float green, float blue)
```

[Source: ColorGradient.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/ColorGradient.java)

</details>

<a id="api-weightedcolorgradient"></a>
<details>
<summary>WeightedColorGradient — usage and parameters</summary>

Each amount is that colour’s relative share; progress is normalized. `bands()` exposes the same ordered weighted spans for geometry instead of sampling each colour as an equal-width layer.

```java
var gradient = new WeightedColorGradient(List.of(
        new WeightedColorGradient.Color(0xFF0000, 3),
        new WeightedColorGradient.Color(0x0000FF, 1)));
int rgb = gradient.sample(progress);
```

Calls and parameter types (`color`):

```text
record WeightedColorGradient(List<Color> colors)
List<Band> bands()
int sample(double progress)
record Color(int color, int amount)
record Band(double start, double end, int color)
```

[Source: WeightedColorGradient.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/WeightedColorGradient.java)

</details>

<a id="api-colorramp"></a>
<details>
<summary>ColorRamp — usage and parameters</summary>

Stops include alpha and progress is 0–1. Unlike an RGB-only gradient, sampling interpolates all four channels. Retain the immutable ramp with the authored appearance.

```java
var ramp = new ColorRamp(List.of(0xFF2040FF, 0x8040FF80));
int argb = ramp.sample(progress);
```

Calls and parameter types (`color`):

```text
record ColorRamp(List<Integer> colors)
int sample(double position)
```

[Source: ColorRamp.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/ColorRamp.java)

</details>

<a id="api-colorstopeditor"></a>
<details>
<summary>ColorStopEditor — usage and parameters</summary>

The retained editor manages a bounded ColorEffectPreset and selected stop. Use its editing methods below for position/colour operations, then send the resulting preset through the host’s normal save action.

```java
var stops = new ColorStopEditor(currentPreset);
stops.select(0);
ColorEffectPreset edited = stops.preset();
```

Calls and parameter types (`color`):

```text
ColorStopEditor(ColorEffectPreset preset)
ColorEffectPreset preset()
int selected()
void select(int index)
void mode(ColorEffectPreset.Mode mode)
void animated(boolean value)
void additive(boolean value)
void reset()
void color(int rgb)
boolean add()
boolean remove()
boolean add(float position)
boolean move(float position)
```

[Source: ColorStopEditor.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/ColorStopEditor.java)

</details>

<a id="api-coloropacity"></a>
<details>
<summary>ColorOpacity — usage and parameters</summary>

Opacity is normalized 0–1. The helpers compose/read the alpha channel while preserving the intended RGB value; do not pass a 0–255 byte as the fraction.

```java
int argb = ColorOpacity.withOpacity(rgb, 0.5F);
float opacity = ColorOpacity.opacity(argb);
```

Calls and parameter types (`color`):

```text
static float opacity(int color)
static int withOpacity(int color, float opacity)
```

[Source: ColorOpacity.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/ColorOpacity.java)

</details>

<a id="api-colorpaint"></a>
<details>
<summary>ColorPaint — usage and parameters</summary>

The width is the painted domain in canvas units, and x uses that same domain. `solid`, `mix`, and `alpha` compose paints before geometry samples them.

```java
ColorPaint paint = ColorPaint.gradient(ramp, 100);
int argb = paint.sample(x);
```

Calls and parameter types (`color`):

```text
@FunctionalInterface public interface ColorPaint
int sample(double x)
static ColorPaint solid(int color)
static ColorPaint gradient(ColorRamp ramp, double width)
static ColorPaint mix(ColorPaint first, ColorPaint last, double amount)
static ColorPaint alpha(ColorPaint paint, double amount)
static int saturate(int color, double factor)
record Solid(int color) implements ColorPaint
```

[Source: ColorPaint.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/ColorPaint.java)

</details>

<a id="api-densitycolorpalette"></a>
<details>
<summary>DensityColorPalette — usage and parameters</summary>

Layers carry RGB, stored amount, and relative density. The palette orders dense material below light material and supplies gradient/mobility/mixing data for the fluid visual.

```java
var palette = new DensityColorPalette(List.of(
        new DensityColorPalette.Layer(0x2040FF, 1000, 1.2F),
        new DensityColorPalette.Layer(0xFF8020, 500, 0.8F)));
```

Calls and parameter types (`color`):

```text
record DensityColorPalette(List<Layer> layers)
WeightedColorGradient gradient()
float mobility(int color)
int mixedColor(int color)
record Layer(int color, int amount, float density)
```

[Source: DensityColorPalette.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/DensityColorPalette.java)

</details>

<a id="api-opaquecoloraverage"></a>
<details>
<summary>OpaqueColorAverage — usage and parameters</summary>

Supply the number of pixels and their ARGB lookup. This computes the intended opaque RGB representation; choose TextureColorAverage when retaining transparency is part of the result.

```java
int rgb = OpaqueColorAverage.rgb(pixelCount, index -> pixels[index]);
```

Calls and parameter types (`color`):

```text
static int rgb(int count, IntUnaryOperator pixels)
```

[Source: OpaqueColorAverage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/OpaqueColorAverage.java)

</details>

<a id="api-texturecoloraverage"></a>
<details>
<summary>TextureColorAverage — usage and parameters</summary>

Pixels/background are ARGB. The first operation retains the texture’s alpha treatment; `over` composites the result against an explicit background rather than silently dropping transparency.

```java
int argb = TextureColorAverage.argb(pixelCount, index -> pixels[index]);
int composed = TextureColorAverage.over(argb, background);
```

Calls and parameter types (`color`):

```text
static int argb(int count, IntUnaryOperator pixels)
static int over(int foreground, int background)
```

[Source: TextureColorAverage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/TextureColorAverage.java)

</details>

<a id="api-dyecolorrecipe"></a>
<details>
<summary>DyeColorRecipe — usage and parameters</summary>

Costs correspond to the shared dye-slot order. Validate/pay both through the physical palette before applying a preset. This computes requirements; it does not itself remove items.

```java
int[] cost = DyeColorRecipe.additional(currentPreset, requestedPreset);
int glow = DyeColorRecipe.additionalGlowInkSacs(currentPreset, requestedPreset);
```

Calls and parameter types (`color`):

```text
@Nullable public static DyeColor colorOf(ItemStack stack)
static int[] recipe(ColorEffectPreset preset)
static int[] additional(ColorEffectPreset current, ColorEffectPreset next)
static int additionalGlowInkSacs(ColorEffectPreset current, ColorEffectPreset next)
```

[Source: DyeColorRecipe.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/color/DyeColorRecipe.java)

</details>

<a id="api-palettedyestorage"></a>
<details>
<summary>PaletteDyeStorage — usage and parameters</summary>

Retain this owner’s physical dye counts. Cost array follows the library dye order; the integer is glow-ink demand. Apply the visual edit only after payment succeeds and persist the updated tag.

```java
boolean paid = dyes.pay(dyeCost, glowInkCost);
CompoundTag saved = dyes.write();
```

Calls and parameter types (`inventory`):

```text
int count(int color)
WeightedColorGradient gradient()
DensityColorPalette densityPalette()
boolean loaded()
static Item slotItem(int slot)
ItemStack insert(int color, ItemStack offered)
ItemStack extract(int color, int maximum)
boolean canPay(int[] cost)
boolean pay(int[] cost)
boolean canPay(int[] cost, int glowCost)
static boolean canPay(int[] cost, int glowCost, IntUnaryOperator available)
boolean pay(int[] cost, int glowCost)
void read(CompoundTag tag)
CompoundTag write()
public static final int CAPACITY
public static final int GLOW_SLOT
public static final int SLOTS
```

[Source: PaletteDyeStorage.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/inventory/PaletteDyeStorage.java)

</details>

<a id="api-coloreffectsurfacerenderer"></a>
<details>
<summary>ColorEffectSurfaceRenderer — usage and parameters</summary>

The pose already positions the surface. Width/height use that local render frame, preset is immutable appearance, and time drives its animation. This draws a surface without changing the world block.

```java
ColorEffectSurfaceRenderer.render(poses, buffers, preset, time, 2, 1);
```

Calls and parameter types (`client.render`):

```text
static void render(PoseStack pose, MultiBufferSource buffers, ColorEffectPreset preset, double time, float width, float height)
```

[Source: ColorEffectSurfaceRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ColorEffectSurfaceRenderer.java)

</details>

`MetaballPlumeRenderer` supplies the public exhaust emitter API. For a loaded client emitter:

```java
MetaballPlumeRenderer.submitWorld(owner, level, nozzle, direction,
        power, reach, radius, gradient, opacity, true,
        MetaballPlumeRenderer.Profile.ION, blocked);
```

`owner` is a stable identity for this nozzle. The position/direction are world-space, `gradient` maps progress to colour, and `blocked` checks the host's supported clipping rule. Submit while the emitter is live, `stopEmitter(owner)` when it stops producing, and `removeEmitter(owner)` when its owner disappears. Released exhaust retains its emission history instead of following later nozzle movement.

`WorldPlumeTrail` exposes that retained history for a custom presentation, including a `Clipper` returning the actual segment endpoint. `WorldPlumeMesh` and `PlumeVolumeMerger` build/merge compatible detached volume geometry; the shared renderer normally handles those details for you.

`SoftBillboardParticle` supplies a particle base with depth fading, optional stretch/hotspot layers, and emissive hooks. `TumblingSpriteParticle.Provider` supplies small sprite debris. `ClientParticleBudget` limits active/spawn counts, `ClientParticleRange` uses effective view distance, and `ClientParticleScreenCoverage` measures projected trail width. Release a budget acquisition when its particle is removed.

## Holograms, Terrain, and Plots

Use `HologramPlaneDrag` for plane editing and `HologramSnapGrid` for a matching authored grid. Picking, preview, and drawing must use the same saved plane and canvas dimensions.

`HologramRendererProvider` lets an existing block-entity renderer supply a retained hologram presentation. `RetainedHologramRenderer` owns that cached presentation, while `HologramRenderScope` scopes the special render pass. Rebuild on relevant source/resource changes and close retained render resources when removed.

The `hologram` values describe data rather than another mod's renderer: `HologramRegion` is a square of chunks, `HologramChunk`/`HologramEntity` are detached observations, `HologramSlice` selects surface/cutaway, and `HologramResolution` chooses detail from projected block size. `SurfaceHologramCache` bounds terrain sampling work; an empty result means it is not ready/available yet. `WorldSurveyProvider` exposes the same detached survey to graphs and scripts.

`plot.PlotPointTimeline` retains named full-resolution series. Add a sample on the producing server tick:

```java
timeline.add("Temperature", temperature, 0xFF9050, gameTick);
```

Use `toUpdateTag(knownTimelineId, knownRevision, maxSamples)` for a bounded publication and `applyUpdateTag` on the receiving timeline. A new timeline ID resets the consumer's baseline. `PlotPointViewport.build` selects screen-visible detail without discarding the retained samples. `PlotPointExport.write` exports those full samples to JSON/CSV through a caller-owned `Writer`.

## Projected Screens and Render Resources

`ControlScreenProjections` selects a controller owner's `ControlScreenProjection` independently of which mod owns the physical display. Register a host predicate and projection factory on the client. The projection retains the existing menu/screens, renders its GUI into a framebuffer, and forwards pointer/text input through the host's normal transport.

Use `FramebufferGuiRenderer.requestRender` to request an offscreen update with explicit pixel and logical GUI sizes. `texture`/`isReady` describe the resulting client resource. Keep it with the live screen/surface owner and `close` it when that owner ends.

| Rendering support | Purpose |
| --- | --- |
| [RenderDrawScope](#api-renderdrawscope), [HologramRenderScope](#api-hologramrenderscope) | Restore scoped drawing context after a specialized pass. |
| [RenderVisibilityGate](#api-rendervisibilitygate), [RenderSurfaceVisibility](#api-rendersurfacevisibility), [ClientRenderDistance](#api-clientrenderdistance) | Decide whether the owning surface currently needs rendering. |
| [ProjectionDetail](#api-projectiondetail), [ProjectionSmoothing](#api-projectionsmoothing), [WorldPlacementControls](#api-worldplacementcontrols) | Keep projected detail, interpolation, and placement controls consistent. |
| [RenderGeometryCache](#api-rendergeometrycache), [DynamicRenderBuffers](#api-dynamicrenderbuffers), [PackedVertexBatch](#api-packedvertexbatch), [PackedVertexReplay](#api-packedvertexreplay) | Retain reusable geometry/batches under the current resource/owner identity. |
| [BlockLightSampler](#api-blocklightsampler), [LitSurfaceRenderTypes](#api-litsurfacerendertypes), [WorldProjectionRenderTypes](#api-worldprojectionrendertypes) | Sample light and choose the library's surface drawing pass. |
| [RenderSurfaceVisibility](#api-rendersurfacevisibility), [ClientViewOwnership](#api-clientviewownership) | Keep source/view ownership distinct from physical render visibility. |
| [geometry.PlanarSurface](#api-planarsurface), [RayBounds](#api-raybounds), [ClipBounds](#api-clipbounds), [BoxSegmentIntersection](#api-boxsegmentintersection) | Shared surface projection, clipping, and ray intersections. |
| [BlockVolume](#api-blockvolume), [BlockVolumeProvider](#api-blockvolumeprovider), [VoxelShapeCache](#api-voxelshapecache), [VoxelShapeTransforms](#api-voxelshapetransforms) | Owner-defined volumes, cached shapes, and transformed collision representations. |
| [CardinalRotation](#api-cardinalrotation), [OrientationTransition](#api-orientationtransition), [ScissorLinkageLayout](#api-scissorlinkagelayout) | Grid rotation, orientation interpolation, and linkage geometry. |
| [ConvexHull3d](#api-convexhull3d), [ExteriorHull](#api-exteriorhull), [SurfaceColorMesh](#api-surfacecolormesh), [BandedFluidMesh](#api-bandedfluidmesh) | Detached hull/surface/fluid geometry for a custom presentation. |

<a id="api-renderdrawscope"></a>
<details>
<summary>RenderDrawScope — usage and parameters</summary>

Enter for the specialized synchronous draw pass and close before returning. The scope restores shared drawing context; it is not a resource to retain across frames.

```java
try (var scope = RenderDrawScope.enter()) {
    draw.run();
}
```

Calls and parameter types (`client.render`):

```text
static RenderDrawScope enter()
void close()
```

[Source: RenderDrawScope.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/RenderDrawScope.java)

</details>

<a id="api-hologramrenderscope"></a>
<details>
<summary>HologramRenderScope — usage and parameters</summary>

The enclosed callback draws under hologram policy. `isActive` lets participating renderers choose that presentation. Always close the scope so ordinary world/item rendering is unaffected.

```java
try (var scope = HologramRenderScope.enter()) {
    drawProjection.run();
}
```

Calls and parameter types (`client.render`):

```text
static HologramRenderScope enter()
static boolean isActive()
void close()
```

[Source: HologramRenderScope.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramRenderScope.java)

</details>

<a id="api-rendervisibilitygate"></a>
<details>
<summary>RenderVisibilityGate — usage and parameters</summary>

Retain a gate per renderer/owner family. Bounds use the current local pose and context identifies its view. Handle false by retaining cached geometry rather than advancing an unrelated live effect. Close the gate when removed.

```java
if (visibility.shouldRender(owner, context, poses, buffers, localBounds)) {
    draw.run();
}
```

Calls and parameter types (`client.render`):

```text
boolean shouldRender(K owner, Object ctx, PoseStack poses, MultiBufferSource buffers, AABB bounds)
@SubscribeEvent public static void endFrame(RenderFrameEvent.Post evt)
void close()
```

[Source: RenderVisibilityGate.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/RenderVisibilityGate.java)

</details>

<a id="api-rendersurfacevisibility"></a>
<details>
<summary>RenderSurfaceVisibility — usage and parameters</summary>

Retain the visibility tracker with the surface and draw through its tracked render type. `isVisible()` observes that tracked surface’s demand; close it on removal. Use `untracked(type)` only for a draw deliberately excluded from that tracking.

```java
RenderType tracked = visibility.track(surfaceType);
VertexConsumer vertices = buffers.getBuffer(tracked);
```

Calls and parameter types (`client.render`):

```text
@SubscribeEvent(priority = EventPriority.HIGHEST) public static void beginFrame(RenderFrameEvent.Pre evt)
RenderType track(RenderType type)
static RenderType untracked(RenderType type)
boolean isVisible()
boolean probe(PoseStack poses, MultiBufferSource buffers, AABB bounds)
void close()
```

[Source: RenderSurfaceVisibility.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/RenderSurfaceVisibility.java)

</details>

<a id="api-clientrenderdistance"></a>
<details>
<summary>ClientRenderDistance — usage and parameters</summary>

The BlockEntity overload uses its world-space position and effective client view. Range is blocks, not squared distance; `distanceSquared(owner)` supplies the explicit squared observation when needed.

```java
if (!ClientRenderDistance.within(owner, 64)) return;
```

Calls and parameter types (`client.render`):

```text
static double distanceSquared(BlockEntity owner)
static boolean within(BlockEntity owner, double maximum)
static boolean within(Vec3 camera, Vec3 pos, double range, boolean spatial)
```

[Source: ClientRenderDistance.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ClientRenderDistance.java)

</details>

<a id="api-projectiondetail"></a>
<details>
<summary>ProjectionDetail — usage and parameters</summary>

The matrix maps the projected geometry to clip space; bounds and viewport pixels describe the current projection. Use this projected block size to choose detail without changing sampled world data.

```java
double pixels = ProjectionDetail.blockPixels(clipMatrix, minY, maxY, viewportWidth, viewportHeight);
```

Calls and parameter types (`client.render`):

```text
static double blockPixels(Matrix4fc clip, double minY, double maxY, int width, int height)
```

[Source: ProjectionDetail.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ProjectionDetail.java)

</details>

<a id="api-projectionsmoothing"></a>
<details>
<summary>ProjectionSmoothing — usage and parameters</summary>

Retain one smoother per projection. Target is the new world/local point in a consistent frame, and seconds is elapsed time. Reset the owning smoother when switching unrelated sources rather than interpolating between different crafts.

```java
Vec3 shown = smoothing.update(target, elapsedSeconds);
```

Calls and parameter types (`client.render`):

```text
Vec3 update(Vec3 target, double seconds)
```

[Source: ProjectionSmoothing.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ProjectionSmoothing.java)

</details>

<a id="api-worldplacementcontrols"></a>
<details>
<summary>WorldPlacementControls — usage and parameters</summary>

Constructor values are initial/maximum reach in blocks. Eye/look share the world frame; scroll sensitivity adjusts reach and sprint selects its modifier. Retain controls during this placement session and validate the final placement on the server.

```java
var controls = new WorldPlacementControls(4, 16);
controls.scroll(scrollDelta, 0.5, sprinting);
Vec3 target = controls.target(eye, look);
```

Calls and parameter types (`client.render`):

```text
WorldPlacementControls(double initialDistance, double maximumDistance)
Vec3 target(Vec3 eye, Vec3 look)
void scroll(double delta, double sensitivity, boolean sprint)
void rotate(double yaw, double pitch, double sensitivity, Vec3 right)
Quaterniond orientation()
double distance()
```

[Source: WorldPlacementControls.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/WorldPlacementControls.java)

</details>

<a id="api-rendergeometrycache"></a>
<details>
<summary>RenderGeometryCache — usage and parameters</summary>

Retain RenderGeometryCache with the visual owner. `dirty` rebuilds it through the MultiBufferSource callback; otherwise it replays retained geometry. Clear after source/resource changes and never build from a live server object on the render thread.

```java
geometry.render(poses, buffers, dirty, buildGeometry);
```

Calls and parameter types (`client.render`):

```text
RenderGeometryCache()
RenderGeometryCache(boolean ordered)
void clear()
void render(PoseStack poses, MultiBufferSource buffers, boolean refresh, Consumer<MultiBufferSource> draw)
```

[Source: RenderGeometryCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/RenderGeometryCache.java)

</details>

<a id="api-dynamicrenderbuffers"></a>
<details>
<summary>DynamicRenderBuffers — usage and parameters</summary>

This API requires its optional Veil renderer/backend. The owner ID identifies this render consumer and the array selects DynamicBufferType values for the current frame. Handle false without assuming those textures exist.

```java
boolean ready = DynamicRenderBuffers.enableForFrame(renderer, ownerId, requestedBuffers);
```

Calls and parameter types (`client.render`):

```text
static boolean enableForFrame(VeilRenderer renderer, ResourceLocation owner, DynamicBufferType... buffers)
```

[Source: DynamicRenderBuffers.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/DynamicRenderBuffers.java)

</details>

<a id="api-packedvertexbatch"></a>
<details>
<summary>PackedVertexBatch — usage and parameters</summary>

`target` is the intended VertexConsumer and `emit` writes complete vertices in its format. The closeable batch flushes/releases packed storage. Keep the scope within one draw and do not retain its native memory afterwards.

```java
try (var vertices = PackedVertexBatch.acquire(target)) {
    emit.accept(vertices);
}
```

Calls and parameter types (`client.render`):

```text
static PackedVertexBatch acquire(VertexConsumer target)
VertexConsumer addVertex(float x, float y, float z)
VertexConsumer setColor(int r, int g, int b, int a)
VertexConsumer setUv(float u, float v)
VertexConsumer setUv1(int u, int v)
VertexConsumer setUv2(int u, int v)
VertexConsumer setNormal(float x, float y, float z)
void flush()
void close()
```

[Source: PackedVertexBatch.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/PackedVertexBatch.java)

</details>

<a id="api-packedvertexreplay"></a>
<details>
<summary>PackedVertexReplay — usage and parameters</summary>

This low-level call requires live native vertex memory at `address`, the exact count, and matching VertexFormat. Prefer PackedVertexBatch/RenderGeometryCache when they own that lifetime; never replay an expired buffer.

```java
PackedVertexReplay.replay(target, address, vertexCount, format);
```

Calls and parameter types (`client.render`):

```text
static void replay(VertexConsumer target, long ptr, int count, VertexFormat format)
```

[Source: PackedVertexReplay.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/PackedVertexReplay.java)

</details>

<a id="api-blocklightsampler"></a>
<details>
<summary>BlockLightSampler — usage and parameters</summary>

Level is a BlockAndTintGetter, origin is the sampled block frame, and point is a Vec3 in that frame. Reset before sampling a different owner and close after this draw batch.

```java
try (var light = new BlockLightSampler()) {
    light.reset(level, origin);
    int packed = light.applyAsInt(localPoint);
}
```

Calls and parameter types (`client.render`):

```text
BlockLightSampler reset(BlockAndTintGetter level, BlockPos origin)
int applyAsInt(Vec3 point)
void close()
```

[Source: BlockLightSampler.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/BlockLightSampler.java)

</details>

<a id="api-litsurfacerendertypes"></a>
<details>
<summary>LitSurfaceRenderTypes — usage and parameters</summary>

Choose the surface texture ID and supply light/overlay when emitting geometry. `color()` selects the untextured path. Render types are drawing configuration, not world lighting or a new texture allocation.

```java
VertexConsumer vertices = buffers.getBuffer(LitSurfaceRenderTypes.texture(texture));
```

Calls and parameter types (`client.render`):

```text
static RenderType color()
static RenderType texture(ResourceLocation texture)
```

[Source: LitSurfaceRenderTypes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/LitSurfaceRenderTypes.java)

</details>

<a id="api-worldprojectionrendertypes"></a>
<details>
<summary>WorldProjectionRenderTypes — usage and parameters</summary>

Use for the library’s untextured world-projection pass and emit its expected vertex format. Keep positions/colours/light consistent with the caller’s projection pose.

```java
VertexConsumer vertices = buffers.getBuffer(WorldProjectionRenderTypes.color());
```

Calls and parameter types (`client.render`):

```text
static RenderType color()
```

[Source: WorldProjectionRenderTypes.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/WorldProjectionRenderTypes.java)

</details>

<a id="api-clientviewownership"></a>
<details>
<summary>ClientViewOwnership — usage and parameters</summary>

Register your namespaced owner and live BooleanSupplier once. It reports exclusive view demand across hosts; unregister when withdrawing that owner. Do not make another host’s active view appear free.

```java
ClientViewOwnership.register(ownerId, () -> remoteViewActive);
boolean reserved = ClientViewOwnership.isReserved();
```

Calls and parameter types (`client.render`):

```text
static synchronized void register(ResourceLocation id, BooleanSupplier active)
static synchronized void unregister(ResourceLocation id)
static boolean isReserved()
```

[Source: ClientViewOwnership.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ClientViewOwnership.java)

</details>

<a id="api-planarsurface"></a>
<details>
<summary>PlanarSurface — usage and parameters</summary>

Corners and ray endpoints must share one coordinate frame and winding. Null means no plane intersection; use the returned normalized point with the same drawn surface.

```java
var surface = new PlanarSurface(topLeft, bottomLeft, bottomRight, topRight);
var hit = surface.intersect(rayStart, rayEnd);
```

Calls and parameter types (`geometry`):

```text
record PlanarSurface(Vec3 topLeft, Vec3 bottomLeft, Vec3 bottomRight, Vec3 topRight)
PlanarSurface transform(UnaryOperator<Vec3> transform)
PlanarSurface rotate(Quaterniondc rotation, Vec3 pivot)
Vec3 normal()
@Nullable Point project(Vec3 point)
@Nullable Point intersect(Vec3 start, Vec3 end)
record Point(double x, double y)
```

[Source: PlanarSurface.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/PlanarSurface.java)

</details>

<a id="api-raybounds"></a>
<details>
<summary>RayBounds — usage and parameters</summary>

AABB and endpoints share the same frame. Null means the finite segment misses; the clipped segment is bounded to the box, not an infinite ray.

```java
var segment = RayBounds.clip(bounds, from, to);
```

Calls and parameter types (`geometry`):

```text
static @Nullable Segment clip(AABB bounds, Vec3 from, Vec3 to)
record Segment(Vec3 from, Vec3 to)
```

[Source: RayBounds.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/RayBounds.java)

</details>

<a id="api-clipbounds"></a>
<details>
<summary>ClipBounds — usage and parameters</summary>

The matrix converts this box frame to clip space. Use the result for conservative drawing visibility, not proof that an interaction is authorized or an obstacle is absent.

```java
boolean visible = ClipBounds.intersects(clipMatrix,
        box.minX, box.minY, box.minZ, box.maxX, box.maxY, box.maxZ);
```

Calls and parameter types (`geometry`):

```text
static boolean intersects(Matrix4fc matrix, double minX, double minY, double minZ, double maxX, double maxY, double maxZ)
```

[Source: ClipBounds.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/ClipBounds.java)

</details>

<a id="api-boxsegmentintersection"></a>
<details>
<summary>BoxSegmentIntersection — usage and parameters</summary>

The three values use a single frame. This tests a finite segment against an AABB; it does not load world blocks or perform permission checks.

```java
boolean hit = BoxSegmentIntersection.intersects(bounds, start, end);
```

Calls and parameter types (`geometry`):

```text
static boolean intersects(AABB bounds, Vec3 start, Vec3 end)
static boolean intersects(double minX, double minY, double minZ, double maxX, double maxY, double maxZ, Vec3 start, Vec3 end)
```

[Source: BoxSegmentIntersection.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/BoxSegmentIntersection.java)

</details>

<a id="api-blockvolume"></a>
<details>
<summary>BlockVolume — usage and parameters</summary>

Origin is the owner block and bounds describe the shared volume. `shapeAt` gives the contribution in one block cell; use `intersectsCell` before asking for unrelated cells.

```java
var volume = new BlockVolume(origin, localBounds);
VoxelShape part = volume.shapeAt(cell);
```

Calls and parameter types (`geometry`):

```text
record BlockVolume(BlockPos origin, AABB bounds)
static BlockVolume column(BlockPos origin, Direction facing, double extension, double baseFace, double headFace)
boolean intersectsCell(BlockPos pos)
VoxelShape shapeAt(BlockPos pos)
boolean hitBefore(Vec3 from, Vec3 to, VoxelShape component)
```

[Source: BlockVolume.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/BlockVolume.java)

</details>

<a id="api-blockvolumeprovider"></a>
<details>
<summary>BlockVolumeProvider — usage and parameters</summary>

An existing block entity implements `getBlockVolume` to provide its shared selection/collision volume. Null means unsupported; do not construct another owner merely to satisfy a geometry query.

```java
BlockVolume volume = BlockVolumeProvider.find(level, pos);
if (volume != null) drawVolume.accept(volume);
```

Calls and parameter types (`geometry`):

```text
public interface BlockVolumeProvider
@Nullable BlockVolume getBlockVolume()
static @Nullable BlockVolume find(BlockGetter level, BlockPos pos)
```

[Source: BlockVolumeProvider.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/BlockVolumeProvider.java)

</details>

<a id="api-voxelshapecache"></a>
<details>
<summary>VoxelShapeCache — usage and parameters</summary>

Capacity bounds retained derived shapes. Retain this cache with its geometry owner; use move/append for repeated identical inputs rather than rebuilding a union each tick.

```java
var shapes = new VoxelShapeCache(128);
VoxelShape combined = shapes.union(backing, component);
```

Calls and parameter types (`geometry`):

```text
VoxelShapeCache(int capacity)
VoxelShape union(VoxelShape first, VoxelShape second)
VoxelShape move(VoxelShape shape, double x, double y, double z)
VoxelShape append(VoxelShape base, List<AABB> boxes)
static IntFunction<VoxelShape> combinations(VoxelShape base, VoxelShape... parts)
```

[Source: VoxelShapeCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/VoxelShapeCache.java)

</details>

<a id="api-voxelshapetransforms"></a>
<details>
<summary>VoxelShapeTransforms — usage and parameters</summary>

Shape/pivot use model-local block units and rotation is a quaternion. The result is Minecraft’s axis-aligned collision representation; use the same transform as the visual component.

```java
VoxelShape rotated = VoxelShapeTransforms.rotate(shape, rotation, pivot);
```

Calls and parameter types (`geometry`):

```text
static VoxelShape rotate(VoxelShape shape, Quaterniondc rotation, Vec3 pivot)
```

[Source: VoxelShapeTransforms.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/VoxelShapeTransforms.java)

</details>

<a id="api-cardinalrotation"></a>
<details>
<summary>CardinalRotation — usage and parameters</summary>

Directions describe attachment normals. The result retains an exact grid axis/degrees rotation and supplies its quaternion for matching model/geometry transforms.

```java
var rotation = CardinalRotation.between(Direction.UP, Direction.NORTH);
Quaterniond quaternion = rotation.quaternion();
```

Calls and parameter types (`geometry`):

```text
record CardinalRotation(Direction.Axis axis, int degrees)
static CardinalRotation between(Direction from, Direction to)
Quaterniond quaternion()
```

[Source: CardinalRotation.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/CardinalRotation.java)

</details>

<a id="api-orientationtransition"></a>
<details>
<summary>OrientationTransition — usage and parameters</summary>

Retain per visual owner. Duration/time must use the same unit; frameId identifies the source frame and targetRotation is its desired orientation. Handle null orientation when the source is absent.

```java
var transition = new OrientationTransition(duration);
transition.update(frameId, targetRotation, time);
var shown = transition.sample(time);
```

Calls and parameter types (`geometry`):

```text
OrientationTransition(double duration)
void update(@Nullable Object nextFrame, @Nullable Quaterniondc nextTarget, double time)
@Nullable Quaterniond sample(double time)
@Nullable Quaterniond sampleTick(double tick, double partialTick)
@Nullable Quaterniond sampleTick(@Nullable Quaterniondc pose, double tick, double partialTick)
@Nullable Quaterniond sample(@Nullable Quaterniondc pose, double time)
void reset()
```

[Source: OrientationTransition.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/OrientationTransition.java)

</details>

<a id="api-scissorlinkagelayout"></a>
<details>
<summary>ScissorLinkageLayout — usage and parameters</summary>

Section count and extension describe the host mechanism. Use its per-section/cell distances for both rendering and selection instead of independently calculating mismatched geometry.

```java
var linkage = new ScissorLinkageLayout(sectionCount, extension);
double length = linkage.sectionLength();
```

Calls and parameter types (`geometry`):

```text
record ScissorLinkageLayout(int sectionCount, double extension)
double sectionLength()
double sideSpan()
double distanceFromHead(int idx)
int cellForSection(int idx)
double modelScale(Profile profile)
VoxelShape cellShape(Direction facing, int cell, Profile profile)
record Profile(double headOffset, double lateralOffset, double radius, double minScale, double maxScale)
```

[Source: ScissorLinkageLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/ScissorLinkageLayout.java)

</details>

<a id="api-convexhull3d"></a>
<details>
<summary>ConvexHull3d — usage and parameters</summary>

`points` is the library’s Point list in one detached geometry frame. Test coordinates in that same frame; this builds geometry without querying loaded world collision.

```java
var hull = ConvexHull3d.of(points);
boolean inside = hull.contains(x, y, z);
```

Calls and parameter types (`geometry`):

```text
static ConvexHull3d of(List<Point> points)
boolean contains(double x, double y, double z)
record Point(double x, double y, double z)
```

[Source: ConvexHull3d.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/ConvexHull3d.java)

</details>

<a id="api-exteriorhull"></a>
<details>
<summary>ExteriorHull — usage and parameters</summary>

Integer bounds describe the sampled volume. The Occlusion callback supplies actual supported occupancy; use returned face bits when emitting an exterior surface rather than treating unseen/unloaded blocks as solid.

```java
var hull = new ExteriorHull(minX, minY, minZ, maxX, maxY, maxZ, occlusion);
int faces = hull.visibleFaces(blockX, blockY, blockZ);
```

Calls and parameter types (`geometry`):

```text
ExteriorHull(int minX, int minY, int minZ, int maxX, int maxY, int maxZ, Occlusion occlusion)
int visibleFaces(int bx, int by, int bz)
Occlusion.boolean opaque(int x, int y, int z)
```

[Source: ExteriorHull.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/ExteriorHull.java)

</details>

<a id="api-surfacecolormesh"></a>
<details>
<summary>SurfaceColorMesh — usage and parameters</summary>

Each Cell supplies face/plane/U/V/colour in a shared tile grid. The integer tile size bounds merging; returned quads preserve gaps/silhouettes rather than filling missing cells.

```java
var quads = SurfaceColorMesh.build(cells, tileSize);
```

Calls and parameter types (`geometry`):

```text
static List<Quad> build(List<Cell> cells, int tile)
record Cell(int face, int plane, int u, int v, int color)
record Quad(int face, int plane, int u, int v, int width, int height, int color)
```

[Source: SurfaceColorMesh.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/SurfaceColorMesh.java)

</details>

<a id="api-bandedfluidmesh"></a>
<details>
<summary>BandedFluidMesh — usage and parameters</summary>

Bounds and up vector use the fluid’s local render frame; fill is normalized and the weighted gradient represents stored proportions. The returned detached faces can be emitted through the intended fluid renderer.

```java
var faces = BandedFluidMesh.build(bounds, localUp, fillFraction, gradient);
```

Calls and parameter types (`geometry`):

```text
static List<Face> build(AABB bounds, Vector3fc up, float fill, WeightedColorGradient colors)
record Face(List<Vec3> vertices, Vec3 normal, Direction textureFace, int color)
Projection.Projection(AABB bounds, Vector3fc up)
Projection.double height(double fraction)
Projection.double fractionAt(double x, double y, double z)
```

[Source: BandedFluidMesh.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/geometry/BandedFluidMesh.java)

</details>

These helpers do not make live renderer/world objects safe to read on a worker. Capture the required values first, calculate detached geometry away from the owning thread, and apply/upload the result on the render thread.

## Media Playback and Sound

`media.MediaSession` owns playlists and a server-authoritative playback timeline. Resolve tracks through `MusicDiscCatalog` using the current registry provider:

```java
var lengths = MusicDiscCatalog.lengths(registries);
session.play(discItemId, gameTick, lengths);
```

`session` is the owner's retained `MediaSession`. Tick `advance(gameTick, lengths)` to move a playlist forward, persist `toTag/fromTag`, and publish changes. `MediaPlaybackState.position(now)` derives progress from the timeline, so a progress display does not need a new packet each tick.

`MediaSources.observe` presents a live source without referencing client audio classes from common code. `WirelessMedia.observe/state` relays an active tablet timeline and expires sources which stop ticking. `client.sound.MediaPlaybackEngine` observes those states, ticks playback, and clears it when the owner/world leaves.

| Sound API | Use |
| --- | --- |
| [sound.WirelessAudioOutput](#api-wirelessaudiooutput) | Accept a stable graph playback handle with settings/stop/update intent. |
| [GraphAudioRouting](#api-graphaudiorouting) | Route the handle to a validated set of bound devices and release it on stop. |
| [AmbientSoundSources.Source](#api-ambientsoundsources.source) | Publish loaded room bounds/members, sound, range, and volume. |
| [client.sound.AmbientSoundMix](#api-ambientsoundmix) | Combine room observations using the strongest audible level rather than stacking duplicates. |
| [FollowingSoundInstance](#api-followingsoundinstance) | Follow a live world-position supplier for a one-shot or loop. |
| [FadingLoopSoundInstance](#api-fadingloopsoundinstance), [SoundVolumeEnvelope](#api-soundvolumeenvelope) | Retain a loop through power changes and fade it without repeated restarts. |
| [SoundPreview](#api-soundpreview) | Play/stop one editor preview without interrupting unrelated sounds. |
| [PcmAudioStream](#api-pcmaudiostream), [LiveLoopingAudioStream](#api-liveloopingaudiostream) | Retain PCM frame/seek and loop-boundary behaviour when supplying custom audio. |
| [client.ui.SoundCatalog](#api-soundcatalog) | Browse registered sound IDs and their metadata. |

<a id="api-wirelessaudiooutput"></a>
<details>
<summary>WirelessAudioOutput — usage and parameters</summary>

The stable string identifies one playback handle and settings is GraphSoundPlayback.Settings. First call starts it; second stops that same handle. Use updateOnly for a settings refresh which should not start a missing sound.

```java
output.play(playbackId, settings, false, false);
output.play(playbackId, settings, true, false);
```

Calls and parameter types (`sound`):

```text
public interface WirelessAudioOutput
void play(String playbackId, GraphSoundPlayback.Settings settings, boolean stop, boolean updateOnly)
```

[Source: WirelessAudioOutput.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/sound/WirelessAudioOutput.java)

</details>

<a id="api-graphaudiorouting"></a>
<details>
<summary>GraphAudioRouting — usage and parameters</summary>

Retain audio routing with the host. Host/node IDs identify the sound producer; routingData is the validated device selection. Stop on node/host removal rather than retaining orphaned wireless playback.

```java
audio.send(server, hostIdentity, nodeId, routingData, settings, false);
audio.stop(hostIdentity, nodeId);
```

Calls and parameter types (`sound`):

```text
static boolean includesHost(CompoundTag data)
void send(MinecraftServer server, String host, String nodeId, CompoundTag data, GraphSoundPlayback.Settings settings, boolean updateOnly)
void stop(String host, String nodeId)
public static final String TARGETS
```

[Source: GraphAudioRouting.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/sound/GraphAudioRouting.java)

</details>

<a id="api-ambientsoundsources"></a>
<details>
<summary>AmbientSoundSources — usage and parameters</summary>

`source` implements Source with a current Snapshot of sound, physical members, world bounds, range, and volume. Track the live owner, and stop supplying valid observations after unload/removal so clients release its ambience.

```java
AmbientSoundSources.track(source);
```

Calls and parameter types (`sound`):

```text
static synchronized void track(Source source)
static synchronized List<Source> loaded(Level level)
Source.default float ambientSoundRange()
Source.Snapshot ambientSoundSnapshot()
record Snapshot(SoundEvent sound, List<BlockPos> members, AABB bounds, float range, float volume)
```

[Source: AmbientSoundSources.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/sound/AmbientSoundSources.java)

</details>

<a id="api-ambientsoundmix"></a>
<details>
<summary>AmbientSoundMix — usage and parameters</summary>

Each Zone supplies world AABB, audible range, and volume. Listener uses the same world frame; the result chooses the strongest audible contribution rather than adding duplicates from overlapping rooms.

```java
float volume = AmbientSoundMix.volume(listenerPosition, zones);
```

Calls and parameter types (`client.sound`):

```text
static float volume(Vec3 listener, Collection<Zone> zones)
record Zone(AABB bounds, float range, float volume)
```

[Source: AmbientSoundMix.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/sound/AmbientSoundMix.java)

</details>

<a id="api-followingsoundinstance"></a>
<details>
<summary>FollowingSoundInstance — usage and parameters</summary>

The float values are volume/pitch, true loops, and the supplier returns the current world position. Retain/update the same sound; stop it when its source disappears instead of starting one each tick.

```java
var sound = new FollowingSoundInstance(event, SoundSource.BLOCKS,
        0.8F, 1, true, initialPosition, livePosition);
soundManager.play(sound);
```

Calls and parameter types (`client.sound`):

```text
FollowingSoundInstance(SoundEvent sound, SoundSource source, float volume, float pitch, boolean loop, Vec3 initialPosition, Supplier<Vec3> position)
static FollowingSoundInstance onSubLevel(SoundEvent sound, SoundSource source, float volume, float pitch, boolean loop, ClientLevel level, UUID subLevelId, Vec3 localPosition, Vec3 initialPosition)
void followSubLevel(ClientLevel level, UUID subLevelId, Vec3 localPosition, Vec3 initialPosition)
void follow(Vec3 initialPosition, Supplier<Vec3> position)
void update(float volume, float pitch, boolean loop)
boolean canStartSilent()
java.util.concurrent.CompletableFuture<net.minecraft.client.sounds.AudioStream> getStream( net.minecraft.client.sounds.SoundBufferLibrary buffers, net.minecraft.client.resources.sounds.Sound sound, boolean loop)
void tick()
```

[Source: FollowingSoundInstance.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/sound/FollowingSoundInstance.java)

</details>

<a id="api-fadingloopsoundinstance"></a>
<details>
<summary>FadingLoopSoundInstance — usage and parameters</summary>

Pitch is 1, position is a Vec3 supplier, and targetVolume a DoubleSupplier from current power/activity. Retain the loop through changes; `requestStop` fades it and `stopImmediately` releases it when the owner is gone.

```java
var sound = new FadingLoopSoundInstance(event, SoundSource.BLOCKS,
        1, livePosition, targetVolume);
soundManager.play(sound);
```

Calls and parameter types (`client.sound`):

```text
FadingLoopSoundInstance(SoundEvent sound, SoundSource source, float pitch, Supplier<Vec3> position, DoubleSupplier targetVolume)
void tick()
void requestStop()
void stopImmediately()
boolean canStartSilent()
```

[Source: FadingLoopSoundInstance.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/sound/FadingLoopSoundInstance.java)

</details>

<a id="api-soundvolumeenvelope"></a>
<details>
<summary>SoundVolumeEnvelope — usage and parameters</summary>

Retain one envelope per sound. Target/rise/fall are normalized volume changes per update; tick at the intended consistent cadence. Use the returned volume rather than restarting the sound.

```java
float shownVolume = envelope.update(targetVolume, 0.1F, 0.05F);
```

Calls and parameter types (`client.sound`):

```text
float volume()
float update(float target, float rise, float fall)
```

[Source: SoundVolumeEnvelope.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/sound/SoundVolumeEnvelope.java)

</details>

<a id="api-soundpreview"></a>
<details>
<summary>SoundPreview — usage and parameters</summary>

Retain with the picker/editor. Toggle uses a registered sound ResourceLocation; `stop/close` ends this local preview only. Close when the modal is removed, including cancelled selection.

```java
var preview = new SoundPreview(soundManager);
preview.toggle(soundId);
```

Calls and parameter types (`client.sound`):

```text
SoundPreview(SoundManager manager)
void toggle(ResourceLocation next)
boolean isPlaying(ResourceLocation sound)
void stop()
void close()
```

[Source: SoundPreview.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/sound/SoundPreview.java)

</details>

<a id="api-pcmaudiostream"></a>
<details>
<summary>PcmAudioStream — usage and parameters</summary>

The boolean requests mono positional audio. Offset is game ticks, cancelled is a BooleanSupplier, and read size is bytes. Perform stream work in the audio workflow and handle IOException; close the actual retained stream when playback ends.

```java
try (var pcm = new PcmAudioStream(sourceStream, true)) {
    pcm.seekTicks(offsetTicks, cancelled);
    ByteBuffer bytes = pcm.read(requestedBytes);
}
```

Calls and parameter types (`client.sound`):

```text
PcmAudioStream(AudioStream source, boolean mono) throws IOException
AudioFormat getFormat()
ByteBuffer read(int size) throws IOException
void seekTicks(long ticks, BooleanSupplier cancelled) throws IOException
void close() throws IOException
```

[Source: PcmAudioStream.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/sound/PcmAudioStream.java)

</details>

<a id="api-liveloopingaudiostream"></a>
<details>
<summary>LiveLoopingAudioStream — usage and parameters</summary>

`reopen` supplies a future for a fresh AudioStream at a boundary; the predicate controls whether another iteration starts. Close the wrapper with its sound; changing loop intent does not require replacing the playing channel.

```java
var stream = new LiveLoopingAudioStream(initialStream, reopen, () -> looping);
```

Calls and parameter types (`client.sound`):

```text
LiveLoopingAudioStream(AudioStream stream, Supplier<CompletableFuture<AudioStream>> reopen, BooleanSupplier looping)
AudioFormat getFormat()
ByteBuffer read(int size) throws IOException
void close() throws IOException
```

[Source: LiveLoopingAudioStream.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/sound/LiveLoopingAudioStream.java)

</details>

<a id="api-soundcatalog"></a>
<details>
<summary>SoundCatalog — usage and parameters</summary>

Use the current client manager/registry provider for a fresh catalogue. Register a supplier for your sound’s display icon during client setup; keep sound IDs as the chosen identity, not translated catalogue labels.

```java
var sounds = SoundCatalog.registered(soundManager, registries);
SoundCatalog.registerIcon(soundId, () -> iconStack);
```

Calls and parameter types (`client.ui`):

```text
static List<Entry> registered(SoundManager manager)
static List<Entry> registered(SoundManager manager, HolderLookup.Provider registries)
static void registerIcon(ResourceLocation sound, Supplier<ItemStack> icon)
static List<ResourceLocation> registeredIds()
record Entry(ResourceLocation id, Component name, ItemStack icon, ItemSearchQuery.Entry searchable)
```

[Source: SoundCatalog.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/ui/SoundCatalog.java)

</details>

<a id="api-ambientsoundsources.source"></a>
<details>
<summary>AmbientSoundSources.Source — usage and parameters</summary>

Implement on the live room/source. Members/bounds use its actual world footprint, range is blocks, and volume is normalized. Track the source and stop providing a live observation after removal so client ambience expires.

```java
@Override public AmbientSoundSources.Snapshot ambientSoundSnapshot() {
    return new AmbientSoundSources.Snapshot(sound, members, bounds, range, volume);
}
```

Calls and parameter types (`sound`):

```text
public interface Source
default float ambientSoundRange()
Snapshot ambientSoundSnapshot()
```

[Source: AmbientSoundSources.Source.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/sound/AmbientSoundSources.java)

</details>

Close preview/stream resources with their screen/session. A rendered speaker disappearing should stop observation; it should not leave an orphaned client sound playing forever.

## Guided Tutorials

The guided tutorial API lets your mod teach an existing screen through a detached practice copy. The public content model is `tutorial.GuidedTutorial`; screen integration is in `client.tutorial`.

Implement [TutorialHost](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java) on your screen, or register an adapter for a screen you cannot change:

```java
GuidedTutorials.register(adapterId, screen -> adapterFactory.apply(screen));
```

`adapterId` is your stable namespaced registration and `adapterFactory` returns its `TutorialHost` only for supported screens, or null. Register on the client once. The library already bootstraps the runtime; an addon registers hosts/content rather than bootstrapping it again.

### Screen Identity and Targets

Return a stable screen ID from the host:

```java
@Override public ResourceLocation tutorialScreenId() {
    return ResourceLocation.fromNamespaceAndPath("yourmod", "machine_settings");
}
```

This ID matches the tutorial JSON's `screen`. `tutorialBlockId` optionally restricts a shared screen to a block. `tutorialScreenIds` lists every screen/tab identity a host can present in its sandbox, allowing a catalogue to launch related lessons from that host.

Expose named targets using the sandbox screen's current GUI-pixel geometry:

```java
@Override public Map<String, TutorialRegion> tutorialTargets() {
    return Map.of("settings", new TutorialRegion(left + 8, top + 8, 100, 20));
}
```

`left`/`top` are that screen's current origin. Recalculate after resizing or opening a panel; a saved absolute rectangle becomes stale when the layout moves.

`TutorialTargets` discovers supported widgets/slots and merges host targets. For controls painted outside the event-listener tree, name their actual transformed geometry while rendering:

```java
TutorialRenderTargets.named(graphics, "settings", x, y, width, height);
```

The supplied `graphics` carries the canvas pose. Use stable IDs for equivalent controls across layout changes. `TutorialRegion` also clips/unions/expands regions and converts between GUI pixels and a JSON `Rect`.

### A Detached Practice Screen

Implement `createTutorialSandbox` by returning a fresh screen backed by detached practice data:

```java
@Override public Screen createTutorialSandbox(JsonObject settings) {
    return practiceScreen.apply(settings);
}
```

`practiceScreen` is your `Function<JsonObject, Screen>` which creates that isolated copy. It must not share a mutable real inventory, controller runtime, or editable live graph with the original screen. For a supported existing container screen, `TutorialMenus.copy(containerScreen)` supplies the library's detached menu-copy path.

The library's `TutorialSandboxScreen` isolates input/packets/container closes and returns to the original screen. A null sandbox result uses a view-only overlay on the original screen and does not forward practice input. An interactive lesson therefore needs a working detached screen.

Use `tutorialSuspended` to release held input when the practice screen replaces the original, and `tutorialResumed` to refresh its subscriptions on return. A custom side effect outside ordinary menu/packet paths still belongs behind your host's practice-mode policy.

### Tutorial Files and Reading Steps

Place tutorial data at `src/main/resources/data/yourmod/guided_tutorials/settings.json`. It loads as `yourmod:settings` and is synchronized from the server's data packs. A minimal reading lesson is:

```json
{
  "version": 2,
  "title": "Machine Settings",
  "screen": "yourmod:machine_settings",
  "trigger": "first_open",
  "revision": 1,
  "steps": [{
    "id": "settings", "title": "Settings",
    "body": "Use this panel to configure the machine.",
    "interaction": "none", "advance": "button",
    "highlights": [{ "target": "settings" }]
  }]
}
```

The body supports the runtime's Markdown presentation. A named highlight follows the host target; an optional `region` provides explicit geometry. `interaction: "none"` makes this a reading step. It advances using the button.

| Tutorial setting | Meaning |
| --- | --- |
| [version](#api-table-6-version) | Content schema version; use `2` for authored content. |
| [screen](#api-table-6-screen), optional [block](#api-table-6-block) | Match the host screen and optionally its block. |
| [trigger](#api-table-6-trigger) | `first_open` or `manual`. |
| [priority](#api-table-6-priority) | Higher-priority matching lessons are offered first. |
| [revision](#api-table-6-revision) | Positive content revision used by first-open history. Increase when a changed lesson should be offered again. |
| [sandbox](#api-table-6-sandbox) | Host-specific settings for building the practice instance. |
| [overlay](#api-table-6-overlay) | Tutorial-wide dim/highlight/panel/text styling; a step can override fields. |
| [next](#api-table-6-next) | Ordered follow-up IDs/labels offered after completion. |
| [entry](#api-table-6-entry) | Explicit entry-point policy; a referenced follow-up is otherwise not an automatic starting lesson. |

<a id="api-table-6-version"></a>
<details>
<summary>version — usage and parameters</summary>

Schema version is 2 for new content. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "version": 2
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-screen"></a>
<details>
<summary>screen — usage and parameters</summary>

Match TutorialHost.tutorialScreenId, not the translated screen title. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "screen": "yourmod:machine_settings"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-block"></a>
<details>
<summary>block — usage and parameters</summary>

Optional block ID narrows a shared screen lesson to that host block. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "block": "yourmod:machine"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-trigger"></a>
<details>
<summary>trigger — usage and parameters</summary>

Use manual for deliberate help launches or first_open for automatic eligibility. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "trigger": "manual"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-priority"></a>
<details>
<summary>priority — usage and parameters</summary>

Higher matching priority is offered first; it is independent from the content revision. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "priority": 10
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-revision"></a>
<details>
<summary>revision — usage and parameters</summary>

Positive revision identifies changed content which first-open history can offer again. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "revision": 2
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-sandbox"></a>
<details>
<summary>sandbox — usage and parameters</summary>

Host-specific settings are passed to createTutorialSandbox. The example mode is meaningful only if your host implements it. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "sandbox": {
    "mode": "practice"
  }
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-overlay"></a>
<details>
<summary>overlay — usage and parameters</summary>

Fields inherit into steps and use the GuidedTutorial.Overlay schema. Opacity is normalized; colours are supported colour strings. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "overlay": {
    "dim_opacity": 0.7,
    "highlight_color": "#50A0FF"
  }
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-next"></a>
<details>
<summary>next — usage and parameters</summary>

Follow-up IDs name other loaded tutorials; the player chooses one after completion. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "next": [
    {
      "id": "yourmod:advanced_settings",
      "label": "Advanced Settings"
    }
  ]
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-6-entry"></a>
<details>
<summary>entry — usage and parameters</summary>

Explicitly allow this lesson as an entry point even when another tutorial lists it as a follow-up. This object shows fields to place inside the complete tutorial JSON.

```json
{
  "entry": true
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

Content is bounded to 256 KiB, 1 through 128 unique steps, and at most eight follow-ups. `GuidedTutorial.fromJson/toJson` parses/serializes the same versioned model for an authoring tool.

### Interactive Steps and Requirements

An interactive step chooses which input reaches the practice screen and what proves completion. This step waits until the named settings control has been clicked:

```json
{
  "id": "open_settings", "title": "Open Settings",
  "body": "Select Settings to open the panel.",
  "interaction": "highlighted", "advance": "auto",
  "highlights": [{ "target": "settings" }],
  "require": [{ "type": "clicked", "target": "settings" }]
}
```

This is one entry inside `steps`, not a separate tutorial file. `highlighted` forwards pointer input in highlighted regions, `free` allows ordinary practice input, and `none` blocks it. Automatic advance needs at least one requirement; every requirement must pass. Button advance can also have requirements which must pass before Next is enabled.

| Requirement type | Target/value |
| --- | --- |
| [clicked](#api-table-7-clicked) | Named target clicked by the player during the step. |
| [text_equals](#api-table-7-text-equals), [text_contains](#api-table-7-text-contains) | Named text field and expected text. |
| [slot_contains](#api-table-7-slot-contains) | Named menu slot and supported item specification. |
| [count](#api-table-7-count) | Named counter and comparison, using the host/menu counter catalogue. |
| [keys_pressed](#api-table-7-keys-pressed) | Explicit modifier expression in `target` and key/button in `value`. |
| [screen_open](#api-table-7-screen-open) | Screen ID or full class name. |
| [target_visible](#api-table-7-target-visible), [target_hidden](#api-table-7-target-hidden) | Presence/absence of the named target in the current practice screen. |
| [state_equals](#api-table-7-state-equals) | An exposed screen-state property path and expected value. |
| Host action | Your advertised [tutorialActionTypes](#api-table-7-tutorialactiontypes) and [testTutorialAction](#api-table-7-testtutorialaction) predicate. |

<a id="api-table-7-clicked"></a>
<details>
<summary>clicked — usage and parameters</summary>

Named control ID; completes on the player’s click during this step. Put this object inside the step’s require array.

```json
{
  "type": "clicked",
  "target": "settings"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-text-equals"></a>
<details>
<summary>text_equals — usage and parameters</summary>

Named field and exact required current text. Put this object inside the step’s require array.

```json
{
  "type": "text_equals",
  "target": "name",
  "value": "Engine"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-text-contains"></a>
<details>
<summary>text_contains — usage and parameters</summary>

Named field and required nonempty substring. Put this object inside the step’s require array.

```json
{
  "type": "text_contains",
  "target": "name",
  "value": "Engine"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-slot-contains"></a>
<details>
<summary>slot_contains — usage and parameters</summary>

Use the actual discovered slot target ID. Value is an item ID/#tag, optionally with a minimum *count. Put this object inside the step’s require array.

```json
{
  "type": "slot_contains",
  "target": "slot/0",
  "value": "minecraft:iron_ingot*4"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-count"></a>
<details>
<summary>count — usage and parameters</summary>

Named host/menu counter and supported comparison. This requires at least four items. Put this object inside the step’s require array.

```json
{
  "type": "count",
  "target": "items/container",
  "value": ">3"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-keys-pressed"></a>
<details>
<summary>keys_pressed — usage and parameters</summary>

Target is the modifier chord and value the key. This requires a player press during the current step, not a setup replay. Put this object inside the step’s require array.

```json
{
  "type": "keys_pressed",
  "target": "Ctrl",
  "value": "S"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-screen-open"></a>
<details>
<summary>screen_open — usage and parameters</summary>

Screen ID or actual full screen class name. Put this object inside the step’s require array.

```json
{
  "type": "screen_open",
  "target": "yourmod:machine_settings"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-target-visible"></a>
<details>
<summary>target_visible — usage and parameters</summary>

Named target must exist and have visible bounds in the practice screen. Put this object inside the step’s require array.

```json
{
  "type": "target_visible",
  "target": "settings"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-target-hidden"></a>
<details>
<summary>target_hidden — usage and parameters</summary>

Named target must be absent/empty after closing the panel. Put this object inside the step’s require array.

```json
{
  "type": "target_hidden",
  "target": "settings"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-state-equals"></a>
<details>
<summary>state_equals — usage and parameters</summary>

The property path must be exposed by this actual practice screen; do not assume a private field name from another screen. Put this object inside the step’s require array.

```json
{
  "type": "state_equals",
  "target": "settings.open",
  "value": "true"
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/tutorial/GuidedTutorial.java)

</details>

<a id="api-table-7-tutorialactiontypes"></a>
<details>
<summary>tutorialActionTypes — usage and parameters</summary>

Advertise the stable custom requirement/action types your practice host handles. Pair each advertised type with testTutorialAction; standard requirement types already handled by the tutorial runtime do not need reimplementing.

```java
@Override public List<String> tutorialActionTypes() {
    return List.of("machine_mode");
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-7-testtutorialaction"></a>
<details>
<summary>testTutorialAction — usage and parameters</summary>

The argument supplies the authored type, target, and value. Test the current detached practice state and return false for unsupported requests. This example has one global mode; use action.target() as well when your type supports several named targets.

```java
@Override public boolean testTutorialAction(GuidedTutorial.Requirement action) {
    return "machine_mode".equals(action.type()) && action.value().equals(practiceMode);
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

For a semantic requirement such as a selected mode, advertise it and test actual sandbox state:

```java
@Override public List<String> tutorialActionTypes() { return List.of("mode_selected"); }
@Override public boolean testTutorialAction(GuidedTutorial.Requirement action) {
    return "mode_selected".equals(action.type()) && "mode".equals(action.target())
            && selectedMode.equals(action.value());
}
```

`selectedMode` is that practice instance's current stable mode ID. Its matching requirement is:

```json
{ "type": "mode_selected", "target": "mode", "value": "automatic" }
```

Use semantic predicates when a click alone is not proof the operation succeeded. If a closed panel retains its selected tab, require the panel to be open too rather than treating the retained selection as visible completion.

### Step State, Setup, and Demo Content

A prepared step restores `state`, applies `demo` content, then runs ordered `setup` actions. Implement `captureTutorialState/restoreTutorialState` for a detached snapshot of the practice screen. Keep it independent of the real host save.

`tutorialSetupTypes/applyTutorialSetup` adds a semantic setup, such as opening a particular tab. Generic setup supports click/scroll/type/key input and loading a schematic; captured `state` prepares exposed widget state separately. Setup clicks prepare a lesson; they do not satisfy a player's `clicked` requirement.

For example, put this array on a step whose practice screen already exposes `settings`:

```json
{ "setup": [{ "type": "click", "target": "settings", "value": "left" }] }
```

This is a field within the step object. Setup is replayed in order, allowing a later action to see a newly opened panel. `TutorialSetupQueue` supplies that frame-by-frame ordering for a custom player.

| Host authoring hook | Supply |
| --- | --- |
| [tutorialChoices(field, type, target)](#api-table-8-tutorialchoices-field-type-target) | Valid target/value choices for custom setup/action fields. |
| [tutorialHelp(field, type)](#api-table-8-tutorialhelp-field-type) | A plain-language explanation of those fields. |
| [tutorialDemoKeys](#api-table-8-tutorialdemokeys), [applyTutorialDemo](#api-table-8-applytutorialdemo) | Named practice-data groups and how to apply their entry arrays. |
| [tutorialTextFields](#api-table-8-tutorialtextfields) | Custom-painted text inputs by target ID, including their current values. |
| [tutorialCounters](#api-table-8-tutorialcounters), [tutorialCount](#api-table-8-tutorialcount) | Named quantities and their current values; return unknown for unsupported counters. |
| [tutorialSchematicRenderers](#api-table-8-tutorialschematicrenderers), [applyTutorialSchematic](#api-table-8-applytutorialschematic) | Named practice-scene renderers and how to display a supplied detached schematic. |

<a id="api-table-8-tutorialchoices-field-type-target"></a>
<details>
<summary>tutorialChoices(field, type, target) — usage and parameters</summary>

Return choices only for the field/type/target combinations you support. Value is the stable authored ID and label is readable editor text.

```java
@Override public List<TutorialChoice> tutorialChoices(String field, String type, String target) {
    return List.of(new TutorialChoice("automatic", "Automatic"));
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-tutorialhelp-field-type"></a>
<details>
<summary>tutorialHelp(field, type) — usage and parameters</summary>

Check the requested field/type and explain its target/value meaning; unknown capabilities should return an empty description.

```java
@Override public String tutorialHelp(String field, String type) {
    return "Choose the mode this practice step should require.";
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-tutorialdemokeys"></a>
<details>
<summary>tutorialDemoKeys — usage and parameters</summary>

Advertise your host-owned demo group keys. Do not collide with generic items/carried/data/text keys.

```java
@Override public List<String> tutorialDemoKeys() { return List.of("machines"); }
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-applytutorialdemo"></a>
<details>
<summary>applyTutorialDemo — usage and parameters</summary>

The predicate applies validated entries only to detached practice state. Return false for unsupported keys and report failed preparation instead of silently changing live data.

```java
@Override public boolean applyTutorialDemo(String key, JsonArray entries) {
    if (!"machines".equals(key)) return false;
    return applyPracticeMachines.test(entries);
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-tutorialtextfields"></a>
<details>
<summary>tutorialTextFields — usage and parameters</summary>

Map stable target IDs to the current text actually drawn by custom fields. The tutorial can then test text_equals/text_contains without depending on your widget implementation.

```java
@Override public Map<String, String> tutorialTextFields() {
    return Map.of("machine_name", currentDraftName);
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-tutorialcounters"></a>
<details>
<summary>tutorialCounters — usage and parameters</summary>

Declare stable counter IDs and readable labels; provide matching current values through tutorialCount.

```java
@Override public List<TutorialChoice> tutorialCounters() {
    return List.of(new TutorialChoice("machines", "Configured machines"));
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-tutorialcount"></a>
<details>
<summary>tutorialCount — usage and parameters</summary>

Read detached practice state. Return -1 for an unknown counter; zero means a real known empty quantity.

```java
@Override public int tutorialCount(String counter) {
    return "machines".equals(counter) ? practiceMachines.size() : -1;
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-tutorialschematicrenderers"></a>
<details>
<summary>tutorialSchematicRenderers — usage and parameters</summary>

Advertise the host’s supported detached scene destination IDs. A schematic setup selects this ID in its value.

```java
@Override public List<TutorialChoice> tutorialSchematicRenderers() {
    return List.of(new TutorialChoice("preview", "Machine preview"));
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

<a id="api-table-8-applytutorialschematic"></a>
<details>
<summary>applyTutorialSchematic — usage and parameters</summary>

The predicate constructs a detached preview from the supplied data. Return false for an unsupported renderer or failed scene; never place the practice blocks in the live world.

```java
@Override public boolean applyTutorialSchematic(TutorialSchematic schematic, String renderer) {
    if (!"preview".equals(renderer)) return false;
    return loadPracticeScene.test(schematic);
}
```

[Source](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/TutorialHost.java)

</details>

`TutorialDemo` supplies common item/slot setup. For example, this step field puts four iron ingots into slot 0 of the detached menu:

```json
{ "demo": { "items": [{ "slot": 0, "item": "minecraft:iron_ingot", "count": 4 }] } }
```

Use the practice menu's actual slot index. This prepares only its detached contents; it is not an item grant. The other generic demo keys are `carried`, `data`, and `text`. `TutorialDemoProviders.register` adds supported screen demo keys without modifying that screen's class. Its provider lists keys/choices, tests support, and applies only its own entries.

Practice schematics live under `data/yourmod/guided_tutorial_schematics/<path>.nbt`. `TutorialSchematic` contains detached blocks/entities and optional separately posed bodies. A `schematic` setup uses the schematic ID as `target` and a host renderer choice as `value`; the host builds a practice scene without placing it in the live world.

`TutorialSchematicProviders.register(id, provider)` lets an addon supply that renderer for supported screens. Choose renderer IDs which do not clash with the host's own choices. `TutorialData.clientSchematic(id)` resolves synchronized practice content and can return null if absent.

### Highlights, Bubbles, and Conditions

Highlights choose `both`, `spotlight`, or `outline`, with optional colour/padding. A named target wins over a fallback region. An anchored region uses a fraction of its named anchor so it follows a moving/resizing panel.

Bubble `side` can be automatic, above/below/left/right, or fixed. Position fractions and explicit `gui_width/gui_height` control placement/size independently of the text. Step overlay fields inherit from the tutorial overlay, then runtime defaults. `dim: false` disables dimming for that step.

`when` lists config conditions by owning mod, config type, dotted path, and expected value. Every condition must match for the step to appear. For example, inside a step:

```json
{ "when": [{ "mod": "yourmod", "type": "server", "path": "machines.enabled", "value": "true" }] }
```

The option must exist in your actual config. The player counts/advances through the shown steps; hidden steps are skipped in both directions. `TutorialProgress` exposes this shared requirement/advance model to a custom presentation.

### Launching, Catalogues, and History

Launch a manual lesson from your existing help action:

```java
boolean launched = GuidedTutorials.launch(currentScreen,
        ResourceLocation.fromNamespaceAndPath("yourmod", "settings"));
```

The boolean reports whether a compatible host/launcher could start it. Finishing, skipping, or closing returns to its origin. `replay(screen)` chooses a matching lesson; the runtime also supplies its replay key.

`TutorialLaunchers.register(id, launcher)` lets a catalogue start a lesson whose screen is not currently open. `supports` selects the lesson and `create` returns a detached screen built from its sandbox settings. Do not open a real server menu just to populate a catalogue preview.

`TutorialCatalog.entries(origin, scope)` lists title/screen/block, step count, state, follow-ups, and launchability. `TutorialCatalog.Scope.of("yourmod")` filters a mod's lessons; `TutorialCatalogPage` supplies a ready-made catalogue presentation. Preserve unlaunchable entries as unavailable where useful rather than presenting them as a successful launch.

`TutorialHistory` retains completion/skips for the connected player/world and revision. `seen(id, revision)` decides first-open eligibility; replay remains a deliberate action. `TutorialData.resetHistory(player, id)` is the server's explicit reset request, with null resetting all lessons for that player. Restrict reset commands according to your host's command policy.

`TutorialLayer`, `TutorialOverlay`, `TutorialPlayer`, `TutorialNavigation`, `TutorialTheme`, `TutorialScreenState`, `TutorialScreenProperties`, and `TutorialScreenContext` support custom playback/authoring tools. Use the public host/data boundary; runtime linking and optional implementation selection are managed by the library.

### Versioned Notices

For a packaged update notice, [VersionedPopups](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/tutorial/VersionedPopups.java) displays a resource once per player and exact registered version:

```java
VersionedPopups.register(
        ResourceLocation.fromNamespaceAndPath("yourmod", "notices/update.json"), version);
```

`version` is the owning mod's version string. Put the resource at `data/yourmod/notices/update.json` with `title`, a `body` array of text lines, and optional `button`:

```json
{ "title": "What's New", "body": ["New machine controls are available."], "button": "Continue" }
```

`TutorialPopups` coordinates eligible menu modals and busy guards; `TutorialNoticeScreen` supplies a one-button notice. Notice acknowledgement is independent of world tutorial progress. Register actual changed content under the intended version rather than clearing a player's history on each launch.

## Menu Targets and Config Controls

`menuconfig.MenuConfigTarget` describes a position and optional moving scope; its `STREAM_CODEC` and `MenuOpenHeader.encode/decode` share the menu's location header. Implement `MenuBackedBlockEntityTarget` on an existing menu so the server can identify the object that menu actually opened.

In a payload handler, resolve against that open menu:

```java
var target = MenuBackedBlockEntityResolver.resolveOpenMenu(
        context, requestedTarget, menuClass, blockEntityClass);
```

`context` is the NeoForge payload context and the class arguments are your supported menu/block entity types. Handle a missing result. A client-supplied position or class name alone must not select a different machine than the one the player opened.

`config.ConfigOptions` supplies a tree/options/matching view of registered config values by mod ID, config type, and dotted path. `ConditionalSetting.define` creates a setting only when its feature exists, retaining a safe fallback. `LinkedBooleanSettings.resolve` reconciles aliases while their parent can force the feature off. `ConfigScreenLabels.register(modId)` supplies readable fallback labels for your actual config entries.

`RegisteredItemCatalog` shares registry-backed picker choices with server ghost-slot validation. `item.EnchantmentItems` inspects stored enchantments without client tooltips; `TooltipItem`, `tooltip.TooltipComponents`, and `ColorEffectTooltip` add intended item descriptions/effect data. `CodePreview`, `MarkdownText`, and `RasterRectangles` supply their corresponding bounded client presentations. These controls display the current host schema; they do not authorize changing an unrelated config or item.

## Additional Render Extension Points

Register a physics-goggles HUD layer on the client through its library registry:

```java
PhysicsGogglesOverlayRegistry.register(layerId, ctx -> drawOverlay.accept(ctx));
```

`layerId` is your namespaced ID and `drawOverlay` uses the supplied graphics/player/level/optional target/scope/partial tick. Handle the absent target. `unregister` withdraws a layer; `registerOrReplace` is for an intended replacement under your own ID.

`WaypointSplineEditor` shares route drawing, picking, and hold-interact edits. Supply its `EditSink` to send a validated route edit request, set the current routes, and use each `EditPolicy` to constrain move/remove/branch/duplicate operations. `WaypointSplineRenderer` and `NavigationMapLines` draw the same authored geometry. Client picking is an edit request; the server still checks ownership and the permitted route change.

| Visual feature | APIs |
| --- | --- |
| Tinted model/preset shader | [GradientBakedModel](#api-gradientbakedmodel), [ColorEffectShader](#api-coloreffectshader), [ColorEffectShaderPreset](#api-coloreffectshaderpreset), [ColorEffectVertexConsumer](#api-coloreffectvertexconsumer). Derive a dedicated shader at reload and upload the current preset/time; preserve the source shader's geometry/alpha. |
| Animated fluid presentation | [FluidTankLayerLayout](#api-fluidtanklayerlayout), [FluidMotionInput](#api-fluidmotioninput), [DensityFluidMotion](#api-densityfluidmotion), [DensityFluidField](#api-densityfluidfield), [FluidSurfaceMotion](#api-fluidsurfacemotion). Retain motion/field state with the visual owner and reset when its contents/frame changes. |
| A display entity | [ContainedEntityRenderer](#api-containedentityrenderer) creates a presentation entity without spawning it into the live world. |
| Detached remote block preview | [ClientBlockEntitySnapshots](#api-clientblockentitysnapshots) retains source models by level/scope/position; clear it when the owning source/world changes. |
| Outline and plane handles | [WorldAreaOverlayRenderer](#api-worldareaoverlayrenderer), [HologramPlaneHandles](#api-hologramplanehandles), [HologramSnapGridRenderer](#api-hologramsnapgridrenderer). Use the same corners/plane for picking and painting. |
| Custom hologram presentation | [HologramProjectionFrame](#api-hologramprojectionframe), [HologramProjectionRenderer](#api-hologramprojectionrenderer), [HologramBlockModels](#api-hologramblockmodels), [HologramBlockEntityRenderer](#api-hologramblockentityrenderer), [HologramEntityRenderer](#api-hologramentityrenderer). Keep source snapshots, projection pose, and retained resources consistent. |
| Optional diagram presentation | [DiagramDataSource](#api-diagramdatasource), [DiagramForceData](#api-diagramforcedata), [DiagramRenderers](#api-diagramrenderers). Supply mass/force data; check backend availability before creating a renderer. |
| A covering client screen | Implement [WorldRenderControl.suppressWorldRendering](#api-worldrendercontrol) when the main world render can be skipped while simulation continues. |
| Shared visual observations | [EntityRenderRoleCache](#api-entityrenderrolecache), [ClientRenderFrame](#api-clientrenderframe), and [ClientParticleBudget](#api-clientparticlebudget) retain bounded observations under their correct owner/frame. |

<a id="api-gradientbakedmodel"></a>
<details>
<summary>GradientBakedModel — usage and parameters</summary>

The wrapper retains original geometry/texture, applies the weighted gradient along the selected model axis, and uses start/end in that model frame. Install during baking; do not rebuild the wrapper every rendered frame.

```java
BakedModel tinted = new GradientBakedModel(original, sprite,
        Direction.Axis.Y, 0, 1, gradient);
```

Calls and parameter types (`client.render`):

```text
GradientBakedModel(BakedModel model, ResourceLocation texture, Direction.Axis axis, float start, float end, WeightedColorGradient gradient)
List<BakedQuad> getQuads(@Nullable BlockState state, @Nullable Direction side, RandomSource random)
List<BakedQuad> getQuads(@Nullable BlockState state, @Nullable Direction side, RandomSource random, ModelData data, @Nullable RenderType layer)
List<BakedModel> getRenderPasses(ItemStack stack, boolean fabulous)
BakedModel applyTransform(ItemDisplayContext ctx, PoseStack pose, boolean leftHand)
```

[Source: GradientBakedModel.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/GradientBakedModel.java)

</details>

<a id="api-coloreffectshader"></a>
<details>
<summary>ColorEffectShader — usage and parameters</summary>

Run in the client shader/resource reload path and handle IOException. Source and derived IDs must be distinct intended resources; format must match emitted vertices. Keep/close the resulting ShaderInstance through the owner’s normal resource lifecycle.

```java
var shader = ColorEffectShader.createPreset(resources, sourceShaderId,
        derivedShaderId, vertexFormat);
```

Calls and parameter types (`client.render`):

```text
static VertexFormat withTint(VertexFormat base)
static ShaderInstance create(ResourceProvider resources, ResourceLocation source, ResourceLocation id, VertexFormat format) throws IOException
static ShaderInstance createPreset(ResourceProvider resources, ResourceLocation source, ResourceLocation id, VertexFormat format) throws IOException
static String transform(String source, String suffix, ResourceLocation id)
```

[Source: ColorEffectShader.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ColorEffectShader.java)

</details>

<a id="api-coloreffectshaderpreset"></a>
<details>
<summary>ColorEffectShaderPreset — usage and parameters</summary>

The shader must have been derived with preset support. Pass the immutable ColorEffectPreset and a consistent animation clock. `upload` supplies the same uniforms to a custom UniformWriter.

```java
ColorEffectShaderPreset.apply(shader, preset, animationTime);
```

Calls and parameter types (`client.render`):

```text
static void apply(ShaderInstance shader, ColorEffectPreset preset, double time)
static void upload(ColorEffectPreset preset, double time, UniformWriter uniforms)
static String transform(String source, String suffix, ResourceLocation id)
UniformWriter.void set(String name, float... values)
```

[Source: ColorEffectShaderPreset.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ColorEffectShaderPreset.java)

</details>

<a id="api-coloreffectvertexconsumer"></a>
<details>
<summary>ColorEffectVertexConsumer — usage and parameters</summary>

The delegate is the real target buffer; progress computes each vertex’s local normalized gradient position. shaderTint selects the shader-aware path. Emit a complete matching vertex format; the wrapper does not create an unrelated draw pass.

```java
var tinted = new ColorEffectVertexConsumer(vertices, preset, time, progress, shaderTint);
emit.accept(tinted);
```

Calls and parameter types (`client.render`):

```text
static Progress localProgress(Matrix4fc transform, Progress local)
ColorEffectVertexConsumer(VertexConsumer delegate, ColorEffectPreset preset, double time, Progress progress, boolean shaderTint)
ColorEffectVertexConsumer(VertexConsumer delegate, ColorEffectPreset preset, double time, Progress progress, boolean shaderTint, boolean textureProgress)
static ColorEffectVertexConsumer shaderProgress(VertexConsumer delegate, Progress progress)
VertexConsumer addVertex(float x, float y, float z)
VertexConsumer setColor(int red, int green, int blue, int alpha)
VertexConsumer setUv(float u, float v)
VertexConsumer setUv1(int u, int v)
VertexConsumer setUv2(int u, int v)
VertexConsumer setNormal(float x, float y, float z)
Progress.float sample(float x, float y, float z)
```

[Source: ColorEffectVertexConsumer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ColorEffectVertexConsumer.java)

</details>

<a id="api-fluidtanklayerlayout"></a>
<details>
<summary>FluidTankLayerLayout — usage and parameters</summary>

Handler is the physical fluid snapshot/view, capacity is the shared long total, and fillFraction is the animated normalized fill. Each layer returns fluid plus bottom/top in the same visual volume.

```java
var layers = FluidTankLayerLayout.layout(handler, sharedCapacity, fillFraction);
```

Calls and parameter types (`client.render`):

```text
static List<Layer> layout(IFluidHandler storage, long capacity, float fillFraction)
record Layer(FluidStack fluid, double bottom, double top)
```

[Source: FluidTankLayerLayout.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/FluidTankLayerLayout.java)

</details>

<a id="api-fluidmotioninput"></a>
<details>
<summary>FluidMotionInput — usage and parameters</summary>

Supply the current render transforms and camera world position. The boolean distinguishes GUI rendering; time uses one consistent animation clock. Feed this detached observation to the retained fluid motion model.

```java
var input = FluidMotionInput.capture(modelView, cameraRotation,
        cameraPosition, gui, animationTime);
```

Calls and parameter types (`client.render`):

```text
record FluidMotionInput(double x, double y, double z, float upX, float upY, float upZ, float rotationX, float rotationY, float rotationZ, float rotationW, double time)
Vector3f up()
Quaternionf rotation()
static FluidMotionInput capture(Matrix4fc modelView, Quaternionfc cameraRotation, Vec3 cameraPosition, boolean gui, double time)
```

[Source: FluidMotionInput.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/FluidMotionInput.java)

</details>

<a id="api-densityfluidmotion"></a>
<details>
<summary>DensityFluidMotion — usage and parameters</summary>

Retain one DensityFluidMotion for the fluid owner. Input is FluidMotionInput; the result contains local up, waves, and mixing. Reusing it preserves inertia between frames rather than resetting motion every draw.

```java
var frame = motion.update(input);
```

Calls and parameter types (`client.render`):

```text
Frame update(Vector3fc target, Vector3fc position, double time)
Frame update(Vector3fc target, Vector3fc position, Quaternionfc orientation, double time)
Frame update(FluidMotionInput input)
float restProgress()
record Frame(float upX, float upY, float upZ, float waveX, float waveZ, float mixing)
```

[Source: DensityFluidMotion.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/DensityFluidMotion.java)

</details>

<a id="api-densityfluidfield"></a>
<details>
<summary>DensityFluidField — usage and parameters</summary>

Bounds/coordinates share the local volume; palette carries amount/density. Retain field while that volume/palette remains compatible, update with DensityFluidMotion.Frame and time, and sample with normalized alpha.

```java
var field = new DensityFluidField(bounds, fillFraction, palette);
field.update(motionFrame, time);
int color = field.sample(x, y, z, alpha);
```

Calls and parameter types (`client.render`):

```text
DensityFluidField(AABB bounds, float fill, DensityColorPalette palette)
boolean update(DensityFluidMotion.Frame frame, double time)
boolean settled()
int sample(double px, double py, double pz, float alpha)
int samplePalette(double px, double py, double pz)
int sampleSurface(double px, double py, double pz)
double fraction(int color)
```

[Source: DensityFluidField.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/DensityFluidField.java)

</details>

<a id="api-fluidsurfacemotion"></a>
<details>
<summary>FluidSurfaceMotion — usage and parameters</summary>

Retain motion per tank. Matrices/vectors describe the current view-to-local frame, time is the consistent animation clock, and returned up lags/settles instead of snapping through a moving container’s orientation.

```java
Vector3f targetUp = FluidSurfaceMotion.localUp(modelView, viewUp);
Vector3f shownUp = motion.update(targetUp, time);
```

Calls and parameter types (`client.render`):

```text
static Vector3f localUp(Matrix4fc modelView, Vector3fc viewUp)
Vector3f update(Vector3fc target, double time)
```

[Source: FluidSurfaceMotion.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/FluidSurfaceMotion.java)

</details>

<a id="api-containedentityrenderer"></a>
<details>
<summary>ContainedEntityRenderer — usage and parameters</summary>

Retain the renderer with the presentation. Age is ticks, yaw is its displayed rotation, and pose/light belong to the current draw. It creates a display entity without spawning it into the level.

```java
var mob = new ContainedEntityRenderer<>(EntityType.PIG);
mob.render(level, ageTicks, partialTick, yaw, poses, buffers, light);
```

Calls and parameter types (`client.render`):

```text
ContainedEntityRenderer(EntityType<T> type)
ContainedEntityRenderer(EntityType<T> type, Consumer<? super T> setup)
void render(Level level, int age, float partialTicks, float yaw, PoseStack poses, MultiBufferSource buffers, int light)
```

[Source: ContainedEntityRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ContainedEntityRenderer.java)

</details>

<a id="api-clientblockentitysnapshots"></a>
<details>
<summary>ClientBlockEntitySnapshots — usage and parameters</summary>

Retain ClientBlockEntitySnapshots<B> with the remote view. The tuple identifies the source and supplier constructs a compatible detached B on a miss. Clear after source/world removal; do not treat the preview as the authoritative live machine.

```java
BlockEntity preview = snapshots.resolve(level, scope, pos, createPreview);
```

Calls and parameter types (`client.render`):

```text
B resolve(Level next, UUID subLevelId, BlockPos pos, Supplier<B> factory)
void clear()
```

[Source: ClientBlockEntitySnapshots.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ClientBlockEntitySnapshots.java)

</details>

<a id="api-worldareaoverlayrenderer"></a>
<details>
<summary>WorldAreaOverlayRenderer — usage and parameters</summary>

The eight corners and ray endpoints share the world/caller frame. Colours are normalized RGB/alpha. Draw edges with the same corners so the picked face matches the displayed volume.

```java
var hit = WorldAreaOverlayRenderer.hitFace(corners, eye, rayEnd);
WorldAreaOverlayRenderer.walls(poses, vertices, corners, 0.2F, 0.6F, 1, 0.2F);
```

Calls and parameter types (`client.render`):

```text
static Hit hitFace(Vec3[] corners, Vec3 eye, Vec3 end)
static void walls(PoseStack pose, VertexConsumer consumer, Vec3[] corners, float red, float green, float blue, float alpha)
static void edges(PoseStack pose, VertexConsumer consumer, Vec3[] corners, float red, float green, float blue)
record Hit(Direction face, double distance)
```

[Source: WorldAreaOverlayRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/WorldAreaOverlayRenderer.java)

</details>

<a id="api-hologramplanehandles"></a>
<details>
<summary>HologramPlaneHandles — usage and parameters</summary>

Plane is the owner’s saved placement, selectedHandle may be null, and viewer uses the plane’s world frame. This draws edit handles only; normal canvas content is rendered separately.

```java
HologramPlaneHandles.render(plane, poses, buffers, selectedHandle, viewer);
```

Calls and parameter types (`client.render`):

```text
static void render(HologramPlane plane, PoseStack poses, MultiBufferSource buffers, @Nullable HologramPlane.Handle selected)
static Vec3 moveOrigin(HologramPlane plane, Vec3 viewer)
static void render(HologramPlane plane, PoseStack poses, MultiBufferSource buffers, @Nullable HologramPlane.Handle selected, Vec3 viewer)
public static final double MOVE_OFFSET
```

[Source: HologramPlaneHandles.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramPlaneHandles.java)

</details>

<a id="api-hologramsnapgridrenderer"></a>
<details>
<summary>HologramSnapGridRenderer — usage and parameters</summary>

Focus is the current editing point in the intended world frame. Invoke during the owning world render pass and keep the grid’s placement aligned with the same snapping policy used for accepted plane edits.

```java
HologramSnapGridRenderer.render(focus, poses, buffers);
```

Calls and parameter types (`client.render`):

```text
static void render(Vec3 focus, PoseStack poses, MultiBufferSource buffers)
```

[Source: HologramSnapGridRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramSnapGridRenderer.java)

</details>

<a id="api-hologramprojectionframe"></a>
<details>
<summary>HologramProjectionFrame — usage and parameters</summary>

Target is the displayed miniature origin, rotation a Quaternionf, scale a Vec3, and sourceOrigin the source-world reference point. Optional alignment methods retain consistent source heading/up; use this frame for all projected components.

```java
var frame = new HologramProjectionFrame(target, rotation, scale, sourceOrigin)
        .lockWorldUp();
```

Calls and parameter types (`client.render`):

```text
record HologramProjectionFrame(Vec3 target, Quaternionf orientation, Vec3 scale, Vec3 origin)
HologramProjectionFrame alignSource(Quaternionfc referenceOrientation)
HologramProjectionFrame alignSourceHeading(Quaternionfc referenceOrientation)
HologramProjectionFrame lockWorldUp()
Matrix4f blockTransform(Vec3i renderOrigin, SubLevelClientRenderApi.WorldFrame source)
```

[Source: HologramProjectionFrame.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramProjectionFrame.java)

</details>

<a id="api-hologramprojectionrenderer"></a>
<details>
<summary>HologramProjectionRenderer — usage and parameters</summary>

Retain the renderer and close it on removal. Chunks are detached HologramChunk observations and generation changes when source geometry changes. Reusing the generation lets it retain GPU geometry rather than upload every frame.

```java
projection.render(poses, buffers, sourceOrigin, chunks, generation);
```

Calls and parameter types (`client.render`):

```text
HologramProjectionRenderer()
HologramProjectionRenderer(java.util.UUID sourceBody)
HologramProjectionRenderer(java.util.UUID sourceBody, boolean liveModelData)
static HologramProjectionRenderer baseModels()
static HologramProjectionRenderer retainedModels(java.util.UUID sourceBody)
static HologramProjectionRenderer staticModels(java.util.UUID sourceBody)
static void clearColorCache()
void render(PoseStack poses, Vec3 origin, Collection<HologramChunk> chunks, long generation)
void render(PoseStack poses, MultiBufferSource buffers, Vec3 origin, Collection<HologramChunk> chunks, long generation)
void render(PoseStack poses, MultiBufferSource buffers, Vec3 origin, Collection<HologramChunk> chunks, long generation, HologramResolution resolution)
void close()
```

[Source: HologramProjectionRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramProjectionRenderer.java)

</details>

<a id="api-hologramblockmodels"></a>
<details>
<summary>HologramBlockModels — usage and parameters</summary>

Use when drawing a detached tank appearance where open connection faces need its shared hologram normalization. `opaque(state, view, pos)` queries presentation occlusion against the supplied snapshot view, not arbitrary missing world chunks.

```java
BlockState previewState = HologramBlockModels.closedTank(originalState);
```

Calls and parameter types (`client.render`):

```text
static BlockState closedTank(BlockState state)
static boolean opaque(BlockState state, net.minecraft.world.level.BlockGetter level, net.minecraft.core.BlockPos pos)
```

[Source: HologramBlockModels.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramBlockModels.java)

</details>

<a id="api-hologramblockentityrenderer"></a>
<details>
<summary>HologramBlockEntityRenderer — usage and parameters</summary>

Create with a partial-tick-to-HologramProjectionFrame function and optional supported-entity predicate/animation flag. Chunks are detached observations. Bracket a complete frame and close the retained renderer when its owner disappears.

```java
entities.beginFrame();
entities.render(poses, buffers, origin, chunks, sourceBodyId, partialTick);
entities.endFrame();
```

Calls and parameter types (`client.render`):

```text
HologramBlockEntityRenderer(Function<Float, HologramProjectionFrame> frame)
HologramBlockEntityRenderer(Function<Float, HologramProjectionFrame> frame, java.util.function.Predicate<BlockEntity> allowed)
HologramBlockEntityRenderer(Function<Float, HologramProjectionFrame> frame, java.util.function.Predicate<BlockEntity> allowed, boolean animated)
void beginFrame()
void endFrame()
void render(PoseStack poses, MultiBufferSource buffers, Vec3 origin, Collection<HologramChunk> chunks, UUID body, float partialTick)
void close()
```

[Source: HologramBlockEntityRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramBlockEntityRenderer.java)

</details>

<a id="api-hologramentityrenderer"></a>
<details>
<summary>HologramEntityRenderer — usage and parameters</summary>

Retain the renderer; snapshots are HologramEntity values, not live server entities. Origin/pose define the miniature frame and partialTick animates it. Clear on source/world changes.

```java
entities.render(poses, buffers, origin, snapshots, partialTick);
```

Calls and parameter types (`client.render`):

```text
void render(PoseStack poses, MultiBufferSource buffers, Vec3 origin, List<HologramEntity> snapshots, float partialTicks)
void render(PoseStack poses, MultiBufferSource buffers, Vec3 origin, List<HologramEntity> snapshots, float partialTicks, java.util.function.Predicate<Entity> visible)
void render(PoseStack poses, MultiBufferSource buffers, Vec3 origin, List<HologramEntity> snapshots, float partialTicks, BiPredicate<HologramEntity, Entity> visible)
void clear()
```

[Source: HologramEntityRenderer.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/HologramEntityRenderer.java)

</details>

<a id="api-diagramdatasource"></a>
<details>
<summary>DiagramDataSource — usage and parameters</summary>

Implement on your existing detached diagram data. Mass is physical mass and each force sample uses the frame expected by that hosted diagram. Capture on the owner thread before rendering rather than exposing a mutable physics body.

```java
@Override public double mass() { return massKg; }
@Override public List<? extends DiagramForceData> forces() { return forceSamples; }
```

Calls and parameter types (`client.render`):

```text
public interface DiagramDataSource
double mass()
List<? extends DiagramForceData> forces()
```

[Source: DiagramDataSource.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/DiagramDataSource.java)

</details>

<a id="api-diagramforcedata"></a>
<details>
<summary>DiagramForceData — usage and parameters</summary>

Each sample implements group ID, point XYZ, and force XYZ. Supply position/force in the diagram’s shared frame and consistent physical units; groupId names its visual grouping, not another independent actuator.

```java
Vec3 force = new Vec3(sample.forceX(), sample.forceY(), sample.forceZ());
Vec3 point = new Vec3(sample.pointX(), sample.pointY(), sample.pointZ());
```

Calls and parameter types (`client.render`):

```text
public interface DiagramForceData
ResourceLocation groupId()
double pointX()
double pointY()
double pointZ()
double forceX()
double forceY()
double forceZ()
```

[Source: DiagramForceData.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/DiagramForceData.java)

</details>

<a id="api-diagramrenderers"></a>
<details>
<summary>DiagramRenderers — usage and parameters</summary>

Retain the created DiagramRenderer with the screen instead of creating it each frame; this block shows its acquisition/use calls. Data implements DiagramDataSource, bodyId selects the viewed craft, and the installed optional backend handles presentation. Close on removal.

```java
if (DiagramRenderers.isAvailable()) {
    var diagram = DiagramRenderers.create();
    diagram.render(graphics, x, y, width, height, mouseX, mouseY, partialTick, bodyId, data);
}
```

Calls and parameter types (`client.render`):

```text
static boolean isAvailable()
static DiagramRenderer create()
static void register(Supplier<DiagramRenderer> val)
```

[Source: DiagramRenderers.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/DiagramRenderers.java)

</details>

<a id="api-worldrendercontrol"></a>
<details>
<summary>WorldRenderControl — usage and parameters</summary>

Implement on an existing client screen. Return true only while its content fully covers the main world view; this suppresses drawing without pausing simulation. Restore false when the view is exposed.

```java
@Override public boolean suppressWorldRendering() { return fullyCovered; }
```

Calls and parameter types (`client.render`):

```text
public interface WorldRenderControl
boolean suppressWorldRendering()
static boolean shouldRenderWorld(boolean requested, Object screen)
```

[Source: WorldRenderControl.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/WorldRenderControl.java)

</details>

<a id="api-entityrenderrolecache"></a>
<details>
<summary>EntityRenderRoleCache — usage and parameters</summary>

The predicate derives one visual role per living entity. Retain the cache and invalidate an entity when its relevant role changes; clear it on owner/world changes.

```java
var roles = new EntityRenderRoleCache(isSpecialWearer);
boolean special = roles.get(renderedEntity);
```

Calls and parameter types (`client.render`):

```text
EntityRenderRoleCache(Predicate<LivingEntity> query)
boolean get(LivingEntity rendered)
void invalidate(LivingEntity rendered)
void clear()
```

[Source: EntityRenderRoleCache.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/EntityRenderRoleCache.java)

</details>

<a id="api-clientrenderframe"></a>
<details>
<summary>ClientRenderFrame — usage and parameters</summary>

Read inside the active client draw. Use the shared frame identifier for per-frame demand/cache keys, not as game time or a saved revision. The library advances it through its render event lifecycle.

```java
long frameId = ClientRenderFrame.current();
```

Calls and parameter types (`client.render`):

```text
static long current()
static void beginFrame(RenderFrameEvent.Pre event)
```

[Source: ClientRenderFrame.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ClientRenderFrame.java)

</details>

<a id="api-clientparticlebudget"></a>
<details>
<summary>ClientParticleBudget — usage and parameters</summary>

Create with maximum active and maximum new particles per tick. After acquisition, arrange `release(level)` when that particle is removed, including early failure. Retain one budget for the intended emitter family rather than one fresh budget per spawn.

```java
if (budget.tryAcquire(level)) {
    spawnParticle.run();
}
```

Calls and parameter types (`client.render`):

```text
ClientParticleBudget(int maxActive, int maxSpawnsPerTick)
boolean tryAcquire(ClientLevel level)
void release(ClientLevel level)
```

[Source: ClientParticleBudget.java](../src/main/java/com/rieno/gadgetsandgizmos/lib/client/render/ClientParticleBudget.java)

</details>

`SurfaceHologramSampler` and `HologramFaceVisibility` capture exposed terrain geometry into `HologramChunk`. `WorldSurvey` retains the wider detached terrain/body/entity observations; neither includes an editable copy of the real inventory.

`TutorialChoice`, `TutorialKeys`, `TutorialScreenConditions`, and `TutorialSlot` complete the guided tutorial authoring boundary: readable choices, explicit input chords, shared visible/state tests, and detached slot data. `tutorial.TutorialNoticeLayout` fits wrapped notice text/buttons to the available GUI. Runtime selection, isolation mixins, shader compatibility adapters, and graphics-backend hooks remain managed implementation details.

[Wiki Home](README.md)
