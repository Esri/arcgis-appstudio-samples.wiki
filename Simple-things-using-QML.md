### Open external URL using QML

```
Qt.openUrlExternally(link);
```
Here is a sample using this inside a text control:
```
Text {
        id: textControl

        width: parent.width
        wrapMode: Text.WrapAtWordBoundaryOrAnywhere
        elide: Text.ElideRight
        visible: text > ""
        font {
            pointSize: 13
        }
        textFormat: Text.RichText

        onLinkActivated: {
            Qt.openUrlExternally(link);
        }
    }
```