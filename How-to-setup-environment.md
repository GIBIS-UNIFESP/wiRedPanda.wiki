## Windows Installation Guide

1. Download **Git** [here](https://git-scm.com/downloads).
   - During installation, you will be asked several configuration questions; you can keep all the defaults.
2. (Optional) Download **GitHub Desktop** [here](https://desktop.github.com/download/).
3. Download the **Microsoft compiler (MSVC)** [here](https://aka.ms/vs/17/release/vs_BuildTools.exe) and install the **"Desktop development with C++"** workload.
   - **wiRedPanda** also compiles with **GCC/Clang** but on Windows the **Microsoft compiler (MSVC)** is 6x faster.
4. Download **Qt** [here](https://www.qt.io/download-qt-installer-oss).
   - **For Qt5**: Check the **"Archive"** filter, then select **"MSVC 2019 32-bit"** under Qt 5.15.2.
   - **For Qt6**: Use the latest version available, select **"MSVC 2022 64-bit"**, and in **"Additional Libraries"**, select **"Qt Multimedia"**.
5. Clone the repository to your computer.
   - **Using GitHub Desktop**: Click the green **"<> Code"** button on the repository homepage, then click **"Open with GitHub Desktop"** to clone the repository into your chosen folder.
   - **Using Git directly**: Run the following command:
     ```sh
     git clone https://github.com/GIBIS-UNIFESP/wiRedPanda
     ```
   - **Note**: Do not use the **"Download ZIP"** button, as it does not include the `.git` folder, preventing you from committing changes.
6. Open **Qt Creator** and click **"Open Project"**. Navigate to the **wiRedPanda** folder and select the `WPanda.pro` file.
7. Click the **Play** button (bottom left) to compile and run.
8. **Done!** 🎉

Optional:
1. Download **Visual Studio Code** [here](https://code.visualstudio.com/download) for its difftool/mergetool.
**TODO**: show how to use the mergetool

## Linux Installation Guide

## macOS Installation Guide