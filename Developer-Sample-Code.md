
## Check if device is offline
```
 property bool isOnline: true
  Connections {
        target: AppFramework.network.isOnline
        onIsOnlineChanged: {
            isOnline = AppFramework.network.isOnline
        }
    }
```

## Enable network proxy via code
```
Component.onCompleted: {
        console.log("########### Start Page ###########");
        AppFramework.network.proxy.url = "http://127.0.0.1:8888";
        AppFramework.network.proxy.type = NetworkProxy.HttpProxy;
        IdentityManager.ignoreSslErrors = true;
    }

//----- OR ------
property bool isOnline: AppFramework.network.isOnline

```

## Create ArcGIS Runtime objects via javaScript (example: ArcGISTiledMapServiceLayer)
```
var  baseMapUrl = "http://server.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer";
 
 var layer = ArcGISRuntime.createObject("ArcGISTiledMapServiceLayer", { "url": baseMapUrl });
     layer.name = baseMapLayer.id;
     .....
```