Command Line Mode
==
The application supports operation via the command line. 
However, features are limited and no interactivity is supported.
The command line is mainly intended to generate reference reconstructions from single scans.

The following arguments are supported:

	-i %path         Specify the path of the input file (.obj, .ply, .xyz)
	-o %path         Specify the path of the output file (.ply)
	--sym {4, 6}     Specify the field symmetry
	--scale %f       Specify a multiplier for the automatically determined scale
	--smooth [0, 1)  Specify the detail map smoothness
	--tri            Triangulate the final result
	  
The default values are
    sym = 4
    scale = 1
    smooth = 0.8    
	  
Example usage:

    OnlineSurfaceReconstruction -i MyScan.xyz -o MyReconstruction.ply --sym 6
	
GUI Mode
==

The application starts with the following screen:

![Startup of application](res/ScreenshotBlank.jpg)

The elements from top to bottom are used for the following functionalities:

- **Scale** determines the target edge length. This is approximated when you load a scan but you can modify it. If you modify it when you already have a reconstruction, go to **Advanced Options/Optimize All** to update the reconstruction.
- **Max Registration Error** is the maximum search radius that is used during correspondence search of fine registration. If you get inplausible registration results, it might help to increase this value.
- **Undo Last Registration** resets the scan that has been registered last to its previous alignment. This can only be done once.
- **Smoothness** is equivalent to the λ parameter in the paper and determines the smoothness of the fitted detail maps.
- **Load Data** lets you load a single file. If the file is a composite file that references other files, you are also able to load multiple scans with this button. For more information about file loading, see the according section.
- **Load Directory** lets you load an entire directory by picking any file withing the directory to be loaded. The application will load all files that it recognizes by extension.
- **Load Procedural** generates a simple infinite example scan.
- The following slider lets you choose the level of the hierarchy for display of underlying data (points, normals, neighbor graph; see advanced options).
- The following empty space will display a list of loaded scans.
- **Show Scans** lets you enable or disable display of the loaded scans.
- **Show Extracted Mesh** lets you enable or disable display of the reconstruction.
- **... as wireframe** shows the fine reconstruction as wireframe.
- **Coarse Wireframe Overlay** should be self-explanatory.
- **Integrate All** automatically integrates one scan after another into the reconstruction.
- **Tools** lets you activate the according tool. See the according section for more details.

There are more options in the advanced options menu (and possibly even more if you compiled with `OSR_DEBUG_VISUALIZATION`:

- **Save Project** lets you save the current reconstruction and settings (including all internal data) to a binary file.
- **Focus Camera On Project**. If this is activated, the camera will focus on the bounding box of the reconstruction when you load a project.
- **Load Project** lets you load a previously saved `.osr` file.
- **Take Screenshot** takes a high-resolution screenshot without the GUI (4096 x 3072 px).
- **Cut off scans vertically** removes all points from new scans whose y-coordinates fall below a given threshold. This threshold can be defined with the following **Cut-off height**.
- **Subsampling of scans** lets you use only a portion of the input scan when integrating them in the reconstruction.
- **Register Scans When Integrating All** performs a fine-registration of every scan to the hierarchy when you use the **Integrate All** function.
- **Clean Scans When Integrating All** removes all points that overlap existing points in the hierarchy when you use the **Integrate All** function.
- **Optimize All** performs a re-optimization and extraction on everything in the hierarchy.
- **Reset** cleans the hierarchy, reconstruction, and removes all loaded scans.
- **Show Input Point Cloud** shows all points that have been integrated in the reconstruction (i.e. those which are available in the hierarchy).
- **Show Normals** shows the normals of points in the hierarchy.
- **Show Adjacency** shows the asymmetric neighbor graph of the points in the hierarchy. Symmetric edges will be shown white. For asymmetric edges, the source part of the edge is red and the target part is blue.
- **Show Orientation Field** shows the optimized orientation field as crosses for every point.
- **Show Position Field** shows the position field as green dots for every point.
- **Highlight Boundary** activated or deactivates boundary highlight of the reconstruction.
- **Export Coarse Mesh** exports the coarse mesh without any detail information.
- **Export Coarse Tessellated Wireframe** exports the coarse wireframe as an overlay over the fine mesh.
- **Export Fine Mesh** exports the tessellated mesh with baked details.

Basic Workflow
-
First, start by loading scans into the application. 
Either from files or by scanner-specific [ScanLoaders](ScanLoader).
These scans will then be displayed in the scan list of the main window:

![Scan List](res/ScanList.jpg)

The name of every scan is followed by a couple of buttons with the following functionality:

- **P** shows or hides the scan's point data. If the scan has faces, it will be rendered as a surface.
- **N** shows or hides the scan's normals.
- **MR** lets you perform a manual 2-click coarse registration. For details see the Tools section.
- **R** lets you perform a fine registration of the scan to the existing points in the hierarchy. Be sure to use resonable values for the **Max Registration Error**.
- **C** removes all points in the scan that overlap existing points in the hierarchy.
- **+** integrates the scan into the hierarchy and performs re-optimization and updates the extracted mesh.
- **-** removes the scan from the list.

After loading the scans, you usually register them to the hierarchy using a combination of manual coarse and fine registration.
After that, you can integrate the scans into the hierarchy and update the reconstruction.

**At this point, there is no undo-functionality. I.e., it is not easy to remove an entire scan from the hierarchy without removing other points as well (e.g. with the Clean Tool). So be sure that the registration is correct or you will mess up the data in the hierarchy.**

Data Loading
--

The application supports a variety of data formats and performs additional preprocessing if necessary.
If you load a directory that contains both `.3d` and according `.frames` files, the application will load the scans with the correct transform and it will not load the scans twice.

If no normals are present in the scan, they will be calculated during preprocessing.
If the scan is a depth image (i.e. it contains faces), point normals will be calculated as averages of incident face normals.
If faces are not present, normals will be calculated with a simple PCA approach and oriented such that they point towards the local origin of the scan.
Note that the reconstruction pipeline does not need high-quality normals.
In fact, normals that vary smoothly along the surface are desirable.
A correct orientation is crucial, however.

If the scans do not have color, the application will calculate artificial colors based on a volumetric color function.
This has only been introduced in order to test the color fitting functionality and kept thereafter.

Tools
--
The application provides a set of tools that allow you to modify scans and data in the hierarchy.

### Manual Coarse Registration
In order to compensate for translational registration errors of scans, the manual coarse registration tool (**MR**) can be used.
You must already have a reconstructed surface for this to work.

1. Activate the manual coarse registration tool for the scan that you wish to register.
2. The application will now show only this scan (make sure that **Show Scans** is activated).
3. Select a point (by clicking while holding down the Ctrl key) for which you know a correspondence in the reconstruction.
4. The application will now show only the reconstructed surface (make sure that **Show Extracted Mesh** is activated).
5. Select the corresponding point in the same way.

After this procedure, the scan is moved such that the corresponding points coincide.

### Fill Holes Tool
In order to fill holes, we employ a RBF-based heightfield fit over a portion of the points integrated in the hierarchy. 
To fill a hole, perform the following steps:

1. Activate the tool
2. Whenever the mouse is over a part of the surface, you will see a selection sphere. This sphere lets you pick the points that you want to use for reconstruction. You can change the size of the sphere with the mouse wheel while holding down the Ctrl key. Place a couple of those spheres around the hole by clicking while holding down the Shift key.
3. Click **Calculate Basis** in the auxiliary window in the top right corner. This will display a plane over which the RBF will be defined.
4. Now you can add more points by holding down the left mouse button and the Ctrl key and moving the mouse over the plane. This will generate new points within the sphere. You may again change the size of the sphere with the mouse wheel while holding down the Ctrl key. If now points are generated, the RBF might not pass through the sphere. In this case, try enlarging the sphere.
5. As soon as you release the mouse button, the new points will be added as a new scan and you can integrate them in the hierarchy.

In practice, this may look as follows:

![Fill Holes - Define Basis](res/FillHole1.jpg)

![Fill Holes - Add Points](res/FillHole3.jpg)

![Fill Holes - Added to Reconstruction](res/FillHole4.jpg)

### Delete Points Tool

This is a rather simple tool.
It deleted all points within the selection.
After you activate the tool, you can modify the selection by moving the mouse over a surface (which will present you the selection sphere).
You can change the size of the sphere with the mouse wheel while holding down the Ctrl key.
When you click while holding down the Ctrl key, all points within the selection will be deleted.

### Smooth Tool

The smooth tool allows you to smooth the points in the hierarchy with a simple Gaussian.
You can modify the relative smoothing amount in the three principal axes within a point's local coordinate system defined by its orientation field, e.g. it might be beneficial to smooth only in the normal direction.
These relative smoothing amounts can be chosen with the three sliders in the top right corner.
The **U** direction is the direction indicated by the red line when you move your mouse over the surface.
This direction can be changed with the mouse wheel by holding down the Shift key.
The **V** direction is the direction perpendicular to that and **N** denotes the normal direction.

In order to apply the smoothing, you need to define a region in which you smooth and a neighbor search radius.
Both are defined with the selection spheres introduced earlier.
You can change the size of the region with Ctrl + mouse wheel and the neighbor search radius with Ctrl + Shift + mouse wheel.

After you have set up these parameters, you can start smoothing by holding down the Ctrl key and the left mouse button and moving the mouse over the surface.
The points that are modified will be shown during this process.
After you release the mouse button, the data is automatically integrated in the hierarchy and the mesh is updated.