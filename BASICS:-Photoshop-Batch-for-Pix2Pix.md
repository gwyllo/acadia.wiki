These instructions outline how to go from a single image, to a side by side [A][B] 2048x1024 image through photoshop batch processing. 

### Action 1
Create a new file named `photoshop_fill_square.js` and paste the contents:   
``` javascript
#target photoshop
app.preferences.rulerUnits = Units.PIXELS;
var docRef = activeDocument;
var size = 1024;
docRef.width>docRef.height ? docRef.resizeImage(undefined, size, undefined) : docRef.resizeImage(size, undefined, undefined);
app.activeDocument.resizeCanvas(UnitValue(size,"px"),UnitValue(size,"px"));
```

Create an action called 'Resize_Fill' referencing this script by going to Actions > Record and then File > Scripts > Browse. Stop recording after execution and undo changes.

### Action 2
After running action 1, create another action called 'ProcessImage' which transforms your image, resulting in the eventual layer structure:  
```
Layer 1 (processed image)
Layer 0 (original image)
```

### Action 3



### Action 4
Make a new action called 'Combine_A_and_B', begin recording, and execute the previous three actions sequentially.  
Whilst still recording, save the file in a new folder (JPG, quality 8-10), and close the document.  


### Batch process
