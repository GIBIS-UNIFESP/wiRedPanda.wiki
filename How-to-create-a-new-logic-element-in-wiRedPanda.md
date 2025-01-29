## 1. Open Inkscape (or another vector graphics editor of your choice)
   - Design the vector image
   - Save the file in svg format into `wiRedPanda/app/resources/`  
   - Depending on the type of logic element you may also place it in a specific subfolder (input/output/etc)

## 2. Open Qt Creator
2.1. Open the **wiRedPanda** project  

2.2 Create the new element class
   - Right click on `app/config/element` folder and click on `Add New...`
   - Select `C++ Class` and click `Choose`
   - Write the class name and leave the rest as is and click `Next >` and `Finish`
   - Write the code for the new element (`and.h/and.cpp` is a simple class that can be used as reference)

2.3 Open `ElementFactory::buildLogicElement` (Ctrl + K then type `: ElementFactory::buildLogicElement`)  
See if you can use one of the existing LogicElement classes (LogicInput/LogicOutput/LogicNone)  
If not:
   - Right click on `app/config/logicelement` folder and click on `Add New...`
   - Select `C++ Class` and click `Choose`
   - Write the class name (prefix it with "Logic") and leave the rest as is and click `Next >` and `Finish`
   - Write the code for the new element (`logicand.h/logicand.cpp` is a simple class that can be used as reference)

2.6. Open `MainWindow::populateLeftMenu` (Ctrl + K then type `: MainWindow::populateLeftMenu`)
   - Add the new element in the appropriate menu

2.7. Open `enums.h` (Ctrl + K then type `enums.h`)
   - Add a new entry in `ElementType` with the same name as the class created in step 2.2 and use the highest number + 1 as id

2.8. Add the created image to the resource file
   - Find the `.qrc` file in the same folder as where you saved the image file
   - Right click the file and click "Open in Editor"
   - Click the "Add Files" button to add your image

2.9. Open `ElementFactory::buildLogicElement` (Ctrl + K then type `: ElementFactory::buildLogicElement`)
   - Add your created classes to the switch/case
   - `#include yourclass.h` in the beggining of the file 
