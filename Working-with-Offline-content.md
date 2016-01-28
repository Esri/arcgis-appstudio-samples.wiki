### Adding offline TPK (tile package or basemap)  to your app

 You will need to create a TPK file using ArcMap. This can have any number of layers and levels as you desire. Please be mindful of the size.

1. Create a ArcGISLocalTiledLayer object and initialize the path to the packaged TPK. 

  _Note that if you would like to include TPK with your app you cannot use local relative path here since on devices like iOS and Android the apps have access to only virtual file system. So we will have to copy the TPK internally once the app opens._
 ```
    property string dataPath: runtimePath + "/Data"
    property string inputTPK: "MelbourneZoo.tpk"
    property string outputTPK: dataPath + "/" + inputTPK

   //we are storing the TPK in the app inside of a folder "Data"
   function copyLocalData() {
        var resourceFolder = AppFramework.fileFolder(app.folder.folder("Data").path);
        AppFramework.userHomeFolder.makePath(dataPath);
        resourceFolder.copyFile(inputTPK, outputTPK);
        return outputTPK
    }

ArcGISLocalTiledLayer {
  path: copyLocalData()
}
 ```

2. Download TPK online and then use it
 ```
//coming soon
 ```
### Adding offline geodatabase to your app

  You will need to export .geodatabase file from ArcMap. This .geodatabase file can contain one or more layers and you can set scale dependency and labelling options before exporting.

1. Create a Geodatabase object
 ```
Geodatabase {
        id: gdb
        path: "./esricvextract.geodatabase"
    }
 ```

2. Create a feature layer and add it to map if needed else just initialize.
 ```
    FeatureLayer {
        id: footPrint
        featureTable: GeodatabaseFeatureTable {
            geodatabase: gdb.valid ? gdb : null
            //featureServiceLayerName: "BuildingInteriorSpace"
            featureServiceLayerId: 1
        }
        
        //this will work if labels is turned on in the geodatabase layer before exporting
        enableLabels: true

        onStatusChanged: {
            if(status == Enums.LayerStatusInitialized) {
                console.log("Layer initialized!!")
                console.log(JSON.stringify(footPrint.extent.json));
            }
        }
    }
 ```