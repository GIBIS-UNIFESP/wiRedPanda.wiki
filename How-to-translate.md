## Using Qt Linguist

1. Open **Qt 6.x terminal** from the Start menu (do not use **Qt 5**, as it will lead to problems).
2. If using **Qt 6.x (MSVC 2022 64-bit)**:
   - If you have **Visual Studio** installed, run: `C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat`.
   - If you only installed the **command-line compiler**, run: `C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Auxiliary\Build\vcvars64.bat`. 
3. Change to the `wiRedPanda` source code folder.
4. Run `lupdate-pro WPanda.pro` to update the translation files from the source code.
5. Open **Linguist 6.x** from the Start menu, then open the `.ts` files in `app/resources/translations`.
   - Do not open the `wpanda_en.ts` file as that is intended only for generating reference files for other languages.
   - You can open multiple `.ts` files simultaneously to make translating easier.
   - Use the "Next Unfinished" button to find untranslated strings and translate them.
   - Save the file, close Linguist, and go back to the terminal.
6. Run `lrelease-pro WPanda.pro`.
7. Run `lupdate-pro -no-obsolete WPanda.pro` to clean unused strings.
8. Commit your changes and push them.
9. **Done!** 🎉

## **TODO**
- Add Weblate/Transifex/POEditor instructions for web translating.
- Should translation commits always be done in a specific branch?
