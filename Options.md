Width (default: 2)
----
The width option is the width of a single bar.

##### Examples:
````javascript
JsBarcode("#barcode", "Smallest width", {
  width: 1
});

JsBarcode("#barcode", "Wider barcode", {
  width: 3
});
````

##### Result:

![Smallest width](http://i.imgur.com/cdZ0V0e.png) ![Wider barcode](http://i.imgur.com/AcyECCt.png)



Height (default: 100)
----
The height of the barcode. 

##### Examples:
````javascript
JsBarcode("#barcode", "Wider barcode", {
  height: 150
});

JsBarcode("#barcode", "Smallest width", {
  height: 25
});
````

##### Result:

![Tall barcode](http://i.imgur.com/9ZGfSQb.png) ![Short barcode](http://i.imgur.com/pZKzWWu.png)