Step 1. Download the library.
----
##### Option 1: Download from the [releases page](https://github.com/lindell/JsBarcode/releases)
##### Option 2: Download with bower (`npm install jsbarcode --save`)
##### Option 3: Download with bower (`bower install jsbarcode --save`)

Step 2. Include the library.
----
````html
<head>
	<script src="JsBarcode.all.min.js"></script>
</head>
````

Step 3. Create a canvas or an image.
----
````html
<canvas id="canvas"></canvas>
<!-- or -->
<img id="barcode"/>
<!-- or -->
<svg id="barcode"></svg>
````

Step 4: Ready to generate.
----
####If you are using vanilla Javascript:
````javascript
// By using querySelector
JsBarcode("#barcode", "Hi!");

// or by passing an element variable
var element = document.getElementById("barcode");
JsBarcode(element, "Hi!");
````

####If you are using jQuery:
````javascript
$("#barcode").JsBarcode("Hi!");
````