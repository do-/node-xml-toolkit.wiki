# Description

SAXEventEmitter is a trivial [XMLReader](XMLReader)'s descendant that reads its own output and [emit](https://nodejs.org/docs/latest/api/events.html#emitteremiteventname-args)s [SAXEvent](SAXEvent)s according to their `type`s.

The reason to implement this class is basically to honor the tradition of providing a multiplexing event emitter as a "SAX parser".

# Usage

```js
const records = []

const lex = XMLLexer ({...options_1})
const sax = SAXEventEmitter ({...options_2})

await new Promise ((ok, fail) => {

  sax.on ('StartElement', e => if (e.isSelfEnclosed) records.push (e.attributes))
  sax.on ('EndDocument', ok)

  getInputStreamFromSomewhere ().pipe (lex).pipe (sax)

})

```