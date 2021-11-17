# Description

`Attributes` is a collection of key-value pairs corresponding to attibutes in an opening element tag or similar markup (processing instructions and so on).

The same set is presented as:
* a raw list of pairs;
* an Object with attribute values set as properties;
* a corresponding [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) (faster, conflict proof alternative to Object).

# Usage

```js

const attr = new Attributes (`<img src='0.gif' alt="spacer">`)

colsole.log (attr.asArray ())  //    [["src",   "0.gif"], ["alt",   "spacer"]]
colsole.log (attr.asObject ()) //     {"src":   "0.gif",   "alt":   "spacer"}
colsole.log (attr.asMap ())    // Map {'src' => '0.gif',   'alt' => 'spacer'}

for (const [name, value] in attr) colsole.log ({name, value}) // Iterable interface
```

# Methods

|Name|Description|
|-|-|
|asArray ()|Array of 2 elements Arrays representing name-value pairs. Fastest getter|
|asObject ()|Object.fromEntries (asArray ())|
|asMap ()|new Map (asArray ())|
|*[Symbol.iterator] ()|iterator over asArray ()|

