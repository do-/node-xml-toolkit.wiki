XMLReader is 
* an object mode [Transform stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)
* consuming [XMLLexer](XMLLexer)'s output (distinct XML tags and text fragments),
* transforming incoming strings into [XMLNode](XMLNode) objects,
* adjusting data (see [Data transformation](#data-transformation) below) 
* optionally transforming it in place with the provided `map` function,
* and, finally:
  * either pushing results to the Readable's output,
  * or [emit](https://nodejs.org/docs/latest-v10.x/api/events.html#events_emitter_emit_eventname_args)ting them as SAX events (if there is at least one subscriber).

# Usage 

```js
const {XMLReader} = require ('xml-toolkit')

const reader = new XMLReader ({...options})
//.on ('validation-message', s => console.log (s))
  .process (readableStreamOrStringOrBuffer)

// scanning through the content:
for await (const e of reader) console.log (e)

// getting just one node:
const theNode = await reader.findFirst () // `null` unless found
```

# Options
|Name|Default|Description|
|-|-|-|
|useEntities | true  | If `true`, the [EntityResolver](EntityResolver) is in use, otherwise `&...;` may occur in output|
|useNamespaces | true  | If `true`, all element attributes are scanned for `xmlns...` prefixes|
|filter | (xmlNode) => true  | If set, this function is called for each [XMLNode](XMLNode) before [`push`](https://nodejs.org/docs/latest/api/stream.html#readablepushchunk-encoding)ing it out. Unless if returns a true value, the push is skipped. Think [Array.filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)|
|filterElements  | | Same as `filter`, but adds the condition `type='EndElement'`, so filtering only element nodes with `children` already parsed. Can be set as a string instead of function: in that case, acts like a filter on `localname`|
|stripSpace  | `true` if `filterElements` is set, otherwise `false` | If `true`, text fragments are trimmed|
|map | (xmlNode) => any  | If set, this function is called for each [XMLNode](XMLNode) transforming it in place before [`push`](https://nodejs.org/docs/latest/api/stream.html#readablepushchunk-encoding)ing it out. Think [Array.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)|
|xs | `null` | Reference to an [XML Schema definition object](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata). Enables schema validation; validation messages are emitted via `validation-message` event. |
# Computed properties
|Name|Type|Description|
|-|-|-|
|isSAX | Boolean | `true` iif there is at least one subscriber for some [SAXEvent](SAXEvent) type. In that case, SAX events are emitted instead of Readable's `data` events.|

# Methods
## `process (src [, lexerOptions])`

Create an [XMLLexer](XMLLexer) with `lexerOptions`, [pipe](https://nodejs.org/docs/latest/api/stream.html#readablepipedestination-options) it to this XMLReader and parse the provided `src`.

| Name, Params | Type | Description |
|-|-|-|
| src | Buffer, String or Readable | XML to parse |
| lexerOptions | Object | See [XMLLexer#options](XMLLexer#options) |

Return value: the XMLReader object (for chaining).

## `async findFirst ()`

On the first XMLNode occured, returns it, destroying the stream.

Using this method makes sense mostly with `filterElements` or `filter` options set. Without that, will return `StartElement` for the document root, with attributes, but without any children.

Returns `null` if end of XML (`EndDocument` event) reached without any node found.

Throws an error if some [SAX event type](SAXEvent#event-types) listener was set prior to calling `findFirst`.

# Events
## Standard Stream Events
* `error`, `data`, `finish`, `close` — inherited from [`Transform`](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform).

## SAX Events
All event types from [`SAXEvent.TYPES`](https://github.com/do-/node-xml-toolkit/wiki/SAXEvent#event-types) are supported:
* `START_ELEMENT`, `END_ELEMENT`, `CHARACTERS`, `START_DOCUMENT`, `END_DOCUMENT`, etc.

When at least one listener is attached to any of these events, `XMLReader` switches to SAX mode (`isSAX === true`) and emits events instead of pushing to the readable stream.

## `validation-message`
Emitted when XML Schema validation produces a message (warning or error). Handler receives a string with position and description.

```js
reader.on ('validation-message', msg => console.warn ('Schema:', msg))
```

# Data transformation
## Event substitution
* on stream end, the 'EndDocument' event with empty line as `src` and `xml` is published;
* for `EndElement` tags, a copy of `StartElement` [XMLNode](XMLNode), with same attributes, but altered `type` field;
  * for self enclosed elements, too, [XMLNode](XMLNode)s are published twice: as `StartElement` and as `EndElement`.

## Text aggregation
Sequences of text/CDATA fragments are reported as atomic `Characters` events.

If `useEntities` option is set on (by default), `Characters` fragments are transformed by [EntityResolver](EntityResolver) (CDATA never are).

To drop insignificant whitespace, use the `stripSpace` option. When it's set to `true`, every aggregated text fragment is [`trim`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trim)med down, emptied lines are ignored completely. So, for example, `<foo/>\n\n<bar/>` yields no `Characters` at all, but for `a <![CDATA[cdata]]> section` spaces are left in place.

## Nodes subtree collection

XMLReader works in a manner similar to SAX parsers, emitting a flat flow of objects. They are [XMLNode](XMLNode)s, not just [SAXEvent](SAXEvent)s, but each element is published twice: once with 'StartElement' `type`, then with 'EndElement'. In the first case, the `children` list is naturally empty, in the latter it may be filled in.

For the sake of memory efficiency, with the `filter` / `filterElements` options in effect, `children` are collected only for nodes matching filter conditions. So, for example, parsing `<root><leaf /></root>` with `filterElements='leaf'` will yield the single leaf node pointing to the `parent` root with the empty `children` list. So it's safe to parse huge XML with millions of sibling leaves without a risk of memory overflow. But, sure, you can't have the complete DOM tree in that case.

# Comparison to `XMLParser`

`XMLParser` and `XMLReader` and are both high level XML parsers producing [XMLNode](XMLNode)s. But:

|Name|Proto|XML Source|Pro|Contra|
|-|-|-|-|-|
|`XMLReader`|[`Transform`](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamtransform)|[`Readable`](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams)| allows to scan huge XML with limited memory footprint| asynchronous by nature |
|`XMLParser`|none|`String`|can be used in synchronous contexts, e. g. in object constructors|limited size XML only|

So, `XMLReader` vs. `XMLParser` is basically like [fs.createReadStream](https://nodejs.org/dist/latest/docs/api/fs.html#fscreatereadstreampath-options) vs. [fs.readFileSync](https://nodejs.org/dist/latest/docs/api/fs.html#fsreadfilesyncpath-options).