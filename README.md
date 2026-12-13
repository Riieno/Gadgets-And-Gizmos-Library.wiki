# Gadgets & Gizmos Library Wiki

The `Gadgets & Gizmos Library` provides shared APIs for Minecraft `1.21.1` NeoForge mods.
Use these APIs to add functionality to your own mod, or add support for Gadgets & Gizmos and other mods using the library.

Create, Sable, and Simulated are optional. Only install them when the feature you are using needs them.

## Wiki Pages

| Page | What it covers |
| --- | --- |
| [Getting Started](getting-started.md) | Setup, API packages, registration, ownership, lifecycle, and shared utility contracts. |
| [Tablet](tablet.md) | Apps, Reader mode, bindings, UI state, inventory controls, entitlements, launcher styling, and wireless device ownership. |
| [Graphs](graphs.md) | Nodes, schemas, services, editing, collaboration, runtime streams, observation, functions, export, and Named Events. |
| [Scripting](scripting.md) | Device bindings, calls, sessions, ports, files/media, source editing, terminals, and networking. |
| [UI](ui.md) | Controls, displays/widgets, rendering, colour/particles, holograms, plots, media/sound, guided tutorials, and menu targets. |
| [Storage](storage.md) | Resource handlers/transfers, networks, stock targets, FE, item data, saved documents, databases, and synchronization. |
| [Machines](machines.md) | Discovery, controller/provider contracts, analogue inputs, data ports, compute, embedded components, workers, and signals. |
| [World](world.md) | Coordinates, permissions, cameras, SCM controls, navigation, docking/traffic/logistics, chat, seats, and zipline extensions. |

The examples show the relevant calls or methods to add to your existing code. Each section explains the variables, where it runs, and what the host supplies.

This wiki follows the experimental library, including local changes. The current artifact is `gadgets-and-gizmos-lib-V2.2.2.jar`, for Java `21` and NeoForge `21.1.228`.

## Find an Extension Point

| I want to add... | Go to |
| --- | --- |
| A tablet app or target-selection action | [App Registration](tablet.md#app-registration), [Reader Mode](tablet.md#reader-mode). |
| A graph node and its editor settings | [Adding a Node](graphs.md#adding-a-node), [Node Presentation and Dynamic Schemas](graphs.md#node-presentation-and-dynamic-schemas). |
| My machine's control/data surface | [Direct Controls](machines.md#direct-controls), [Data Ports](machines.md#data-ports), [Provider Contracts](machines.md#thrust-direction-and-provider-contracts). |
| A display source or interactive widget surface | [Display Sources](ui.md#display-sources), [Frames, Widgets, and Picking](ui.md#display-frames-widgets-and-picking). |
| Guided tutorials for my screen | [Guided Tutorials](ui.md#guided-tutorials), [Screen Identity](ui.md#screen-identity-and-targets), [Interactive Steps](ui.md#interactive-steps-and-requirements). |
| Lua calls or a computer host | [Device Bindings](scripting.md#device-bindings), [Session Contracts](scripting.md#session-and-engine-contracts). |
| Storage or power support | [Storage Adapters](storage.md#storage-adapters), [FE Networks](storage.md#fe-networks-and-electrical-contracts). |
| Worker requests, storage endpoints, or recipes | [Worker Requests](machines.md#worker-requests-and-endpoints), [Recipes and Processing](machines.md#worker-recipes-processing-and-movement). |
| SCM actuators, navigation modes, or docking | [Ship Control Extensions](world.md#ship-control-extensions), [SCM Modes](world.md#scm-modes-maps-and-additional-forces), [Docking](world.md#docking-traffic-and-logistics). |
| A camera or remote control surface | [Cameras](world.md#cameras-and-raycasts), [Remote Sessions](world.md#camera-settings-tracking-and-remote-sessions). |
| Model layers, effects, audio, or plots | [Block and Item Presentations](ui.md#block-and-item-presentations), [Effects](ui.md#colour-effects-particles-and-exhaust), [Media and Sound](ui.md#media-playback-and-sound), [Plots](ui.md#holograms-terrain-and-plots). |

The scope is the library's usable API contracts and features. Integration adapters for other mods and internal runtime/loading hooks are outside these guides. Each feature stays on one page, with a contents list and links to related host contracts.

Select an API name in a table to jump to its collapsed usage entry. Expand it for a short example, parameters, callable signatures, and a source link. Entries are closed by default.
