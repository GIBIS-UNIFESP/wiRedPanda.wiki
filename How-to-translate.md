# Translation Guide

Help make wiRedPanda accessible to users worldwide by contributing translations!

## Quick Start

🌐 **Web-based translation** (no installation needed) → [Use Weblate](#using-weblate-recommended-for-web-based-translation)  
💻 **Offline translation** (for advanced users) → [Use Qt Linguist](#using-qt-linguist-advancedoffline-translation)

## Translation Status

[![Translation status](https://hosted.weblate.org/widget/wiredpanda/multi-auto.svg)](https://hosted.weblate.org/engage/wiredpanda/)

**Want to add a new language?** Anyone can start translating wiRedPanda into their language on Weblate! Simply visit our [Weblate project page](https://hosted.weblate.org/projects/wiredpanda/) and request your language to be added.

## Using Weblate (Recommended for Web-based Translation)

**Weblate** is our web-based translation platform that makes contributing translations easy without needing to install any software.

1. **Visit our Weblate project**: [https://hosted.weblate.org/projects/wiredpanda/](https://hosted.weblate.org/projects/wiredpanda/)

2. **Create an account** or sign in with your GitHub, Google, or other supported accounts.

3. **Select your language** from the available languages, or start a new language translation if yours isn't listed yet.

4. **Start translating**:
   - Click on your language to see the list of translatable strings
   - Use the web interface to translate untranslated strings
   - Review and improve existing translations
   - Weblate will automatically handle file formats and technical details

5. **Automatic integration**: Your translations will be automatically synchronized with the main repository.

6. **Done!** 🎉 Your contributions will be included in the next release.

### Benefits of using Weblate

- ✅ No software installation required
- ✅ Real-time collaboration with other translators
- ✅ Translation memory and consistency checks
- ✅ Automatic quality checks and suggestions
- ✅ Progress tracking and statistics
- ✅ Mobile-friendly interface

## Translation Guidelines

### Best Practices

1. **Consistency**: Use consistent terminology throughout (e.g., always translate "gate" the same way)
2. **Context**: Consider where the text appears in the UI
3. **Length**: Try to keep translations similar in length to the original
4. **Technical terms**: Some technical terms may be better left untranslated
5. **Placeholders**: Never translate placeholders like `%1`, `%s`, or `{0}`
6. **Shortcuts**: Preserve keyboard shortcuts (e.g., `&File` where & indicates the shortcut key)

## Using Qt Linguist (Advanced/Offline Translation)

### Prerequisites

- wiRedPanda development environment set up → [Development Setup](How-to-setup-environment.md)
- Qt Linguist installed (comes with Qt)

### Windows Instructions

1. Open **Qt 6 terminal** from the Start menu.
2. If using **Qt 6 (MSVC 2022 64-bit)**:
   - If you have **Visual Studio** installed, run: `C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat`
   - If you only installed the **command-line compiler**, run: `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat`
3. Navigate to the `wiRedPanda` source code folder:

   ```cmd
   cd C:\path\to\wiRedPanda
   ```

### Linux/macOS Instructions

1. Open a terminal and navigate to the wiRedPanda source folder:

   ```bash
   cd /path/to/wiRedPanda
   ```

### Translation Process (All Platforms)

1. **Update translation files** from source code (also prunes obsolete/unused strings, so re-run
   this any time after translating to clean up):

   ```bash
   cmake --build build --target update_translations
   ```

2. **Open Qt Linguist**:
   - Windows: Launch from Start menu
   - Linux: Run `linguist` in terminal
   - macOS: Run `linguist` or find in Qt installation

3. **Load translation files**:
   - Open `.ts` files from `App/Resources/Translations/`
   - ⚠️ Do NOT edit `wpanda_en.ts` (reference file only)
   - 💡 Open multiple `.ts` files simultaneously for easier cross-referencing

4. **Translate strings**:
   - Use "Next Unfinished" (Ctrl+J) to find untranslated strings
   - Enter translations in the translation field
   - Mark as "Done" when satisfied
   - Save regularly (Ctrl+S)

5. **Build the app** — translations are compiled and merged directly into the binary
   automatically as part of the normal build (via Qt's `qt_add_translations()`), so there's no
   separate "compile translations" step to run:

   ```bash
   cmake --build build
   ```

6. **Test your translations**:
   - Run wiRedPanda
   - Change language via the **Language** menu in the menu bar
   - Verify translations appear correctly

7. **Submit your work**:
   - Commit changes to `.ts` files
   - Create pull request → [Git Guide](Git-Guide.md)

8. **Done!** 🎉

## Testing Your Translations

1. **Build wiRedPanda** with your translations
2. **Change language** via the **Language** menu in the menu bar
3. **Check for**:
   - Text overflow or truncation
   - Correct context and meaning
   - Consistency across the interface
   - Proper handling of special characters

> **Note**: standard Qt dialog chrome (e.g. the native file-open dialog's own buttons) is
> translated by merging in Qt's own upstream `qtbase` translations at build time
> (`MERGE_QT_TRANSLATIONS`), separately from wiRedPanda's own `.ts` catalog. Qt doesn't ship an
> upstream translation for every language wiRedPanda supports, and a couple of wiRedPanda's
> locale codes don't exactly match Qt's own (e.g. `pt` vs. Qt's `pt_BR`, `zh_Hans`/`zh_Hant` vs.
> Qt's `zh_CN`/`zh_TW`) — for those languages, wiRedPanda's own UI is still fully translated, but
> a few standard OS-level dialog strings may fall back to English. That's a Qt-upstream gap, not
> an incomplete wiRedPanda translation.

## Getting Help

- **For Weblate**: Use the built-in help system or visit the [Weblate documentation](https://docs.weblate.org/)
- **For Qt Linguist**: Check the [Qt Linguist Manual](https://doc.qt.io/qt-6/qtlinguist-index.html)
- **Translation questions**: Ask in [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)
- **Report issues**: [GitHub Issues](https://github.com/GIBIS-UNIFESP/wiRedPanda/issues)

## Next Steps

Congratulations on contributing to wiRedPanda's internationalization! 🌍

### 🚀 **Continue Contributing**

- 📚 **Learn Git workflows** (for advanced translation contributions) → [Git Guide](Git-Guide.md)
- 👨‍💻 **Try code contributions** → [Development Setup](How-to-setup-environment.md)
- 🏠 **Explore other ways to help** → [Home](Home.md)

### 📖 **Learn More**

- 🔬 **Understanding wiRedPanda's internals** → [Simulation Guide](Simulation.md)
- 🔧 **Advanced development** → [Element Creation Guide](How-to-create-a-new-logic-element.md)

### 🤝 **Stay Connected**

- 💬 **Join discussions**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)
- ⭐ **Star the project**: [GitHub Repository](https://github.com/GIBIS-UNIFESP/wiRedPanda)

---

**Thank you for making wiRedPanda accessible to more people around the world!** 🙏
