# Description

SAXEventEmitter is a writable stream consuming [XMLLexer](XMLLexer)'s output and emitting events from a following list loosely based on [JSR-000173](https://download.oracle.com/otndocs/jcp/streaming_xml-1.0-fr-spec-oth-JSpec/) (see below).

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

# Event types

|Event Name|Public Variable Name|Description|
|-|-|-|
|StartDocument|SAXEventEmitter.TYPE_START_DOCUMENT|`<?xml ...?>`, case insensitive: MAY NOT OCCUR AT ALL (if there is no prolog in the document)|
|ProcessingInstruction|SAXEventEmitter.TYPE_PROCESSING_INSTRUCTION|any other `<?...?>`|
|Comment|SAXEventEmitter.TYPE_COMMENT|`<!-- ... -->`|
|DTD|SAXEventEmitter.TYPE_DTD|`<!DOCTYPE ...>`|
|StartElement|SAXEventEmitter.TYPE_START_ELEMENT|`<not-a-slash ...>`|
|Characters|SAXEventEmitter.TYPE_CHARACTERS|`<![CDATA[...]]>` contents or text without pointy braces|
|EndElement|SAXEventEmitter.TYPE_END_ELEMENT|`</...>`, also emitted after StartElement for a self enclosing tag|
|EndDocument|SAXEventEmitter.TYPE_END_DOCUMENT|The stream's `end` event echo|

The `EndDocument` event is invoked without parameters. For all other event types, two parameters are passed:

|Name|Description|
|-|-|
|src|Raw XML fragment as a string, or internal content for `<![CDATA[...]]>` 
|level|0 for first event, +1 after each `StartElement`, -1 after each `EndElement`