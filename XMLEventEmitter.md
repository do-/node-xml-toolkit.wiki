XMLEventEmitter is a writable stream consuming XMLLexer output and emitting events from the following list (Loosely based on [JSR-000173](https://download.oracle.com/otndocs/jcp/streaming_xml-1.0-fr-spec-oth-JSpec/)):

|Name|Description|
|-|-|
|StartDocument|`<?xml ...?>`, case insensitive: MAY NOT OCCUR AT ALL (if there is no prolog in the document)|
|ProcessingInstruction|any other `<?...?>`|
|Comment|`<!-- ... -->`|
|DTD|`<!DOCTYPE ...>`|
|StartElement|`<not-a-slash ...>`|
|Characters|`<[CDATA[...]]>` contents or text without pointy braces|
|EndElement|`</...>`, also emitted after StartElement for a self enclosing tag|
|EndDocument|The stream's `end` event echo|
