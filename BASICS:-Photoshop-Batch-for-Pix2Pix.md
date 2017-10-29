These instructions outline how to go from a single image, to a side by side [A][B] 2048x1024 image through photoshop batch processing. 

Create a new file named `photoshop_fill_square.js` and paste the contents:   
``` javascript
#target photoshop
app.preferences.rulerUnits = Units.PIXELS;
var docRef = activeDocument;
var size = 1024;
docRef.width>docRef.height ? docRef.resizeImage(undefined, size, undefined) : docRef.resizeImage(size, undefined, undefined);
```