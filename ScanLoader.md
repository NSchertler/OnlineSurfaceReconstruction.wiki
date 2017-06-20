Scan loaders are responsible for loading new scans into the OSR application.
We provide a couple of basic loaders that load from a file or that load procedural data.
Additional scanners can be integrated directly in the OSR application by implementing a new `ScanLoader`.

All scan loaders inherit from the abstract base class `osr::gui::loaders::ScanLoader`.
The interface of this class is quite simple:

	class ScanLoader : public GUIObject
	{
	public:
		virtual ~ScanLoader();
		
		virtual void setup(nanogui::Window* window);
		boost::signals2::signal<void(Scan*)> NewScan;		
	};
	
Inheriting from `GUIObject` allows the scan loader to render to the screen and to react to user input if necessary.
The `setup()` method is called with the main nanogui window as parameter (the panel that contains all setting controls) and can be used to modify the GUI (e.g. by adding more buttons).
`NewScan` is a signal that the scan loader must call whenever it decides to provide a new scan.
It can be called like a method, e.g. `NewScan(new Scan(...))`.
The initiative for this lies with the scan loader (which it can delegate to the user with the help of buttons etc.)
All methods have empty default implementations, such that new classes only need to override the relevant methods.

Steps to add new scan loaders
--

Adding a new scan loader is quite simple.
1. Create a new class, which you derive from `ScanLoader`. Use the existing implementations `FileScanLoader` and `ProceduralScanLoader` as a reference. The `DavidViveScanLoader` is an example of a more involved scan loader that interfaces with the scanning system as presented in the paper.
2. Register an object of the new loader in the constructor of `osr::gui::Viewer`. E.g. `scanLoader.push_back(new MyNewScanLoader())`