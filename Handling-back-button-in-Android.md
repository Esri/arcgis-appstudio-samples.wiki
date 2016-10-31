Here is an example:

```
 focus: true // important - otherwise we'll get no key events	
     Keys.onReleased: {		
         if (event.key === Qt.Key_Back) {		
             event.accepted = true		
             //do some action here like close or pop the stack view		
         }		
     }
```