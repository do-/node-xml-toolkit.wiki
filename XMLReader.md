XMLReader is 
* an object mode [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams)
* consuming [XMLLexer](XMLLexer)'s output (distinct XML tags and text fragments),
* tranforming incoming strings into [SAXEvent](SAXEvent) objects,
* adjusting data (see [Data transformation](#Data_transformation) below)
* and feeding `SAXEvent`s to its **abstract** method `publish`.

# Usage 
Normally, allication developer is expected to not to inherit from `XMLReader`, but to use some its non-abstract descendant instead:
* [SAXEventEmitter](SAXEventEmitter)

It's not a problem though to subclass it directly:

```js
const {XMLReader} = require ('node-xml-toolkit')

const MyXMLReader = class extends XMLReader {

  publish (saxEvent) {
    console.log (saxEvent)
  }

}
```
# Data transformation