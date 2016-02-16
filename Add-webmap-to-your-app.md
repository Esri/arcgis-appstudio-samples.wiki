AppStudio is packaged with ArcGIS Runtime for QT behind the scenes for ArcGIS based functionality like showing map control, adding layers. In you app you can access the ArcGIS Runtime by importing the following:

```
import ArcGIS.AppFramework.Runtime 1.0
```

ArcGIS Runtime at 10.2.x does not support WebMap spec natively. So each API which is built on top of the core like the iOS, Android, .net have their own implementation and support for WebMaps. Unfortunately the ArcGIS Qt/QML API does not support webmaps at all. 

**AppStudio AppFramework to the rescue!**
In AppStudio AppFramework we have tried our best and added support for WebMap. We have extended the Map object and added WebMap specific functionality and code to handle the JSON based spec. So things like popups, layer order, layer overrides etc.. has been implemented. Though not perfect it generally works pretty well. We have our MapViewer template app based on this implementation. 

Here is a basic code sample of using WebMap in your AppStudio App:

1. Import the WebMap library
 ```
 import ArcGIS.AppFramework.Runtime.WebMap 1.0
 ```
2. Add WebMap to your app
 ```
 WebMap {
        id: map

        anchors.fill: parent
        wrapAroundEnabled: true

        webMapId: "4778fee6371d4e83a22786029f30c7e1"
 }
 ```
_Remember: WebMap extends Map. So all the properties and signals and event handlers are all available. On top of this you get webmap specific properties and events._

- Properties
 - webMapInfo : Raw JSON representation of the webmap itself
 - legendModel: Listmodel of legends of layers in the webmap
 - boormarksModel: Listmodel of bookmarks defined in the webmap
 - portal: Portal object to be used to get the webmap. By default its ArcGIS Online. You can use this to set credentials or even change portals as needed.
 - webmapLayersCount: Total layers in webmap
 - operationalLayersCount: Total layers defined as operational layers in the webmap
 - basemapLayersCount: Total layers defined as basemap layers in the webmap

-Signals
 - onWebmapError(message) 