# Development Setup

Complete guide to setting up your wiRedPanda development environment on Windows, Linux, or macOS.

**Estimated Setup Time:** 30-45 minutes  
**Required Disk Space:** ~2-3 GB (including Qt and tools)

## System Requirements

### Minimum Requirements

- **OS:** Windows 10/11, Ubuntu 20.04+, macOS 10.15+
- **RAM:** 4 GB (8 GB recommended)
- **Storage:** 3 GB free space
- **Compiler:** C++20 support required (GCC 10+, Clang 10+, MSVC 2019 16.10+)

### Supported Qt Versions

- **Qt 6.2+** - Required for development and production

## Recommended: Development Container

The fastest way to get a fully-configured environment is the project's dev container — it ships
Qt, CMake/Ninja, ccache, and every other build dependency pre-installed, so there's no manual
per-OS setup at all.

1. **Prerequisites**: install [Docker](https://www.docker.com/) and
   [VS Code](https://code.visualstudio.com/) with the
   [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).
2. **Clone and open**:

   ```bash
   git clone https://github.com/GIBIS-UNIFESP/wiRedPanda.git
   cd wiRedPanda
   code .
   ```

3. **Reopen in container**: when VS Code prompts, choose **"Reopen in Container"** (or
   `Ctrl+Shift+P` → **"Dev Containers: Reopen in Container"**).
4. **Build and test**:

   ```bash
   cmake --preset release
   cmake --build --preset release
   ctest --preset release
   ```

If you'd rather set up a native toolchain yourself (e.g. to use a different IDE, or you can't run
Docker), follow the per-OS instructions below instead — both paths produce the same build.

## Windows Installation Guide

1. **Install Git** from the [official Git website](https://git-scm.com/downloads).

   During installation, you will be asked several configuration questions; you can keep all the defaults.

2. **(Optional) Install GitHub Desktop** from the [GitHub Desktop website](https://desktop.github.com/download/).

3. **Install the Microsoft compiler (MSVC)** from the [Visual Studio Build Tools](https://aka.ms/vs/17/release/vs_BuildTools.exe) and install the **"Desktop development with C++"** workload.

   - This step is not needed if you already have **Visual Studio** installed.
   - **wiRedPanda** also compiles with **GCC/Clang** but on Windows the **Microsoft compiler (MSVC)** is 6x faster.
   ⚠️ **Important:** On Windows, avoid deep folder paths (>260 characters). Clone wiRedPanda close to the root (e.g., `C:\Dev\wiRedPanda`).

4. **Install Qt 6** from the [Qt open source installer](https://www.qt.io/download-qt-installer-oss).

   - Use the latest Qt 6 version available, select **"MSVC 2022 64-bit"**, and in **"Additional Libraries"**, select **"Qt Multimedia"**.

5. **Clone the repository** to your computer.

   **Note**: Do not use the **"Download ZIP"** button, as it does not include the `.git` folder, preventing you from committing changes.

   - **Using GitHub Desktop**: Click the green **"<> Code"** button on the repository homepage, then click **"Open with GitHub Desktop"** to clone the repository into your chosen folder.
   - **Using Git directly**: Run the following command:

     ```sh
     git clone https://github.com/GIBIS-UNIFESP/wiRedPanda
     ```

6. **Open Qt Creator** and click **"Open Project"**. Navigate to the **wiRedPanda** folder and select the `CMakeLists.txt` file.

7. **Compile and run** by clicking the **Play** button (bottom left).

8. **Done!** 🎉

### Windows Troubleshooting

- **CMake not found:** Ensure Qt Creator's CMake is in PATH or install CMake separately
- **MSVC not detected:** Run Qt Creator from Visual Studio Developer Command Prompt
- **Path too long errors:** Move project closer to root directory (e.g., `C:\Dev\`)

## Linux Installation Guide

1. **Install Git**:

   ```sh
   sudo apt-get install git
   ```

2. **Install GCC**:

   ```sh
   sudo apt-get install build-essential
   ```

3. **Install Qt 6**:

     ```sh
     sudo apt-get install qt6-base-dev qt6-multimedia-dev libqt6svg6-dev
     ```

4. **Clone the repository** to your computer:

   ```sh
   git clone https://github.com/GIBIS-UNIFESP/wiRedPanda
   ```

5. **Open Qt Creator** and click **"Open Project"**. Navigate to the **wiRedPanda** folder and select the `CMakeLists.txt` file.

6. **Compile and run** by clicking the **Play** button (bottom left).

7. **Done!** 🎉

### Linux Troubleshooting

- **Qt version conflicts:** Ensure Qt 6.2+ is installed and no conflicting Qt5 is in PATH
- **Missing dependencies:** Run `sudo apt-get install cmake` if CMake is missing
- **Permission denied:** Ensure you have write permissions in the clone directory

## macOS Installation Guide

1. **Install Git**:

   ```sh
   brew install git
   ```

2. **Install Xcode Command Line Tools**:

   ```sh
   xcode-select --install
   ```

3. **Install Qt 6**:

     ```sh
     brew install qt
     ```

4. **Clone the repository** to your computer:

   ```sh
   git clone https://github.com/GIBIS-UNIFESP/wiRedPanda
   ```

5. **Open Qt Creator** and click **"Open Project"**. Navigate to the **wiRedPanda** folder and select the `CMakeLists.txt` file.

6. **Compile and run** by clicking the **Play** button (bottom left).

7. **Done!** 🎉

### macOS Troubleshooting

- **Code signing issues:** Disable code signing in project settings for local development
- **Qt not found:** Add Qt to PATH: `export PATH="/usr/local/opt/qt/bin:$PATH"` (Intel) or `export PATH="/opt/homebrew/opt/qt/bin:$PATH"` (Apple Silicon)
- **Xcode license:** Accept license with `sudo xcodebuild -license accept`

## Building from Command Line

### Using CMake Presets (Recommended)

wiRedPanda provides CMake presets for a streamlined build experience. The Ninja build system is **required**.

**Prerequisites**: Install Ninja build system:

- **Ubuntu/Debian**: `sudo apt install ninja-build`
- **macOS**: `brew install ninja`
- **Windows**: Download from [ninja releases](https://github.com/ninja-build/ninja/releases) or use `choco install ninja`

```bash
# Configure with a preset
cmake --preset debug          # Debug build
cmake --preset release        # Release build

# Build with a preset
cmake --build --preset debug
cmake --build --preset release

# Run tests with a preset (parallel execution, output on failure)
ctest --preset debug

# Run the application
./build/wiredpanda            # Linux/macOS
.\build\wiredpanda.exe        # Windows
```

**Available presets:**

| Configure Preset  | Purpose                                                                            |
|-------------------|------------------------------------------------------------------------------------|
| `debug`           | Debug build with full symbols                                                      |
| `release`         | Optimized release build                                                            |
| `relwithdebinfo`  | Release with debug info                                                            |
| `coverage`        | Code coverage analysis (GCC/Clang)                                                 |
| `asan`            | Address Sanitizer                                                                  |
| `tsan`            | Thread Sanitizer                                                                   |
| `ubsan`           | Undefined Behavior Sanitizer                                                       |
| `msan`            | Memory Sanitizer (Clang only)                                                      |
| `macos-universal` | Release build with universal x86_64+arm64 macOS binaries (Darwin only)             |
| `fuzzer`          | Clang libFuzzer harnesses + ASan + UBSan (see [Testing and CI](Testing-and-CI.md)) |
| `fuzzer-coverage` | Source-based coverage report over the fuzz corpus, no sanitizers                   |
| `sentry-crashpad` | RelWithDebInfo build with the Sentry crashpad backend                              |
| `sentry-breakpad` | RelWithDebInfo build with the Sentry breakpad backend (Darwin only)                |

### Using CMake Directly

If you prefer manual configuration:

```bash
# Configure and build (Qt auto-detected, prefers Qt6)
cmake -B build -G Ninja
cmake --build build

# Or specify Qt path explicitly
cmake -B build -G Ninja -DCMAKE_PREFIX_PATH=/path/to/qt6
cmake --build build

# Run
./build/wiredpanda  # Linux/macOS
.\build\wiredpanda.exe  # Windows
```

## Advanced Setup (Optional)

### Using VS Code as Git Mergetool

1. **Configure Git to use VS Code** as your merge and diff tool:

   ```sh
   git config --global merge.tool vscode
   git config --global mergetool.vscode.cmd 'code --wait $MERGED'
   git config --global diff.tool vscode
   git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'
   ```

2. **Use the mergetool** when resolving conflicts:

   ```sh
   git mergetool
   ```

### Configuring VS Code in GitHub Desktop

1. **Open GitHub Desktop** and go to **File > Options** (Windows) or **GitHub Desktop > Preferences** (macOS).

2. **In the Integrations tab**, set:
   - **External editor**: Visual Studio Code
   - **Shell**: Command Prompt, PowerShell, or your preferred terminal

3. **Use "Open in Visual Studio Code"** button in GitHub Desktop to open your repository in VS Code.

### Using VS Code to Compile/Run wiRedPanda

1. **Install required extensions**:
   - **C/C++** (Microsoft)
   - **CMake Tools** (Microsoft)
   - **CMake** (twxs) - for syntax highlighting

2. **Open the wiRedPanda folder** in VS Code.

3. **Configure CMake**:
   - Press `Ctrl+Shift+P` and run **"CMake: Select a Kit"**
   - Choose your compiler (MSVC, GCC, or Clang)
   - Press `Ctrl+Shift+P` and run **"CMake: Configure"**

4. **Build the project**:
   - Press `Ctrl+Shift+P` and run **"CMake: Build"**
   - Or use the CMake Tools extension buttons in the status bar

5. **Run wiRedPanda**:
   - Press `Ctrl+Shift+P` and run **"CMake: Run Without Debugging"**
   - Or press `F5` to run with debugging

### Faster Compilation with ccache

**ccache** speeds up recompilation by caching previous compilation results. Typical speedup: 5-10x for rebuilds.

#### Windows (with MSVC)

1. **Download ccache** from [ccache releases](https://github.com/ccache/ccache/releases)
2. **Extract** and add to your PATH
3. **Set environment variables**:

   ```cmd
   set CCACHE_DIR=C:\ccache
   set CC=ccache cl
   set CXX=ccache cl
   ```

#### Linux

1. **Install ccache**:

   ```sh
   sudo apt-get install ccache
   ```

2. **Configure CMake** to use ccache:

   ```sh
   cmake -B build -G Ninja -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache
   cmake --build build
   ```

#### macOS

1. **Install ccache**:

   ```sh
   brew install ccache
   ```

2. **Configure CMake** to use ccache:

   ```sh
   cmake -B build -G Ninja -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_C_COMPILER_LAUNCHER=ccache
   cmake --build build
   ```

## Common Build Errors

### All Platforms

- **🔴 CMake version mismatch**  
  Solution: Update CMake to 3.27+ or use Qt Creator's bundled CMake

- **🔴 Qt modules not found**  
  Solution: Ensure Qt Multimedia and Qt SVG modules are installed

- **🔴 Compiler version too old**
  Solution: Update to a compiler with C++20 support (GCC 10+, Clang 10+, MSVC 2019 16.10+)

## Next Steps

Now that your development environment is ready:

### 🚀 **Start Contributing**

- 📚 **Learn Git workflows** → [Git Guide](Git-Guide.md) (essential for all contributors)
- 🌍 **Quick contribution: Translations** → [Translation Guide](How-to-translate.md) (no coding required)
- 🔧 **Advanced: Create custom elements** → [Element Creation Guide](How-to-create-a-new-logic-element.md)

### 📖 **Deepen Your Understanding**

- 📖 **Developer onboarding** → [Developer Guide](Developer-Guide.md) (learning path, starter tasks, key files)
- 🏛️ **Codebase architecture** → [Architecture Overview](Architecture-Overview.md) (project structure, layers, core types)
- 🔬 **How wiRedPanda's simulation works** → [Simulation Guide](Simulation.md)
- 🧪 **Testing and CI** → [Testing and CI](Testing-and-CI.md) (writing tests, coverage, sanitizers)
- 🏠 **Back to overview** → [Home](Home.md)

### 🆘 **Need Help?**

- 🐛 **Report issues**: [GitHub Issues](https://github.com/GIBIS-UNIFESP/wiRedPanda/issues)
- 💬 **Ask questions**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)

---

**Ready to contribute to wiRedPanda?** Your development environment is set up and ready to go! 🚀
