This page covers the visual and interactive layers of wiRedPanda: ports and wire connections, the graphics scene with undo/redo, and the main window UI.

---

## Ports and Connections (App/Nodes)

### Port Architecture

- **`QNEOutputPort`** — The source end of a wire. Can fan out to multiple inputs.
- **`QNEInputPort`** — The destination end. Multiple connections result in `Status::Error` (bus conflict). Ports can be marked optional (`setRequired(false)`) to allow unconnected inputs without bailing out the simulation.
- Both inherit from `QNEPort`, which is a `QGraphicsItem` positioned at the element's edge.

Each port carries a `Status` (the current logic value) and maintains a list of connections.

### QNEConnection

`App/Nodes/QNEConnection.h` represents a **wire** between two ports. A connection links exactly one `QNEOutputPort` to one `QNEInputPort`.

Properties:
- Rendered as a Bezier curve on the QGraphicsScene
- Color reflects the signal's logic state (dark green=0, green=1, gray=unknown, red=error) — exact shades are theme-dependent
- Magnetic snap to nearby ports during creation

### Connection Flow

1. User drags from an output port.
2. A `QNEConnection` (wire) is created and follows the cursor.
3. On release over a valid input port, `ConnectionManager` validates the connection (no self-loops, no duplicates, no wireless conflicts).
4. If valid, an `AddItemsCommand` is pushed to the undo stack, committing the wire.

---

## Scene (App/Scene)

### Scene (`App/Scene/Scene.cpp`)

The `Scene` extends `QGraphicsScene` and owns:
- An **element registry** mapping integer IDs to elements (for stable undo/redo references via `ItemWithId`).
- The **`Simulation`** instance.
- A **`QUndoStack`** for undo/redo.
- Managers for connections, clipboard, visibility, and property shortcuts.
- Grid-snapping (16px grid, 8px snap).
- Mouse event processing for drag, selection, and connection creation.

### Undo/Redo Commands (`App/Scene/Commands.h`)

All user operations are `QUndoCommand` subclasses:

| Command                          | What It Does                                         |
|----------------------------------|------------------------------------------------------|
| `AddItemsCommand`                | Add elements and wires to the scene                  |
| `DeleteItemsCommand`             | Remove selected items                                |
| `MoveCommand`                    | Drag elements to new positions                       |
| `RotateCommand`                  | Rotate elements                                      |
| `FlipCommand`                    | Flip horizontally or vertically                      |
| `UpdateCommand`                  | Change element properties (label, color, frequency)  |
| `MorphCommand`                   | Change element type while preserving connections     |
| `ChangePortSizeCommand`          | Add/remove input or output ports                     |
| `SplitCommand`                   | Insert a junction node into a wire                   |
| `ToggleTruthTableOutputCommand`  | Toggle a truth table output bit                      |
| `RegisterBlobCommand`            | Register a new blob resource                         |
| `UpdateBlobCommand`              | Update an existing blob resource                     |

Each command serializes enough state to fully undo and redo the operation, including saving and restoring wire connections that would otherwise be broken.

The `CommandUtils` namespace provides helpers for serializing/deserializing items during undo/redo, ensuring state is preserved correctly.

**Example flow:**
1. User drags an AND gate onto the scene.
2. `AddItemsCommand` is created with the element data.
3. `redo()` adds the element to the scene.
4. If the user presses Ctrl+Z, `undo()` removes the element.
5. If they press Ctrl+Y, `redo()` re-adds it.

### Workspace

`App/Scene/Workspace.h` manages the working context:
- Currently open file
- Modification state (tracked via `QUndoStack::isClean()`)
- Save, save-as, and open operations
- Autosave to a temporary file for crash recovery

---

## User Interface (App/UI)

### MainWindow

`App/UI/MainWindow.h` is the main application window. It contains:
- **Menu bar**: File, Edit, View, Simulation, Examples, Language, Translation, Help
- **Toolbar**: New, Open, Save | Rotate, Cut, Copy, Paste, Delete | Zoom In, Zoom Out, Reset Zoom | Play, Restart, Waveform
- **Element palette** (side dock): drag elements onto the scene
- **Property editor** (bottom dock): edit properties of the selected element
- **Central area**: `GraphicsView` with the circuit `Scene`

### Element Palette

`App/UI/ElementPalette.h` organizes the available elements in tabs by category: **I/O**, **Gates**, **Combinational**, **Memory**, **IC**, and **Misc**. The user drags an element from the palette onto the scene.

### Property Editor

`App/UI/ElementEditor.h` dynamically generates the property interface based on the metadata of the selected element. For example:
- A **Clock** shows a frequency slider
- A **LED** shows a color selector
- An **AND** gate shows an input count control

---

## See Also

- [Architecture Overview](Architecture-Overview.md) — Where the scene and UI fit in the overall architecture
- [Element System](Element-System.md) — The elements that populate the scene
- [Simulation Engine Internals](Simulation-Engine-Internals.md) — How the scene coordinates with the simulation

