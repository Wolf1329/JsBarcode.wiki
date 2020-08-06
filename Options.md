# All Options:
| Option | Default value | Type |
|--------|---------------|------|
| [`format`](https://github.com/lindell/JsBarcode/wiki/Options#format) | `"auto" (CODE128)` | `String` |
| [`width`](https://github.com/lindell/JsBarcode/wiki/Options#width) | `2` | `Number` |
| [`height`](https://github.com/lindell/JsBarcode/wiki/Options#height) | `100` | `Number` |
| [`displayValue`](https://github.com/lindell/JsBarcode/wiki/Options#display-value) | `true` | `Boolean` |
| [`text`](https://github.com/lindell/JsBarcode/wiki/Options#text) | `undefined` | `String` |
| [`fontOptions`](https://github.com/lindell/JsBarcode/wiki/Options#font-options) | `""` | `String` |
| [`font`](https://github.com/lindell/JsBarcode/wiki/Options#font) | `"monospace"` | `String` |
| [`textAlign`](https://github.com/lindell/JsBarcode/wiki/Options#text-align) | `"center"` | `String` |
| [`textPosition`](https://github.com/lindell/JsBarcode/wiki/Options#text-position) | `"bottom"` | `String` |
| [`textMargin`](https://github.com/lindell/JsBarcode/wiki/Options#text-margin) | `2` | `Number` |
| [`fontSize`](https://github.com/lindell/JsBarcode/wiki/Options#font-size) | `20` | `Number` |
| [`background`](https://github.com/lindell/JsBarcode/wiki/Options#background)  | `"#ffffff"` | `String (CSS color)` |
| [`lineColor`](https://github.com/lindell/JsBarcode/wiki/Options#line-color) | `"#000000"` | `String (CSS color)` |
| [`margin`](https://github.com/lindell/JsBarcode/wiki/Options#margins) | `10` | `Number` |
| [`marginTop`](https://github.com/lindell/JsBarcode/wiki/Options#margins) | `undefined` | `Number` |
| [`marginBottom`](https://github.com/lindell/JsBarcode/wiki/Options#margins) | `undefined` | `Number` |
| [`marginLeft`](https://github.com/lindell/JsBarcode/wiki/Options#margins) | `undefined` | `Number` |
| [`marginRight`](https://github.com/lindell/JsBarcode/wiki/Options#margins) | `undefined` | `Number` |
| [`flat`](https://github.com/lindell/JsBarcode/wiki/Options#flat) | `false` | `Boolean` |
| [`valid`](https://github.com/lindell/JsBarcode/wiki/Options#valid) | `function(valid){}` | `Function` |

Format
---
**default: "auto" (CODE128)**

Select which [barcode type](https://github.com/lindell/JsBarcode/wiki#barcodes) to use. Please check the wikipage of the different barcode types for more information.

##### Examples:
````javascript
JsBarcode("#barcode", "123456789012", {
  format: "EAN13"
});

JsBarcode("#barcode", "123456789012", {
  format: "CODE39"
});
````

##### Result:
![EAN13](http://i.imgur.com/XQ9taWU.png) ![CODE39](http://i.imgur.com/3dbwAnN.png)




Width
----
**default: 2**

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




Height
----
**default: 100**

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




Text
---
**default: undefined**

Overide the text that is diplayed

##### Examples:
````javascript
JsBarcode("#barcode", "Hello", {
  text: "Hi!"
});
````

##### Result:
![Text example](http://i.imgur.com/2mHpHt9.png)



Font Options
---
**default: ""**

With fontOptions you can add bold or italic text to the barcode. 

##### Examples:
````javascript
JsBarcode("#barcode", "Bold text", {
  fontOptions: "bold"
});

JsBarcode("#barcode", "Italic text", {
  fontOptions: "italic"
});

JsBarcode("#barcode", "Both options", {
  fontOptions: "bold italic"
});
````

##### Result:
![Bold text](http://i.imgur.com/JoVVLsV.png) ![Italic text](http://i.imgur.com/No2tfot.png) ![Both options](http://i.imgur.com/lVFKttQ.png)




Font
---
**default: "monospace"**

Define the font used for the text in the generated barcode. This can be any default font or a font defined by a [@font-face](https://developer.mozilla.org/en/docs/Web/CSS/@font-face) rule.

##### Examples:
````javascript
JsBarcode("#barcode", "Fantasy font", {
  font: "fantasy"
});
````

##### Result:
![Fantasy font](http://i.imgur.com/s8mpWMT.png)




Text Align
---
**default: "center"**

Set the horizontal alignment of the text. Can be left / center / right.

##### Examples:
````javascript
JsBarcode("#barcode", "Left text", {
  textAlign: "left"
});
````

##### Result:
![Left text](http://i.imgur.com/t4E1FtJ.png)




Text Position
---
**default: "bottom"**

Set the vertical position of the text. Can be bottom / top.

##### Examples:
````javascript
JsBarcode("#barcode", "Top text", {
  textPosition: "top"
});
````

##### Result:
![Top text](http://i.imgur.com/AkcbbXV.png)




Text Margin
---
**default: 2**

Set the space between the barcode and the text.

##### Examples:
````javascript
JsBarcode("#barcode", "Text margin", {
  textMargin: 25
});
````

##### Result:
![Text margin](http://i.imgur.com/VsamEOy.png)




Font Size
---
**default: 20**

Set the size of the text.

##### Examples:
````javascript
JsBarcode("#barcode", "Bigger text", {
  fontSize: 40
});
````

##### Result:
![Bigger text](http://i.imgur.com/QAghLVa.png)




Background
---
**default: "#ffffff"**

Set the background of the barcode. 

##### Examples:
````javascript
JsBarcode("#barcode", "Blue background", {
  background: "#ccffff"
});
````

##### Result:
![Blue background](http://i.imgur.com/mpkuZ7r.png)




Line Color
---
**default: "#000000"**

Set the color of the bars and the text.

##### Examples:
````javascript
JsBarcode("#barcode", "Red lines", {
  lineColor: "#990000"
});
````

##### Result:
![Red lines](http://i.imgur.com/fJtMC6p.png)




Margins
---
**default: 10**

Set the space margin around the barcode. If nothing else is set, all side will inherit the margins property but can be replaced if you want to set them separably. 

##### Examples:
````javascript
JsBarcode("#barcode", "Bigger margins", {
  margin: 30,
  background: "#dddddd"
});

JsBarcode("#barcode", "Left/Top margin", {
  marginLeft: 30,
  marginTop: 50,
  background: "#dddddd"
});
````
##### Result:
![Bigger margins](http://i.imgur.com/ahToYOQ.png) ![Left/Top margin](http://i.imgur.com/aIYlKy8.png)

Flat
--
**default: false** 


Only for EAN8/EAN13 

##### Examples:
````javascript
JsBarcode("#barcode", "29012343", {
  format: "EAN8",
  flat: false
});

JsBarcode("#barcode", "29012343", {
  format: "EAN8",
  flat: true
});
````

##### Result:
![Flat/Non-Flat](https://i.stack.imgur.com/aXLUv.jpg)