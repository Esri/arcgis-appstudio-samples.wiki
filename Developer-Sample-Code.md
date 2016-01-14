
## Check if device is offline
```
 property bool isOnline: true
  Connections {
        target: AppFramework.network.isOnline
        onIsOnlineChanged: {
            isOnline = AppFramework.network.isOnline
        }
    }

//----- OR ------
property bool isOnline: AppFramework.network.isOnline
```

## Enable network proxy via code
```
Component.onCompleted: {
        console.log("########### Start Page ###########");
        AppFramework.network.proxy.url = "http://127.0.0.1:8888";
        AppFramework.network.proxy.type = NetworkProxy.HttpProxy;
        IdentityManager.ignoreSslErrors = true;
    }
```

## Create ArcGIS Runtime objects via javaScript (example: ArcGISTiledMapServiceLayer)
```
var  baseMapUrl = "http://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer";
 
 var layer = ArcGISRuntime.createObject("ArcGISTiledMapServiceLayer", { "url": baseMapUrl });
     layer.name = baseMapLayer.id;
     .....
```

## Add a Feature Service to a Map

Can be done in two ways:
 
 1. Using ArcGISFeatureLayer : Light weight, supports generalization, no editing
  ```
        ArcGISFeatureLayer {
            url: "http://services.arcgis.com/ue9rwulIoeLEI9bj/arcgis/rest/services/Tectonic_Plate_Boundaries/FeatureServer/0"
            maxAllowableOffset: map.resolution
        }
  ```

 2. Using FeatureLayer + GeodatabaseFeatureServiceLayer: More code, more options, no generalization, can be used for editing.
  ```
 FeatureLayer {
    id: featureLayer
    featureTable: GeodatabaseFeatureTable {
        id: gdbTable
        geodatabase: gdb.valid ? gdb : null
        featureServiceLayerName: "Damage to Commercial Buildings"
    }
 }
  ```

Note: If you add these layers to map, the layer will get initialized automatically else call layer.initialize() explicitly.

## Add a feature service to your app via JavaScript
```
var featureServiceTable = ArcGISRuntime.createObject("GeodatabaseFeatureServiceTable");
    featureServiceTable.url = "http://services.arcgis.com/ue9rwulIoeLEI9bj/arcgis/rest/services/Tectonic_Plate_Boundaries/FeatureServer/0";

var featureLayer = ArcGISRuntime.createObject("FeatureLayer");
featureLayer.featureTable = featureServiceTable.valid ? featureServiceTable : null;

featureLayer.statusChanged.connect(function(){
                console.log("layer status is: ", featureLayer.name, featureLayer.status);

                if(featureLayer.status === Enums.LayerStatusInitialized) {
                   //do something
                }

                if(featureLayer.status === Enums.LayerStatusErrored) {
                    //do something else
                }
            });

map.addLayer(featureLayer);

//or featureLayer.initialize();
```