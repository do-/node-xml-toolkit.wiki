# Description

SAXEventEmitter is a writable stream consuming [XMLLexer](XMLLexer)'s output and emitting events from a following list loosely based on [JSR-000173](https://download.oracle.com/otndocs/jcp/streaming_xml-1.0-fr-spec-oth-JSpec/) (see below).

SAXEventEmitter maintains the `level` field corresponding to the nesting depth of the last opened element:
* `0` at start
* `1` after `StartElement` for the document root, unless it's self enclosing
* etc.

# Usage

```js
const records = []

const lex = XMLLexer ({...options_1})
const sax = SAXEventEmitter ({...options_2})

await new Promise ((ok, fail) => {

  sax.on ('StartElement', src => records.push (new Attributes (src).asObject ()))
  sax.on ('EndDocument', ok)

  getInputStreamFromSomewhere ().pipe (lex).pipe (sax)

})

```

# Event types

|Name|Description|
|-|-|
|StartDocument|`<?xml ...?>`, case insensitive: MAY NOT OCCUR AT ALL (if there is no prolog in the document)|
|ProcessingInstruction|any other `<?...?>`|
|Comment|`<!-- ... -->`|
|DTD|`<!DOCTYPE ...>`|
|StartElement|`<not-a-slash ...>`|
|Characters|`<![CDATA[...]]>` contents or text without pointy braces|
|EndElement|`</...>`, also emitted after StartElement for a self enclosing tag|
|EndDocument|The stream's `end` event echo|

Each event but `EndDocument` has one parameter. In most cases, this is the string representing the input lexeme, unmodified.

For the `Characters` event, the `<![CDATA[...]]>` content is extracted.

For empty strings, events are not triggered.

# Members

|Name|Description|
|-|-|
|level|0 as start, increments with each `StartElement`, decrements with each `EndElement`