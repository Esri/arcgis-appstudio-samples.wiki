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