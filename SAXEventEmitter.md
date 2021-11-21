# Description

SAXEventEmitter is a writable stream consuming [XMLLexer](XMLLexer)'s output and emitting [SAXEvent](SAXEvent)s.



# Usage

```js
const records = []

const lex = XMLLexer ({...options_1})
const sax = SAXEventEmitter ({...options_2})

await new Promise ((ok, fail) => {

  sax.on ('StartElement', (src, level) => if (level === 1) records.push (new Attributes (src).asMap ()))
  sax.on ('EndDocument', ok)

  getInputStreamFromSomewhere ().pipe (lex).pipe (sax)

})

```

The `EndDocument` event is invoked without parameters. For all other event types, two parameters are passed:

|Name|Description|
|-|-|
|src|Raw XML fragment as a string, or internal content for `<![CDATA[...]]>` 
|level|0 for first event, +1 after each `StartElement`, -1 after each `EndElement`