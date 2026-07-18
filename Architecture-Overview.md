# Architecture Overview

This page covers the project structure, architectural layers, module dependencies, and the core infrastructure of wiRedPanda.

---

## Project Structure

```text
wiRedPanda/
├── App/                                    # All application source code
│   ├── Main.cpp                            #   Entry point
│   ├── Core/                               #   Central infrastructure
│   │   ├── Application.cpp/h               #     Custom QApplication (exception handling)
│   │   ├── Common.cpp/h                    #     Logging, Pandaception error type, helper macros
│   │   ├── Constants.h                     #     Shared constants (e.g. grid size)
│   │   ├── Enums.cpp/h                     #     Central enums (ElementType, Status, etc.)
│   │   ├── ExerciseTourResources.cpp/h     #     Discovers/merges built-in + user + AppData Exercise/Tour files
│   │   ├── ItemWithId.h                    #     Base with stable numeric identity
│   │   ├── MimeTypes.h                     #     MIME type constants for drag-and-drop
│   │   ├── Priorities.h                    #     Topological sorting and update priorities
│   │   ├── SentryHelpers.h                 #     Crash reporting helpers
│   │   ├── Settings.cpp/h                  #     Persistent settings management
│   │   ├── StatusOps.h                     #     Four-state logic operations
│   │   ├── StepEngineCore.h                #     Shared step-sequencer base for ExerciseEngine/TourEngine
│   │   ├── ThemeManager.cpp/h              #     Theme system (light/dark/system)
│   │   └── UpdateChecker.cpp/h             #     GitHub release update notifications
│   ├── Element/                            #   Logic elements and element factory
│   │   ├── GraphicElement.cpp/h            #     Abstract base class for all elements
│   │   ├── GraphicElementInput.cpp/h       #     Abstract base for user-interactive inputs
│   │   ├── GraphicElementSerializer.cpp/h  #     Serialization helpers
│   │   ├── ElementAppearance.cpp/h         #     Owns pixmap/SVG appearance and selection paint
│   │   ├── ElementOrientation.cpp/h        #     Owns rotation angle and flip state
│   │   ├── ElementPorts.cpp/h              #     Owns input/output port vectors and their lifecycle
│   │   ├── ElementSimState.cpp/h           #     Per-element simulation runtime state
│   │   ├── ElementFactory.cpp/h            #     Factory singleton
│   │   ├── ElementInfo.h                   #     Self-registration template
│   │   ├── ElementLabel.cpp/h              #     In-scene element label
│   │   ├── ElementMetadata.cpp/h           #     Element metadata and capabilities
│   │   ├── PropertyDescriptor.h            #     Property system
│   │   ├── IC.cpp/h                        #     Integrated circuit (sub-circuit) element
│   │   ├── ICLoader.cpp/h                  #     Loads an IC's sub-circuit from file or embedded blob
│   │   ├── ICRenderer.cpp/h                #     Draws an IC's body and builds its cached pixmaps
│   │   ├── ICSimulation.cpp/h              #     Builds and runs an IC's internal simulation graph
│   │   ├── ICPreviewPopup.cpp/h            #     Hover popup previewing an IC's internal circuit
│   │   └── GraphicElements/                #     31 concrete element implementations
│   ├── Simulation/                         #   Simulation engine
│   │   ├── Simulation.cpp/h                #     Main simulation loop
│   │   ├── SimulationBlocker.cpp/h         #     Pause mechanism
│   │   └── SimulationThrottleDisabler.cpp/h #    Disables visual throttle for tests
│   ├── Wiring/                             #   Ports and wire connections
│   │   ├── Port.cpp/h                      #     Port base class, plus InputPort/OutputPort
│   │   ├── Connection.cpp/h                #     Wire connecting an OutputPort to an InputPort
│   │   └── ConnectionSerializer.cpp/h      #     Connection save/load
│   ├── Scene/                              #   Graphics scene, undo/redo, workspace
│   │   ├── Scene.cpp/h                     #     Main QGraphicsScene
│   │   ├── Commands.cpp/h                  #     Undo/redo commands
│   │   ├── Workspace.cpp/h                 #     Workspace management
│   │   ├── ClipboardManager.cpp/h          #     Copy/paste
│   │   ├── ConnectionManager.cpp/h         #     Connection creation
│   │   ├── GraphicsView.cpp/h              #     Custom QGraphicsView (zoom, pan)
│   │   ├── ICRegistry.cpp/h                #     Central IC registry (monitors .panda files)
│   │   ├── InlineLabelEditor.cpp/h         #     In-place element label rename/edit
│   │   ├── PortHoverLabel.cpp/h            #     Hover callout showing a connected port's label
│   │   ├── PropertyShortcutHandler.cpp/h   #     Keyboard shortcuts for element properties
│   │   ├── SceneDropHandler.cpp/h          #     Decodes drag-and-drop payloads onto the scene
│   │   ├── SceneInteraction.cpp/h          #     Mouse-event handling (drag, selection, context menu)
│   │   ├── SceneItemRegistry.cpp/h         #     Per-scene element-ID registry (for undo/redo references)
│   │   └── VisibilityManager.cpp/h         #     Element visibility control
│   ├── IO/                                 #   File serialization
│   │   ├── Serialization.cpp/h             #     .panda format
│   │   ├── SerializationContext.h          #     Deserialization context (port ID map)
│   │   ├── VersionInfo.h                   #     File format version predicates
│   │   ├── ExternalFilePath.h              #     External-file path handling
│   │   ├── FileUtils.h                     #     File utility helpers
│   │   └── RecentFiles.cpp/h               #     Recent files tracking
│   ├── UI/                                 #   MainWindow, dialogs, toolbars
│   │   ├── MainWindow.cpp/h                #     Main window
│   │   ├── ElementPalette.cpp/h            #     Element palette (category tabs + search)
│   │   ├── ElementEditor.cpp/h             #     Property editor
│   │   ├── ElementTabNavigator.cpp/h       #     Tab navigation for element selection
│   │   ├── ElementContextMenu.cpp/h        #     Right-click context menu
│   │   ├── CircuitExporter.cpp/h           #     Image/PDF export
│   │   ├── ExportController.cpp/h          #     Export workflow orchestration
│   │   ├── FileDialogProvider.cpp/h        #     Testable file dialog abstraction
│   │   ├── ICController.cpp/h              #     IC embed/extract workflow orchestration
│   │   ├── ICDropZone.cpp/h                #     Drag-and-drop target for IC files
│   │   ├── LabeledSlider.cpp/h             #     Slider with label (e.g., clock phase)
│   │   ├── LengthDialog.cpp/h              #     Dialog for resizable elements
│   │   ├── ClockDialog.cpp/h               #     Clock configuration dialog
│   │   ├── ClockDialogUI.cpp/h             #     Clock dialog UI layout
│   │   ├── ElementEditorUI.cpp/h           #     Property editor UI layout
│   │   ├── LengthDialogUI.cpp/h            #     Length dialog UI layout
│   │   ├── LanguageManager.cpp/h           #     Language management
│   │   ├── MainWindowUI.cpp/h              #     Main window UI layout
│   │   ├── MinimapWidget.cpp/h             #     Draggable/resizable canvas overview widget
│   │   ├── SceneUiBinder.cpp/h             #     Binds the active tab's Scene into shared MainWindow chrome
│   │   ├── SelectionCapabilities.cpp/h     #     Selection state and capabilities
│   │   ├── TrashButton.cpp/h               #     Delete button for selected elements
│   │   ├── UpdateController.cpp/h          #     Update-check workflow orchestration
│   │   └── WorkspaceManager.cpp/h          #     Multi-tab workspace lifecycle management
│   ├── CodeGen/                            #   Arduino & SystemVerilog export
│   │   ├── ArduinoCodeGen.cpp/h            #     Arduino/C code generation
│   │   ├── CodeGenUtils.h                  #     Shared code generation utilities
│   │   └── SystemVerilogCodeGen.cpp/h      #     SystemVerilog HDL
│   ├── BeWavedDolphin/                     #   Waveform viewer/editor
│   │   ├── BeWavedDolphin.cpp/h            #     Main tool window
│   │   ├── BeWavedDolphinUI.cpp/h          #     UI layout
│   │   ├── DolphinClipboard.cpp/h          #     Copy/paste for waveform cells
│   │   ├── DolphinCommands.cpp/h           #     Undo/redo commands for waveform edits
│   │   ├── DolphinEdits.cpp/h              #     Waveform cell edit operations
│   │   ├── DolphinExporter.cpp/h           #     PDF/PNG/text export
│   │   ├── DolphinFile.cpp/h               #     Waveform file open/save workflow
│   │   ├── DolphinModelBuilder.cpp/h       #     Builds the signal table from a simulation run
│   │   ├── DolphinZoom.cpp/h               #     Waveform view zoom handling
│   │   ├── WaveformSimulator.cpp/h         #     Drives the circuit simulation used to fill the waveform
│   │   ├── WaveformView.cpp/h              #     Waveform rendering
│   │   ├── SignalModel.cpp/h               #     Signal data model
│   │   ├── SignalDelegate.cpp/h            #     Item delegate for signal cells
│   │   └── Serializer.cpp/h               #     Waveform save/load
│   ├── Exercise/                           #   Circuit-challenge Exercise system
│   │   ├── ExerciseEngine.cpp/h            #     Loads and drives an exercise's step sequence
│   │   ├── ExerciseOverlay.cpp/h           #     In-canvas instruction/hint overlay
│   │   └── ExerciseStep.h                  #     Single exercise step data
│   ├── Tour/                               #   Guided UI Tour system
│   │   ├── TourEngine.cpp/h                #     Loads and drives a tour's step sequence
│   │   ├── TourOverlay.cpp/h               #     Spotlight + callout overlay
│   │   └── TourStep.h                      #     Single tour step data
│   └── Resources/                          #   SVGs, icons, translations, platform assets
│       ├── Components/                     #     Element SVG icons by category
│       ├── Assets/                         #     App logos and icons
│       ├── Exercises/                      #     Built-in Exercise .json files
│       ├── Tours/                          #     Built-in Tour .json files
│       ├── Fonts/                          #     Bundled fonts (WebAssembly)
│       ├── Freedesktop/                    #     Linux .desktop and icon files
│       ├── Interface/                      #     UI resources
│       ├── Translations/                   #     Translation files (.ts/.qm)
│       ├── Wasm/                           #     WebAssembly-specific resources
│       └── Windows/                        #     Windows-specific resources
├── Tests/
│   ├── Common/                             #   Shared test utilities (TestUtils, CircuitBuilder)
│   ├── Unit/                               #   Unit tests by component area
│   ├── Integration/                        #   IC tests, code generation tests
│   ├── System/                             #   System-level tests (waveform)
│   ├── BackwardCompatibility/              #   Old file format test fixtures
│   ├── Resources/                          #   Resource validation tests
│   ├── Fixtures/                           #   Test .panda files
│   ├── Fuzz/                               #   libFuzzer harnesses (local/manual, not run in CI)
│   └── Runners/                            #   Unified test entry point
├── Examples/                               #   21 example .panda circuit files
├── MCP/                                    #   Model Context Protocol server (internal use)
├── Packaging/                              #   Distro packaging (AUR PKGBUILD, etc.)
├── Scripts/                                #   Build and utility scripts
├── .devcontainer/                          #   Dev container configuration
├── .github/workflows/                      #   CI/CD pipelines
├── CMakeLists.txt                          #   Top-level build configuration
├── CMakeSources.cmake                      #   Alphabetically sorted source file lists
├── CMakePresets.json                       #   Build presets (debug, release, asan, etc.)
├── pch.h                                   #   Precompiled header
├── README.md                               #   Project overview and quick start
├── BUILD.md                                #   Platform build instructions
├── CONTRIBUTING.md                         #   Contribution guidelines
└── DEVELOPER_GUIDE.md                      #   In-repo developer reference
```

### Key Organizational Principles

- **One element = one `.h`/`.cpp` pair** in `App/Element/GraphicElements/`.
- **Source file lists** live in `CMakeSources.cmake` (not `CMakeLists.txt`) and must stay **alphabetically sorted**.
- **All builds go into `build/`** — never build in the source tree.

### Build Presets

The project uses **CMake Presets** (`CMakePresets.json`) to standardize build configurations:

```bash
# Configure
cmake --preset debug        # or: release, relwithdebinfo

# Build
cmake --build --preset debug

# Test
ctest --preset debug
```

| Preset            | Purpose                                                                            |
|-------------------|------------------------------------------------------------------------------------|
| `debug`           | Development with debug symbols                                                     |
| `release`         | Optimized build for distribution                                                   |
| `relwithdebinfo`  | Release with symbols (deploy with Sentry)                                          |
| `coverage`        | Code coverage instrumentation                                                      |
| `asan`            | Address Sanitizer (invalid memory access)                                          |
| `tsan`            | Thread Sanitizer (data races)                                                      |
| `msan`            | Memory Sanitizer (Clang only, uninitialized mem)                                   |
| `ubsan`           | Undefined Behavior Sanitizer                                                       |
| `macos-universal` | Release build with universal x86_64+arm64 macOS binaries (Darwin only)             |
| `fuzzer`          | Clang libFuzzer harnesses + ASan + UBSan (see [Testing and CI](Testing-and-CI.md)) |
| `fuzzer-coverage` | Source-based coverage report over the fuzz corpus, no sanitizers                   |
| `sentry-crashpad` | RelWithDebInfo build with the Sentry crashpad backend                              |
| `sentry-breakpad` | RelWithDebInfo build with the Sentry breakpad backend (Darwin only)                |

### Incremental Builds and Cache

- **ccache**: caches previous compilations. Partial recompilations are much faster.
- **mold**: modern parallel linker, significantly faster than `ld` or `gold`.
- **Unity Build**: source files are grouped to reduce compilation overhead (configurable in CMake).
- **Precompiled Headers (PCH)**: `pch.h` precompiles the most-used Qt headers.

> **Tip**: the first build may take several minutes. Subsequent builds with ccache take seconds.

---

## Architectural Layers

The application follows a layered architecture:

```text
┌─────────────────────────────────────┐
│           UI Layer (App/UI/)        │  MainWindow, dialogs, toolbars
├─────────────────────────────────────┤
│        Scene Layer (App/Scene/)     │  Canvas, undo/redo, clipboard
├─────────────────────────────────────┤
│      Element Layer (App/Element/)   │  Logic gates, flip-flops, I/O
├──────────────┬──────────────────────┤
│  Simulation  │   Wiring (Ports &    │  Engine loop, topological sort,
│  (App/Sim/)  │   Connections)       │  port/wire data model
├──────────────┴──────────────────────┤
│        Core Layer (App/Core/)       │  Enums, StatusOps, Settings
└─────────────────────────────────────┘
```

**Data flows bottom-up**: The simulation engine reads element connections and calls `updateLogic()` on each element in topological order. Elements compute their outputs from their inputs using the four-state logic system. The scene layer renders the results.

### Module Dependency Diagram

```text
                    ┌──────────────┐
                    │   Main.cpp   │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │  Application │
                    │   (Core/)    │
                    └──────┬───────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼───────┐ ┌──▼──────┐ ┌───▼────────┐
       │  MainWindow  │ │  Scene  │ │ Simulation │
       │   (UI/)      │ │(Scene/) │ │(Simulation/│
       └──────┬───────┘ └──┬──────┘ └───┬────────┘
              │            │            │
              └────────────┼────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──────┐ ┌───▼─────┐ ┌────▼───────┐
       │  Elements   │ │ Wiring  │ │  Commands  │
       │ (Element/)  │ │(Wiring/)│ │  (Scene/)  │
       └─────────────┘ └─────────┘ └────────────┘
              │
       ┌──────▼──────┐
       │Serialization│
       │   (IO/)     │
       └─────────────┘
```

The **Scene** is the central point: it holds the elements, the connections, and coordinates with the **Simulation**. The **MainWindow** is the UI shell wrapping the Scene. **Elements** are independent of the UI and can be tested in isolation.

---

## Core Layer (App/Core)

### Application

`App/Core/Application.cpp/h` is a `QApplication` subclass that overrides `notify()` to catch `Pandaception` and `std::exception` objects thrown inside Qt event handlers and display them as error dialogs. This is a reliable backstop on Linux and Windows, but is structurally unreachable on macOS for exceptions thrown from queued slots (a documented Qt limitation, QTBUG-15197) — slots that may throw on macOS must instead wrap their body in `Application::guardedSlot`, a second, macOS-safe exception-handling path.

### Enums and Central Types

`App/Core/Enums.h` defines the fundamental enums:

#### `Status` (4-state logic)

```cpp
enum class Status {
    Unknown  = -1,  // Floating / unresolved (equivalent to VHDL 'U')
    Inactive =  0,  // Logic LOW (0)
    Active   =  1,  // Logic HIGH (1)
    Error    =  2,  // Bus conflict / indeterminate (X)
};
```

This 4-state system (inspired by VHDL's `std_logic`) is central to the entire simulation. Every port and connection carries a `Status` value. See [Simulation Engine Internals](Simulation-Engine-Internals.md) for details on how these states are processed.

#### `ElementType`

Each element type has a unique numeric identifier. Examples:

- `And = 5`, `Or = 6`, `Not = 4`
- `DFlipFlop = 17`, `JKFlipFlop = 18`
- `Led = 3`, `Display7 = 14`
- `IC = 22` (integrated circuit)
- `Node = 23` (wire junction / Tx/Rx wireless)

#### `ElementGroup`

Groups elements in the UI palette:

- `Gate` (logic gates), `Memory` (flip-flops and latches)
- `Input`, `Output`, `StaticInput` (VCC/GND)
- `Mux`, `IC`, `Other`

#### `WirelessMode`

Wireless node modes: `None` (default), `Tx` (transmitter), or `Rx` (receiver).

### Settings

`App/Core/Settings.cpp/h` wraps Qt's `QSettings` to persist user preferences:

- Window and splitter geometry/state, including minimap position/size and visibility
- Selected language
- Theme
- Recent files and autosave files
- Update check state, including a global opt-out of automatic checks (for offline/managed installs)
- Exercise progress
- Tour progress (including whether the first-launch welcome tour has already auto-started)

### Themes

`App/Core/ThemeManager.cpp/h` manages the UI themes:

- **Light**: light theme
- **Dark**: dark theme
- **System**: automatically follows the OS theme

OS theme changes are detected in real time by connecting to Qt's cross-platform `QStyleHints::colorSchemeChanged` signal (Qt 6.5+; a palette-lightness heuristic is used as a fallback on older Qt). `ThemeManager` works around several Qt 6.8/6.9/6.10 differences in how pending theme-change events get flushed, which is why the code is more involved than a plain signal connection.

---

## See Also

- [Element System](Element-System.md) — The element layer in detail
- [Simulation Engine Internals](Simulation-Engine-Internals.md) — The simulation layer in detail
- [Scene and UI](Scene-and-UI.md) — The scene and UI layers in detail
- [Developer Guide](Developer-Guide.md) — Learning path, starter tasks, tips
