# Home

![wiRedPanda Logo](https://raw.githubusercontent.com/GIBIS-UNIFESP/wiRedPanda/master/App/Resources/Assets/Logos/wpanda.png)

**wiRedPanda** is a free, open-source digital logic circuit simulator that makes learning and teaching digital circuits fun and accessible. Whether you're a student, educator, or hobbyist, wiRedPanda provides an intuitive environment to design, simulate, and understand digital logic circuits.

## Quick Start

### 🎓 **For Users & Learners**

- 🚀 **New to wiRedPanda?** → [Download and Installation](https://github.com/GIBIS-UNIFESP/wiRedPanda/releases)
- 🎯 **Learning digital logic?** → [Learning Path](#learning-path)
- 🔬 **Understanding how simulation works?** → [Simulation Guide](Simulation.md)

### 🤝 **For Contributors**

- 🌍 **Help with translations** (no coding required) → [Translation Guide](How-to-translate.md)  
- 👨‍💻 **Code contributions** (beginner-friendly) → [Development Setup](How-to-setup-environment.md)
- 🔧 **Advanced development** (custom elements) → [Element Creation Guide](How-to-create-a-new-logic-element.md)
- 📚 **Git workflows** (essential for contributors) → [Git Guide](Git-Guide.md)

### 🏗️ **Developer Documentation**

For developers working on the wiRedPanda codebase:

- 📖 **Start here** → [Developer Guide](Developer-Guide.md) (learning path, starter tasks, tips)
- 🏛️ **Codebase architecture** → [Architecture Overview](Architecture-Overview.md) (project structure, layers, core types)
- 🔌 **The element system** → [Element System](Element-System.md) (class hierarchy, factory, registration, catalog)
- ⚡ **Simulation internals** → [Simulation Engine Internals](Simulation-Engine-Internals.md) (four-state logic, topological sorting)
- 🖼️ **Scene, ports, and UI** → [Scene and UI](Scene-and-UI.md) (connections, undo/redo, workspace)
- 💾 **File formats and export** → [File Format and Code Generation](File-Format-and-Code-Generation.md) (`.panda`, Arduino, SystemVerilog)
- 🧪 **Testing and CI/CD** → [Testing and CI](Testing-and-CI.md) (test framework, coverage, GitHub Actions)
- 🎓 **Guided learning content** → [Exercises and Tours](Exercises-and-Tours.md) (circuit-challenge Exercises, UI Tours, contributor workflow)

## Features

✨ **What makes wiRedPanda special:**

- **Intuitive Interface**: Drag-and-drop circuit design with real-time simulation
- **Educational Focus**: Perfect for learning digital logic fundamentals
- **Cross-Platform**: Available on Windows, Linux, and macOS
- **Open Source**: Free forever, with community-driven development
- **Multilingual**: Available in multiple languages
- **Extensive Library**: Logic gates, flip-flops, displays, variable-size Mux/Demux, and more
- **Code Generation**: Export circuits to Arduino C++ and SystemVerilog with hierarchical IC support
- **Embedded ICs**: Create self-contained sub-circuits stored inline — no external files needed
- **Wireless Nodes**: Connect distant circuit parts wirelessly using Tx/Rx node pairs
- **Auto-Migration**: Automatic file format upgrades with versioned backups
- **Auto-Update**: Built-in update notifications via GitHub Releases
- **Guided Tours and Exercises**: Built-in UI Tours and step-by-step circuit-building Exercises, with progress tracked automatically; new users get a guided tour automatically on first launch
- **Canvas Minimap**: A draggable, resizable overview of large circuits
- **Searchable Palette**: Filter the element palette by name instead of hunting through category tabs
- **Align and Distribute**: Tidy up multi-element selections with one click

## Learning Path

New to digital logic? Follow this structured approach to master the fundamentals:

### 🎯 Phase 1: Binary Logic Fundamentals

**Estimated Duration:** 2-3 weeks

Master the building blocks of digital systems:

- **Number Systems**: Binary, Decimal, Hexadecimal, Octal conversions
- **Boolean Algebra**: Logic operations, truth tables, De Morgan's laws
- **Basic Gates**: AND, OR, NOT, NAND, NOR, XOR
- **Binary Arithmetic**: Addition, subtraction, two's complement

**Practice Projects**: Build basic gates, create truth tables

### 🎯 Phase 2: Combinational Logic

**Estimated Duration:** 3-4 weeks

Learn circuits without memory:

- **Multi-level Logic**: Combining gates for complex functions
- **Multiplexers & Demultiplexers**: Data routing and selection
- **Encoders & Decoders**: Data conversion circuits
- **Adders & Subtractors**: Arithmetic circuit design

**Practice Projects**: Full adder, 4-bit calculator, BCD decoder

### 🎯 Phase 3: Sequential Logic

**Estimated Duration:** 4-5 weeks

Explore circuits with memory and timing:

- **Latches & Flip-Flops**: SR, D, JK, T flip-flops
- **Registers**: Data storage and shift operations  
- **Counters**: Up/down, binary, BCD counters
- **State Machines**: Finite state machine design

**Practice Projects**: Digital clock, sequence detector, traffic light controller

## Project Gallery

Get inspired by these project ideas, organized by difficulty:

### 🟢 Beginner Projects

- **Half/Full Adder** - Learn basic arithmetic circuits
- **3-input Majority Gate** - Practice Boolean logic
- **7-Segment Display Driver** - Connect logic to visual output
- **Simple Calculator** - 2-bit addition with display

### 🟡 Intermediate Projects

- **BCD to 7-Segment Decoder** - Number system conversion
- **4-bit Binary Counter** - Sequential logic with clock
- **Multiplexed Display** - Time-sharing techniques
- **Simple ALU** - Basic arithmetic and logic unit

### 🔴 Advanced Projects

- **Digital Clock** - Complete timing system
- **Memory System** - RAM/ROM implementation
- **CPU Components** - Instruction decoder, register file
- **Communication Protocols** - UART, SPI simulation

## Getting Help

Need assistance? Here are your resources:

- 📖 **Documentation**: Browse the wiki pages for detailed guides
- 🐛 **Bug Reports**: [Report issues](https://github.com/GIBIS-UNIFESP/wiRedPanda/issues) on GitHub
- 💬 **Discussions**: [Join the community](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)
- 📧 **Contact**: Reach out to the development team

### 🔧 **Common Issues & Quick Fixes**

#### Installation Problems

- **Qt version conflicts** → Qt 6.2+ is required; ensure no conflicting Qt5 installations
- **Missing dependencies** → Follow platform-specific setup in [Development Setup](How-to-setup-environment.md)
- **Build errors** → Ensure CMake and compiler versions match requirements

#### Usage Issues

- **Circuit not simulating** → Check for unconnected inputs or invalid elements
- **Unexpected behavior** → Review [Simulation Guide](Simulation.md) for timing and feedback concepts
- **Translation problems** → Visit [Translation Guide](How-to-translate.md) for Weblate usage

#### Contribution Challenges

- **Git conflicts** → Check [Git Guide](Git-Guide.md) for conflict resolution
- **Code not compiling** → Verify environment setup and dependencies
- **Pull request feedback** → Join [discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions) for guidance

## Contributing to wiRedPanda

Join our community and help make wiRedPanda even better:

### 🧑‍💻 Code Contributions

- **Setup**: Follow our [development environment guide](How-to-setup-environment.md)
- **Guidelines**: Check coding standards and contribution workflow
- **Areas**: UI improvements, new elements, performance optimizations
- **Process**: Fork → Develop → Test → Pull Request

### 🌍 Translations

- **Weblate**: Use our [web-based translation platform](How-to-translate.md)
- **Languages**: Help us reach more students worldwide
- **Process**: No technical skills required, just language fluency

### 📝 Documentation

- **Wiki**: Improve tutorials, add examples, fix typos
- **Tutorials**: Create learning materials and project guides
- **Videos**: Educational content and feature demonstrations

### 🎨 Design & UX

- **Icons**: Design new element icons and UI improvements
- **Themes**: Create new visual themes
- **Usability**: Suggest and implement UX improvements

### 📢 Spread the Word

- **Star the Project**: Give us a ⭐ on GitHub to show your support
- **Share wiRedPanda**: Tell friends, classmates, and colleagues about this tool
- **Social Media**: Share your projects and help us reach more learners

---

## Community Showcase

Share your amazing wiRedPanda projects with the community!

> **Want to feature your project here?**
> Create a discussion in our [Cool Projects](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions/categories/cool-projects) section with:
>
> - Project name and description
> - Screenshot or demo
> - .panda file for others to explore
> - Learning objectives (for educational projects)

---

## Stay Connected

- 🌟 **GitHub**: [Star the repository](https://github.com/GIBIS-UNIFESP/wiRedPanda)
- 📢 **Releases**: [Get the latest version](https://github.com/GIBIS-UNIFESP/wiRedPanda/releases)
- 💬 **Community**: [Join discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)
- 🌿 **Branches**: [Branch Inventory](Branch-Inventory.md) — what each active branch is for

---

**Ready to dive into digital logic?** Download wiRedPanda and start building circuits today! 🚀

*With wiRedPanda, digital circuits are no longer intimidating—they're exciting, educational, and fun!*
