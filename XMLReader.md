XMLReader is 
* an object mode [Transform stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)
* consuming [XMLLexer](XMLLexer)'s output (distinct XML tags and text fragments),
* tranforming incoming strings into [SAXEvent](SAXEvent) objects,
* adjusting data (see [Data transformation](#data-transformation) below)
* and putting `SAXEvent`s to the output.

# Usage 

```js
const {XMLLexer, XMLReader} = require ('node-xml-toolkit')

const reader = new XMLReader ()

someInputSream.pipe (new XMLLexer ()).pipe (reader)

for await (const e of reader) {
  console.log (e)
}
```

# Data transformation
## Event substitution

* `Writable`'s `finish` event is echoed as `EndDocument`;
* for self enclosed elements, `EndElement` is generated with the same `src` as `StartElement`;
* `CDATA` events are converted into `Characters` ones.