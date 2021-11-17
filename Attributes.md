# Description

`Attributes` is a collection of key-value pairs corresponding to attibutes in an opening element tag or similar markup (processing instructions and so on).

# Usage

```js

const attr = new Attributes (`<img src='0.gif' alt="spacer">`)

colsole.log (attr.asArray ())  //     [["src", "0.gif"], ["alt", "spacer"]]
colsole.log (attr.asObject ()) //     { src  :  "0.gif",  alt  :  "spacer"}
colsole.log (attr.asMap ())    // Map {'src' => '0.gif', 'alt' => 'spacer'}

for (const [k, v] in attr) //...

```