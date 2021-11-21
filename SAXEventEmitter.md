# Description

SAXEventEmitter is a writable stream consuming [XMLLexer](XMLLexer)'s output and emitting [SAXEvent](SAXEvent)s.

In fact, it's not at all required for reading XML in [SAX](http://www.saxproject.org/) (or [StAX](https://www.oracle.com/java/technologies/jaxp-streaming-api.html)) compatible fashion. The application code can directly construct [SAXEvent](SAXEvent)s (see example at the corresponding page), which is faster.

What SAXEventEmitter really does is:
* [emit](https://nodejs.org/docs/latest/api/events.html#emitteremiteventname-args)ting the event instead of pushing it in th e stream buffer;
  * substituting `CDATA` events with `Characters` ones;
* echoing `finish` as `EndDocument`.

# Usage

```js
const records = []

const lex = XMLLexer ({...options_1})
const sax = SAXEventEmitter ({...options_2})

await new Promise ((ok, fail) => {

  sax.on ('StartElement', e => if (e.isSelfEnclosing) records.push (new Attributes (src).asMap ()))
  sax.on ('EndDocument', ok)

  getInputStreamFromSomewhere ().pipe (lex).pipe (sax)

})

```

The `EndDocument` event is invoked without parameters. For all other event types, two parameters are passed:

|Name|Description|
|-|-|
|src|Raw XML fragment as a string, or internal content for `<![CDATA[...]]>` 
|level|0 for first event, +1 after each `StartElement`, -1 after each `EndElement`