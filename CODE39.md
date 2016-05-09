About CODE39
----
CODE39 is an old barcode type that can encode numbers, uppercase letters and a number of special characters (`-`, `.`, `$`, `/`, `+`, `%`, and `space`). It has been a common barcode type in the past but CODE128 is recommended if not for legacy reasons.

Example
----
````javascript
JsBarcode("#barcode", "CODE39 Barcode", {
  format: "CODE39"
});
````

![CODE39 Barcode](http://i.imgur.com/gqvVBrp.png)