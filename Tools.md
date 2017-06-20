Tools let the user modify point data within a hierarchy.
To add a new tool, do the following:

1. Implement a new class that you derive from `osr::gui::tools::Tool`. Use the existing tools as a reference.
2. Create a new field for an object of the new tool class in `osr::gui::Viewer`.
3. Instantiate a new object of the new tool class in `osr::gui::Viewer::SetupGUI()` and assign it to the new field you just created.
4. If the tool is not specific to a scan, call `SetupToolGUI()` after instantiating the object. If the tool is specific to a scan, add the necessary GUI elements in `SetupScanGUI()` and in the according callbacks, assign the new tool to `selectedTool` and call `selectedTool->enterTool()`.
5. In the destructor of `osr::gui::Viewer`, dispose of the tool object.