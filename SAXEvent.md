Instances of this class represent [SAX](http://www.saxproject.org/) (or [StAX](https://www.oracle.com/java/technologies/jaxp-streaming-api.html)) style events.

They encapsulate distinct chunks of source XML text, normally given away by [XMLLexer](XMLLexer).

# Usage
```js
const e = new SAXEvent (chunk)

if (e.type === SAXEvent.TYPES.START_ELEMENT && e.isSelfEnclosing)
  console.log (e.attributes)
```

# Methods
|Name, Parameters|Return Value|Description|
|-|-|-|
|get type|SAXEvent.TYPES.*|Lazy getter for the event type|
|get attributes|Map|Lazy getter for the Map of attributes|
|isSelfEnclosing ()|Boolean|`true` iif the penultimate character is `/`|

# Members
|Name|Type|Description|
|-|-|-|
|src|string|The original string, unparsed|
|_afterName|int|For element tags, some position after the name, before the first attribute (if any)|

# Event types

This list is loosely based on [JSR-000173](https://download.oracle.com/otndocs/jcp/streaming_xml-1.0-fr-spec-oth-JSpec/).

|Event Name|Public Variable Name|Description|
|-|-|-|
|StartDocument|SAXEvent.TYPES.START_DOCUMENT|`<?xml ...?>`, case insensitive: MAY NOT OCCUR AT ALL (if there is no prolog in the document)|
|ProcessingInstruction|SAXEvent.TYPES.PROCESSING_INSTRUCTION|any other `<?...?>`|
|Comment|SAXEvent.TYPES.COMMENT|`<!-- ... -->`|
|DTD|SAXEvent.TYPES.DTD|`<!DOCTYPE ...>`|
|StartElement|SAXEvent.TYPES.START_ELEMENT|`<not-a-slash ...>`|
|CDATA|SAXEvent.TYPES.CDATA|`<![CDATA[...]]>` |
|EndElement|SAXEvent.TYPES.END_ELEMENT|`</...>`, also emitted after StartElement for a self enclosing tag|
|Characters|SAXEvent.TYPES.CHARACTERS|text without pointy braces around it|
|EndDocument|SAXEvent.TYPES.END_DOCUMENT|Never occurs as `SAXEvent.type`; included here to complete the [SAXEventEmitter](SAXEventEmitter) functionality|
