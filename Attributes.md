# Description

`Attributes` is [iterable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Iterators_and_Generators) over key-value pairs.

# Usage

```js

const attr = new Attributes (`<img src='0.gif' alt="spacer">`)

colsole.log (attr.toObject ()) //     { src  :  "0.gif",  alt  :  "spacer"}
colsole.log (attr.toMap ())    // Map {'src' => '0.gif', 'alt' => 'spacer'}

for (const [k, v] in attr) //...

```