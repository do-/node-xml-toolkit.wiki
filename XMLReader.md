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
const {XMLReader} = require ('node-xml-toolkit')

const reader = new XMLReader ({...options}).process (readableStreamOrStringOrBuffer)

// scanning through the content:
for await (const e of reader) console.log (e)

// getting just one node:
const theNode = await reader.findFirst () // `null` unless found
```

# Options
|Name|Default|Description|
|-|-|-|
|stripSpace  | false | If `true`, text fragments are trimmed|
|useEntities | true  | If `true`, the [EntityResolver](EntityResolver) is in use, otherwise `&...;` may occur in output|
|useNamespaces | true  | If `true`, all element attributes are scanned for `xmlns...` prefixes|
|filter | (xmlNode) => true  | If set, this function is called for each [XMLNode](XMLNode) before [`push`](https://nodejs.org/docs/latest/api/stream.html#readablepushchunk-encoding)ing it out. Unless if returns a true value, the push is skipped. Think [Array.filter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)|
|filterElements  | | Same as `filter`, but adds the condition `type='EndElement'`, so filtering only element nodes with `children` already parsed. Can be set as a string instead of function: in that case, acts like a filter on `localname`|
|find | | Same as `filter`, but [`destroy`](https://nodejs.org/docs/latest/api/stream.html#readabledestroyerror)s the stream previously [`unpipe`](https://nodejs.org/docs/latest/api/stream.html#readableunpipedestination)ing itself from the source (if any) on first node published. Think [Array.find](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/find).|
|collect | (xmlNode) => false | If set, this function is called on each StartDocument except for self enclosed tags. If it returns true, the `children` array will be created for this node and all its subtree. When `filterElements` is set, omitted `collect` is assumed have the same value.|
|map | (xmlNode) => any  | If set, this function is called for each [XMLNode](XMLNode) transforming it in place before [`push`](https://nodejs.org/docs/latest/api/stream.html#readablepushchunk-encoding)ing it out. Think [Array.map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map)|
# Computed properties
|Name|Type|Description|
|-|-|-|
|fixText | string => string | if `useEntities` is set on, [EntityResolver](EntityResolver)'s main method exposed; identity transformation otherwise |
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

Returns `null` if end of XML (`EndDocument` event) reached without finding any node according to options. Using this method makes sense only with `filter` or `find` options set.

Throws an error if some [SAX event type](SAXEvent#event-types) listener was set.

# Data transformation
## Event substitution
* on stream end, the `{type: 'EndDocument'}` fake event (plain Object, not a [SAXEvent](SAXEvent) instance) is published;
* for `EndElement` tags, same [XMLNode](XMLNode) is published as for `StartElement`, with altered `type` field;
  * for self enclosed elements, too, [XMLNode](XMLNode)s are published twice: as `StartElement` and as `EndElement`.

## Text aggregation
Sequences of text/CDATA fragments are reported as atomic `Characters` events.

If `useEntities` option is set on (by default), `Characters` fragments are transformed by [EntityResolver](EntityResolver) (CDATA never are).

To drop insignificant whitespace, use the `stripSpace` option. When it's set to `true`, every aggregated text fragment is [`trim`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trim)med down, emptied lines are ignored completely. So, for example, `<foo/>\n\n<bar/>` yields no `Characters` at all, but for `a <![CDATA[cdata]]> section` spaces are left in place.

## Nodes subtree collection

By default, XMLReader works in a manner similar to SAX parsers, emitting atomic objects one by one. They are [XMLNode](XMLNode)s, not just [SAXEvent](SAXEvent)s, but, once again, by default each XMLNode is only aware of its `parent`, not `children` (the `children` member is `null`, not an empty array).

To start collecting `children`, the application developer can explicitly mark the necessary set of nodes with the function passed as `collect` option. For example, for the complete DOM tree one can use

```js
collect: e => true,
```

for root element direct children (that may have sense with huge linear XML):

```js
collect: e => e.level === 1,
```

and so on.

Each XMLNode conforming to the `collect` criterion will have the default `children = []`, and each XMLNode having it as `parent`:
* will be added to that list;
* if it's an element, it will collect its own children.

Complete `children` content is available at `EndElemnt` event.