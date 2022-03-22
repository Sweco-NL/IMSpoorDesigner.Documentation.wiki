**NOTE:** Links to other pages are only accessible for internal users
***

|Version|Release Date|Release Notes|
|---|---|---|
|**1.1.3.0**|Not Released|Release Expected after 01-04-2022|
|**1.1.2.0**|Released|Released on 10-03-2022|
|**1.1.1.0**|Released|Released on 31-01-2022|
|**1.1.0.1**|Released|Released on 16-12-2021|


## Release Details
### Version 1.1.3.0
**Added Features**
* Snap mode was added to the IMSpoorDesigner for snapping on object on the map (Press CTRL to activate)

**Improved Features**
* The inferace for manually generating combined routes was improved and selection by map was added
* The selection logic is improved. Multiple selection was added 

**Removed Features**
* _There were no features removed_

### Version 1.1.2.0
**Added Features**
* Added Temporary Shunting Areas and Stop Connections to the TreeView and MapView
* Added shortcut (F5) for refreshing the MapView
* Added Measurement functionality, the user is now able to measure between two points or measure between two TrackAssets. Previous measurements are listed in the Measurement Tab
* Multiple geographic design functionalities were added to the IMSpoorDesigner such as: moving a TrackAsset along a track and perpendicular to a track (offset)
* Multiple selection cycle menu on MAP (for selecting overlaying objects)
* Show and analyze railconnection references on map
* Added option to export IMX to EsriJson
* Switch.FoulingPoints are now shown on the map when in the IMX

**Improved Features**
* Improved UI by adding dropdown buttons in the main Ribbon
* Improved Gradient Markers Export functionality by adding the X, Y and KM Value
* Icons were added for multiple missing signs
* A minor fix for getting the correct KM value was implemented

**Removed Features**
* Removed Changes Report functionality

### Version 1.1.1.0
**Added Features**
* Project metadata can be adjusted from now on. This could be done by pressing on the "Project Metadata" button in the project tab of the IMSpoorDesigner
* CES-Markers are now shown on the map when in the IMX
* Audio-Frequency-Joints are now shown on the map when in the IMX
* For Workzones, trackfragments can be generated and displayed on the map  when in the IMX 
* About buttons where added. In the IMSpoorDesigner there are two buttons added to link to the Release Notes page
* There was added content to the ProppertyViewModel tab. From now on the, By ProRail provided, description will be shown to inform the user about the selected object
* From now on CombinedRoutes can be generated manually by using the "Manually Generate CombinedRoutes" button in the Design tab of the IMSpoorDesigner. When pressing this button a new window will be opened where the route can be arranged. Click [here](https://github.com/Sweco-NL/IMSpoorDesigner/wiki/Commands) for more details
* Changes that were made between the two situations can be visualized by pressing the "Highlight Selected Situation Changes" button in the Tools tab of the IMSpoorDesigner. Click [here](https://github.com/Sweco-NL/IMSpoorDesigner/wiki/Commands) for more details

**Improved Features**
* From now entire groups can be deleted out of the TreeView. In the original situation, only single items out of a group could be removed
* The default selection behavior of the TreeView can from now on be disabled when needed. This can be done by pressing the "Disable Default Selection Behavoir" in the Settings tab of the IMSpoorDesigner
* ProppertyViewModels of TreeViewViewModels will, from now on, be generated when needed, instead of directly when loading the IMX. This way it can be done generically in the [ImxPropertyViewModelFactory](https://github.com/Sweco-NL/IMSpoorDesigner/blob/develop/ImxRepository/Imx%20Factories/Generic/ImxPropertyViewModelFactory.cs).
* The [IMXFeatureGenerator](https://github.com/Sweco-NL/IMSpoorDesigner/blob/develop/ImxMapViewer/MapViewGenerators/ImxMapViewGenerators/ImxFeatureGenerator.cs) was refactored in order to reduce the amount of overhead and duplicate code.
* The [IMXRenderers](https://github.com/Sweco-NL/IMSpoorDesigner/blob/develop/ImxMapViewer/MapViewGenerators/ImxMapViewGenerators/ImxRenderers.cs) where splitted up in two seperate renderers. One for the normal rendering and one for the [Verification Rendering](https://github.com/Sweco-NL/IMSpoorDesigner/blob/develop/ImxMapViewer/MapViewGenerators/ImxMapViewGenerators/ImxVerficationRenderers.cs).
* From now on a warning will be trown when a user is trying to open a unknown IMX version 
* From now on a warning will be trown when a PropertyViewModel could not be found
* The layer button inside the MapView was restyled

**Removed Features**
* _There were no features removed_