# Branch Inventory

## Branch Categories

### 🎯 Main Development Branches

| Branch   | Status     | Purpose                                                                           |
|----------|------------|-----------------------------------------------------------------------------------|
| `master` | **STABLE** | Main production branch; stable releases and integration point for production code |

---

### 🔧 Feature Development Branches

#### Simulation Engine

| Branch                 | Purpose                                                                                             |
|------------------------|-----------------------------------------------------------------------------------------------------|
| `unified-event-engine` | Event-driven simulation engine rewrite (successor to the earlier `event-driven-engine` exploration) |

#### Rendering and UI

| Branch                 | Purpose                                                                                 |
|------------------------|-----------------------------------------------------------------------------------------|
| `qtquick-rewrite`      | Qt Quick/QML rewrite of the UI layer                                                    |
| `rendering-perf-spike` | Rendering performance investigation (Canvas Painter / swapchain-level driver work)      |
| `grid-wires`           | Grid and wiring improvements                                                            |
| `grid-wires-v2`        | Next-gen wire routing: orthogonal routing mode and auto-organize rip-up & reroute (A\*) |

#### Build and Release

| Branch                      | Purpose                                                                                      |
|-----------------------------|----------------------------------------------------------------------------------------------|
| `cmake`                     | CMake build/preset tooling cleanup                                                           |
| `deploy`                    | Signed/notarized release publishing pipeline (macOS notarization, Windows code signing, AUR) |
| `fix/wasm-ssl-error-stream` | WebAssembly build fix: guard SSL-error handling for `QT_NO_SSL` builds                       |
| `fix/windows-nominmax`      | Windows build fix: define `NOMINMAX` project-wide                                            |

#### Other Features

| Branch           | Purpose                                                             |
|------------------|---------------------------------------------------------------------|
| `charts-doxygen` | Charts and Doxygen documentation improvements                       |
| `kde`            | KDE ecosystem integration exploration (circuit sharing, publishing) |

---

### 📚 Documentation and Planning Branches

Archived — historical planning branches have been removed.

---

### 🚀 Fixed Production and Deployment Branches

| Branch | Purpose                                                   |
|--------|-----------------------------------------------------------|
| `site` | Website deployment pipeline - fixed production branch     |
| `wasm` | WebAssembly deployment pipeline - fixed production branch |
