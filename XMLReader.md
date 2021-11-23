XMLReader is 
* an object mode [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams)
* consuming [XMLLexer](XMLLexer)'s output (distinct XML tags and text fragments),
* tranforming incoming strings into [SAXEvent](SAXEvent) objects,
* adjusting data (see [Data transformation](#data-transformation) below)
* and feeding `SAXEvent`s to its **abstract** method `publish`.

# Usage 
Normally, allication developer is expected to not to inherit from `XMLReader`, but to use some its non-abstract descendant instead:
* [SAXEventEmitter](SAXEventEmitter)

It's not a problem though to subclass it directly:

```js
const {XMLLexer, XMLReader} = require ('node-xml-toolkit')

const MyXMLReader = class extends XMLReader {
  publish (saxEvent) {
    console.log (saxEvent)
  }
}

someInputSream.pipe (new XMLLexer ()).pipe (new MyXMLReader ())
```
# Data transformation

## Event substitution

* `Writable`'s `finish` event is echoed as `EndDocument`;
* for self enclosed elements, `EndElement` is generated with the same `src` as `StartElement`;
* `CDATA` events are converted into `Characters` ones.