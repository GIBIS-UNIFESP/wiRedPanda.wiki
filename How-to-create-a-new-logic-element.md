# Element Creation Guide

This guide walks you through creating a custom logic element in wiRedPanda, from design to implementation.

## Overview

Creating a new element involves:

1. **Design** → Create the visual representation (SVG)
2. **Implement** → Write the C++ classes
3. **Register** → Integrate with wiRedPanda's systems
4. **Test** → Verify functionality
5. **Polish** → Documentation and refinement

## Prerequisites

Before starting, ensure you have:

✅ **wiRedPanda** development environment set up → [Development Setup Guide](How-to-setup-environment.md)  
✅ **Basic Git knowledge** → [Git Guide](Git-Guide.md) (for contributing your element)  
✅ **Understanding of wiRedPanda's simulation model** → [Simulation Guide](Simulation.md) (helpful for logic implementation)  
✅ **Inkscape** or another vector graphics editor  
✅ Basic knowledge of **C++** and **Qt**

## Step 1: Design the Element Image

1. **Create the vector image** in **Inkscape** (or another vector graphics editor).

   - Use a consistent style with existing wiRedPanda elements
   - Keep the image simple and recognizable
   - Use appropriate colors (typically black on transparent background)
   - Recommended canvas size: 64x64 pixels or similar

2. **Save the file** in **SVG** format.

3. **Place the file** in the appropriate subfolder within `wiRedPanda/App/Resources/Components/`:
   - `Input/` - for input elements (switches, clocks, etc.)
   - `Output/` - for output elements (LEDs, displays, etc.)
   - `Logic/` - for logic gates (AND, OR, NOT, etc.)
   - `Memory/` - for memory elements (flip-flops, latches, etc.)
   - `Misc/` - for miscellaneous elements

## Step 2: Implement the Element Class

### 2.1. Open the Project

Open the **wiRedPanda** project in **Qt Creator** or your preferred IDE.

### 2.2. Create the Element Class

1. **Navigate to the element folder**: Right-click on `App/Element/GraphicElements/` in the project tree.

2. **Add a new class**:
   - Select **Add New...** → **C++ Class**
   - **Class name**: Use a descriptive PascalCase name (e.g., `MyCustomGate`)
   - **Base class**: Typically inherit from `GraphicElement`
   - **Header/Source filenames**: Use PascalCase (e.g., `MyCustomGate.h`, `MyCustomGate.cpp`)

3. **Implement the class**:
   - **Reference existing elements**: Use `And.h`/`And.cpp` as templates
   - **Key methods to implement**:
     - Constructor: Call parent with the element type
     - `updateLogic()`: Define how inputs map to outputs
     - Any custom behavior specific to your element

   ```cpp
   // Example header (MyCustomGate.h)
   #pragma once

   #include "App/Element/GraphicElement.h"

   class MyCustomGate : public GraphicElement {
       Q_OBJECT
   public:
       explicit MyCustomGate(QGraphicsItem *parent = nullptr);
       void updateLogic() override;
   };
   ```

### 2.3. Implement the Logic

Each element implements `updateLogic()` directly — there is no separate "logic class". The logic lives in the element's `.cpp` file:

   ```cpp
   // Example logic implementation (MyCustomGate.cpp)
   #include "MyCustomGate.h"

   MyCustomGate::MyCustomGate(QGraphicsItem *parent)
       : GraphicElement(ElementType::MyCustomGate, parent) {}

   void MyCustomGate::updateLogic() {
       if (!simUpdateInputsAllowUnknown()) return;

       // Example: Implement custom logic (e.g., majority gate)
       int trueCount = 0;
       for (const auto &input : simInputs()) {
           if (input == Status::Active) {
               trueCount++;
           }
       }

       const bool majority = (trueCount > simInputs().size() / 2);
       setOutputValue(majority ? Status::Active : Status::Inactive);
   }
   ```

   For details on `simUpdateInputsAllowUnknown()` vs `simUpdateInputs()` and the four-state logic system, see [Element System](Element-System.md) and [Simulation Engine Internals](Simulation-Engine-Internals.md).

### 2.4. Register the Element Type

1. **Open `App/Core/Enums.h`**

2. **Add your element** to the `ElementType` enum:

   ```cpp
   enum class ElementType : int {
       // ... existing types
       MyCustomGate = 42,  // Use the next available number
   };
   ```

### 2.5. Register Element Metadata

wiRedPanda uses a **self-registering `ElementInfo<T>` template** system. Add a specialization in your element's `.cpp` file. This automatically registers the element with the factory and the UI palette — no manual registration needed.

1. **Add the `ElementInfo` specialization** in your element's `.cpp` file (above the constructor):

   ```cpp
   #include "App/Element/ElementFactory.h"
   #include "App/Element/ElementInfo.h"

   template<>
   struct ElementInfo<MyCustomGate> {
       static constexpr ElementConstraints constraints{
           .type = ElementType::MyCustomGate,
           .group = ElementGroup::Gate,
           .minInputSize = 3, .maxInputSize = 3,
           .minOutputSize = 1, .maxOutputSize = 1,
           .canChangeAppearance = true,
       };
       static_assert(validate(constraints));

       static ElementMetadata metadata() {
           auto meta = metadataFromConstraints(constraints);
           meta.pixmapPath = [] { return QStringLiteral(":/Components/Logic/mycustomgate.svg"); };
           meta.titleText = QT_TRANSLATE_NOOP("MyCustomGate", "MAJORITY");
           meta.translatedName = QT_TRANSLATE_NOOP("MyCustomGate", "MyCustomGate");
           meta.trContext = "MyCustomGate";
           meta.defaultAppearances = {":/Components/Logic/mycustomgate.svg"};
           return meta;
       }

       static inline const bool registered = [] {
           ElementMetadataRegistry::registerMetadata(metadata());
           ElementFactory::registerCreator(constraints.type, [] { return new MyCustomGate; });
           return true;
       }();
   };
   ```

   The constraints are **validated at compile time** — a misconfigured element will not compile. The element automatically appears in the UI palette under the group specified (e.g., `ElementGroup::Gate`).

### 2.6. Add Image to Resources

Open `App/Resources/Components/Components.qrc` and add your SVG path inside the appropriate comment section:

```xml
<!-- Logic Gates -->
<file>Logic/mycustomgate.svg</file>
```

The `.qrc` files are plain XML — edit them directly. No Qt Creator GUI step required.

## Step 3: Build and Test

### Building the Project

1. **Clean build** (recommended for first build with new element):

   ```bash
   cmake -B build -G Ninja
   cmake --build build
   ```

2. **Run wiRedPanda**:

   ```bash
   ./build/wiredpanda  # Linux/macOS
   .\build\wiredpanda.exe  # Windows
   ```

### Testing Checklist

☐ **Basic Functionality**

- Element appears in the correct menu category
- Can be dragged and dropped onto canvas
- Visual representation displays correctly

☐ **Logic Verification**

- Input/output connections work
- Logic behaves as expected for all input combinations
- Timing and propagation delays are correct

☐ **Integration Testing**

- Save/load circuit with your element
- Copy/paste operations work
- Undo/redo functionality preserved
- Element interacts correctly with other components

☐ **Edge Cases**

- Handles disconnected inputs appropriately
- Works in feedback loops (if applicable)
- Scales properly when zooming

## Step 4: Documentation and Polish

1. **Add tooltips** and help text in your element constructor.

2. **Write unit tests** if applicable (see existing tests in `Tests/` folder).

3. **Update documentation** if your element introduces new concepts.

## Common Issues and Troubleshooting

### 🔴 Element not appearing in menu

- ✔️ Check that the `ElementInfo<YourElement>` specialization is defined with the `registered` static variable
- ✔️ Check ElementType enum value is unique
- ✔️ Ensure `ElementGroup` is set correctly (determines which palette tab it appears in)

### 🔴 Build errors

- ✔️ Verify all header includes are present (use full paths from project root, e.g., `#include "App/Element/GraphicElement.h"`)
- ✔️ Check that `ElementInfo<YourElement>` metadata specialization is defined
- ✔️ Ensure `CMakeSources.cmake` includes new files (in alphabetical order)

### 🔴 Logic not working

- ✔️ Debug your `updateLogic()` implementation
- ✔️ Verify `simUpdateInputsAllowUnknown()` or `simUpdateInputs()` is called first
- ✔️ Check input/output port configuration in `ElementConstraints`

### 🔴 Image not loading

- ✔️ Confirm SVG file path in .qrc resource file
- ✔️ Verify SVG format compatibility
- ✔️ Check pixmap path in element constructor

## Best Practices

### 📝 Code Quality

- **Follow naming conventions** used by existing elements
- **Write clear, documented code** with inline comments for complex logic
- **Use const-correctness** where appropriate
- **Handle edge cases** gracefully

### 🎨 Design Consistency

- **Keep the visual design consistent** with wiRedPanda's style
- **Use standard port positions** for inputs/outputs
- **Maintain appropriate element sizing** (typically 64x64 pixels)

### 🧪 Testing & Compatibility

- **Test thoroughly** with various circuit configurations
- **Consider backward compatibility** when modifying existing enums
- **Write unit tests** for complex logic implementations
- **Document any breaking changes** in commit messages

## Done! 🎉

Your new logic element should now be fully integrated into wiRedPanda. Users can drag it from the menu, connect it to other elements, and use it in their circuits.

## Next Steps

Congratulations on creating a new wiRedPanda element! 🎉

### 🚀 **Share Your Creation**

- 📚 **Submit your element** → [Git Guide](Git-Guide.md) (learn to create pull requests)
- 🌟 **Share in community** → [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions/categories/cool-projects)
- 📝 **Improve documentation** by adding examples using your new element

### 🔬 **Advanced Topics**

- 🔌 **Element system internals** → [Element System](Element-System.md) (class hierarchy, factory, registration pattern, constraints)
- 🎛️ **Understanding simulation internals** → [Simulation Guide](Simulation.md) (deep-dive into how your element works)
- ⚡ **Simulation code details** → [Simulation Engine Internals](Simulation-Engine-Internals.md) (four-state logic, `updateLogic()` strategies)
- 🧪 **Testing your element** → [Testing and CI](Testing-and-CI.md) (CircuitBuilder, test utilities)
- 🔧 **Create more complex elements** with multiple outputs or special behaviors
- 🎨 **Design element families** with consistent visual themes
- 🎓 **Teach your new element** → [Exercises and Tours](Exercises-and-Tours.md) (add a circuit Exercise or guided UI Tour that showcases it)

### 🤝 **Help Others**

- 🏠 **Guide new contributors** → [Home](Home.md)
- 🌍 **Help with translations** → [Translation Guide](How-to-translate.md)
- 💬 **Answer questions**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)

### 🆘 **Need Support?**

- 🐛 **Report bugs**: [GitHub Issues](https://github.com/GIBIS-UNIFESP/wiRedPanda/issues)
- 💭 **Discuss ideas**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)

---

**You've just made wiRedPanda more powerful for everyone!** Thank you for contributing! 🙏
