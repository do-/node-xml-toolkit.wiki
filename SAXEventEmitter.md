# Description

SAXEventEmitter is 
* a [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams)
  * and, hence, an [Event Emitter](https://nodejs.org/docs/latest/api/events.html#class-eventemitter)
* consuming [XMLLexer](XMLLexer)'s output and 
* emitting [SAXEvent](SAXEvent)s made from incoming lexemes.

In fact, it's not at all required for reading XML in [SAX](http://www.saxproject.org/) (or [StAX](https://www.oracle.com/java/technologies/jaxp-streaming-api.html)) compatible fashion. The application code can directly construct [SAXEvent](SAXEvent)s (see example at the corresponding page), which is faster.

What SAXEventEmitter really does is:
* [emit](https://nodejs.org/docs/latest/api/events.html#emitteremiteventname-args)ting the event instead of pushing it in the stream buffer;
  * substituting `CDATA` events with `Characters` ones;
  * adding `EndElement` for self enclosing element tags;
* echoing `finish` as `EndDocument`.

That may be considered as both useful features and unnecessary overhead.

The reason to implement this class is basically to honor the tradition of providing a multiplexing event emitter instead of a stream trasformer as a "SAX parser".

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