# Instructions

## 1. Open the Inkscape application
1.1. Design the IC  
1.2. Save in the `wiRedPanda-master/app/resources/` (may vary)  
    1.2.1. The saved format is `"SVG".svg`  
    1.2.2. In this case, the folder used was `memory/dark` and `memory/light`  

## 2. Open QT
2.1. Open the project in the `wiRedPanda-master/app` folder (Qt Project file format)  
2.2. Open `app/config/element/Headers` folder  
    2.2.1. Create a new `.h` file  
    2.2.2. Enter the file name (next)  
    2.2.3. Add the file to `element.pri`  
    2.2.4. Make the code (or adapt an existing one)  

2.3. Open the `app/config/element/Sources` folder  
    2.3.1. Create a new `.cpp` file  
    2.3.2. Enter the file name (next)  
    2.3.3. Add the file to `element.pri`  
    2.3.4. Make the code  

2.4. Open the `app/config/logicelement/Headers` folder  
    2.4.1. Create a new `.h` file  
    2.4.2. Enter the file name (next)  
    2.4.3. Add the file to `logicelement.pri`  
    2.4.4. Make the code  

2.5. Open the `app/config/logicalelement/Source` folder  
    2.5.1. Create a new `.cpp` file  
    2.5.2. Enter the file name (next)  
    2.5.3. Add the file to `logicelemente.pri`  
    2.5.4. Make the code (special attention to the `void Logic` function)  

2.6. Open the folder in `app/config/Sources/app`  
    2.6.1. Open the `mainwindow.cpp` file  
    2.6.2. Find the function `void MainWindow::populateLeftMenu` (~line 1200)  
    2.6.3. Add the name of the new element  

2.7. Open the folder in `app/config/Headers/app`  
    2.7.1. Open the `enums.h` file  
    2.7.2. Add the new element and a new code (needs to be unique)  

2.8. Add the created image to the `app/config/Resources/` (may vary)  
    2.8.1. Right-click then open in editor  
    2.8.2. In this case, add the images to `memory/light` and `memory/dark`  

2.9. Open the file in `app/config/Sources/elementfactory.cpp`  
    2.9.1. At the beginning of the file, add the `#include` of the `.h` file  
    2.9.2. At the end of the file, add the case of the element  
