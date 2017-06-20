Welcome to the Online Surface Reconstruction wiki! 
This wiki contains code documentation for the application in the main repository. 
The documentation is still under construction, more information will be added over time.

Software Architecture
--

The individual aspects of the Online Surface Reconstruction pipeline are separated into distinct classes and can be exchanged easily. 
All classes and functions live in the `osr` namespace and possibly sub-namespaces thereof.
The following figure shows an overview of the software architecture.

![Software Architecture](wiki/res/Overview.jpg)

The application can be run in GUI mode or as a command line application.
The `main()` entry point dispatches the startup to either the `Viewer` (in case of GUI mode) or the `BatchSession` (in case of command line mode).

Both modes hold a `DataBase` object that is responsible for maintaining and processing data.
The only difference between the two specializations `Data` and `DataGL` is that `DataGL` also holds data that are necessary for OpenGL rendering.
Otherwise, the two classes are equivalent.

The data object in turn encapsulates the various aspects in separate sub-objects:
- **`MeshSettings`**: This object holds the reconstruction parameters.
- **`Optimizer`**: This object is responsible for optimizing the fields.
- **`THierarchy`**: This object is responsible for maintaining the input point data in a hierarchical fashion and for issuing optimization calls for the fields. The actual type of this object is typedef'd in `HierarchyDecl.h` and `HierarchyDef.h` in order to allow exchangeability.
- **`Scan`**: Every scan object holds input data from a single scan. This must always include point positions and may also include point normals, colors, and adjacency information. The scans that are held in the data object have not been integrated in the hierarchy yet. As soon as they are integrated, they will be removed from the data object.
- **`ExtractedMesh`**: This object is responsible for maintaining the result of the surface reconstruction in form of a mesh. The `THierarchy` is responsible for passing a set of modified points as soon as the fields change due to optimization.


GUI Mode
--
GUI mode provides additional functionality over command line mode.
The following section contains GUI mode-specific documentation.
- [ScanLoader - Interfacing with other scanners](ScanLoader)
- [HierarchyTools - Modifying point data](Tools)

to be continued...