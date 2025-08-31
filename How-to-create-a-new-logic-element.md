# How to Create a New Logic Element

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

3. **Place the file** in the appropriate subfolder within `wiRedPanda/app/resources/`:
   - `input/` - for input elements (switches, clocks, etc.)
   - `output/` - for output elements (LEDs, displays, etc.)
   - `basic/` - for basic logic gates (AND, OR, NOT, etc.)
   - `memory/` - for memory elements (flip-flops, latches, etc.)
   - `other/` - for miscellaneous elements

## Step 2: Implement the Element Class

### 2.1. Open the Project

Open the **wiRedPanda** project in **Qt Creator** or your preferred IDE.

### 2.2. Create the Element Class

1. **Navigate to the element folder**: Right-click on `app/element/` in the project tree.

2. **Add a new class**:
   - Select **Add New...** → **C++ Class**
   - **Class name**: Use a descriptive name (e.g., `MyCustomGate`)
   - **Base class**: Typically inherit from `GraphicElement`
   - **Header/Source filenames**: Usually auto-generated correctly

3. **Implement the class**:
   - **Reference existing elements**: Use `and.h`/`and.cpp` as templates
   - **Key methods to implement**:
     - Constructor: Set element properties (inputs, outputs, pixmap)
     - `elementType()`: Return the appropriate enum value
     - `copy()`: Create a copy of the element
     - Any custom behavior specific to your element

   ```cpp
   // Example header (mycustomgate.h)
   #ifndef MYCUSTOMGATE_H
   #define MYCUSTOMGATE_H
   
   #include "graphicelement.h"
   
   class MyCustomGate : public GraphicElement {
   public:
       explicit MyCustomGate(QGraphicsItem *parent = nullptr);
       
       // Required overrides
       ElementType elementType() override { return ElementType::MyCustomGate; }
       ElementGroup elementGroup() override { return ElementGroup::Gate; }
       
       // Optional overrides
       void updateLogic() override;
       void save(QDataStream &stream) const override;
       void load(QDataStream &stream, QMap<quint64, QNEPort*> &portMap, double version) override;
   };
   
   #endif // MYCUSTOMGATE_H
   ```

### 2.3. Create the Logic Implementation

1. **Check existing logic classes** in `app/logicelement/` to see if you can reuse one:
   - `LogicInput` - for input elements
   - `LogicOutput` - for output elements  
   - `LogicGate` - for basic gates
   - `LogicNode` - for connection nodes

2. **If you need a custom logic class**:
   - Right-click on `app/logicelement/` → **Add New...** → **C++ Class**
   - **Class name**: Prefix with `Logic` (e.g., `LogicMyCustomGate`)
   - **Base class**: Usually `LogicElement`
   - **Implement the logic**: Define how inputs map to outputs

   ```cpp
   // Example logic implementation (logicmycustomgate.cpp)
   #include "logicmycustomgate.h"
   
   LogicMyCustomGate::LogicMyCustomGate(size_t inputSize, size_t outputSize)
       : LogicElement(inputSize, outputSize) {
       // Initialize any member variables
   }
   
   void LogicMyCustomGate::updateLogic() {
       // Example: Implement custom logic (e.g., majority gate)
       int trueCount = 0;
       for (size_t i = 0; i < m_inputSize; ++i) {
           if (getInputValue(i)) {
               trueCount++;
           }
       }
       
       bool output = (trueCount > m_inputSize / 2);
       setOutputValue(0, output);
   }
   ```

### 2.4. Register the Element Type

1. **Open `common/enums.h`**

2. **Add your element** to the `ElementType` enum:

   ```cpp
   enum class ElementType : int {
       // ... existing types
       MyCustomGate = 42,  // Use the next available number
   };
   ```

### 2.5. Update the Element Factory

1. **Open `ElementFactory::buildLogicElement`** (`Ctrl+K` → type `: buildLogicElement`)

2. **Add a case** for your element:

   ```cpp
   case ElementType::MyCustomGate:
       return new LogicMyCustomGate(inputSize, outputSize);
   ```

3. **Add the include** at the top of the file:

   ```cpp
   #include "logicmycustomgate.h"
   ```

### 2.6. Add to the UI Menu

1. **Open `MainWindow::populateLeftMenu`** (`Ctrl+K` → type `: populateLeftMenu`)

2. **Add your element** to the appropriate menu section:

   ```cpp
   // Add to the appropriate category
   addElementToMenu(ElementType::MyCustomGate, tr("My Custom Gate"), "MyCustomGate");
   ```

### 2.7. Add Image to Resources

1. **Find the appropriate `.qrc` file** in the same folder where you saved your SVG image.

2. **Open the .qrc file** in Qt Creator (right-click → **Open in Editor**).

3. **Add your image**:
   - Click **Add Files**
   - Select your SVG file
   - Ensure the path is correct

### 2.8. Register with Qt's Meta System

1. **Open `registertypes.cpp`**

2. **Add your element** to the registration list:

   ```cpp
   qRegisterMetaType<MyCustomGate*>();
   ```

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

2. **Write unit tests** if applicable (see existing tests in `test/` folder).

3. **Update documentation** if your element introduces new concepts.

## Common Issues and Troubleshooting

### 🔴 Element not appearing in menu

- ✔️ Verify element added to `populateLeftMenu`
- ✔️ Check ElementType enum value is unique
- ✔️ Ensure correct category placement

### 🔴 Build errors

- ✔️ Verify all header includes are present
- ✔️ Check class registration in `registertypes.cpp`
- ✔️ Ensure CMakeLists.txt includes new files

### 🔴 Logic not working

- ✔️ Debug `LogicElement::updateLogic()` implementation
- ✔️ Verify factory instantiation in `buildLogicElement`
- ✔️ Check input/output port configuration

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

- 🎛️ **Understanding simulation internals** → [Simulation Guide](Simulation.md) (deep-dive into how your element works)
- 🔧 **Create more complex elements** with multiple outputs or special behaviors
- 🎨 **Design element families** with consistent visual themes

### 🤝 **Help Others**

- 🏠 **Guide new contributors** → [Home](Home.md)
- 🌍 **Help with translations** → [Translation Guide](How-to-translate.md)
- 💬 **Answer questions**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)

### 🆘 **Need Support?**

- 🐛 **Report bugs**: [GitHub Issues](https://github.com/GIBIS-UNIFESP/wiRedPanda/issues)
- 💭 **Discuss ideas**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)

---

**You've just made wiRedPanda more powerful for everyone!** Thank you for contributing! 🙏

---

*Made with ❤️ by the wiRedPanda Community*  
*Licensed under GPL-3.0 | © 2025 GIBIS-UNIFESP*
