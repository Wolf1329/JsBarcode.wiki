Width (default: 2)
----
The width option is the width of one single barcode element. It only supports integers.

##### Examples:
````javascript
JsBarcode("#barcode", "Smallest width", {width: 1});

JsBarcode("#barcode", "Wider barcode", {
  width: 3,
  height: 50
});
````

##### Result:

![Smallest width](http://i.imgur.com/cdZ0V0e.png) ![Wider barcode](http://i.imgur.com/5wJzrOr.png)