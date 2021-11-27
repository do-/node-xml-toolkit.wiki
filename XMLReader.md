XMLReader is 
* an object mode [Transform stream](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)
* consuming [XMLLexer](XMLLexer)'s output (distinct XML tags and text fragments),
* tranforming incoming strings into [SAXEvent](SAXEvent) objects,
* adjusting data (see [Data transformation](#data-transformation) below)
* and putting `SAXEvent`s to the output.

# Usage 

```js
const {XMLLexer, XMLReader} = require ('node-xml-toolkit')

const reader = new XMLReader ({...options})

someInputSream.pipe (new XMLLexer ()).pipe (reader)

for await (const e of reader) {
  console.log (e)
}
```

# Options
|Name|Default|Description|
|-|-|-|
|stripSpace  | false | If `true`, text fragments are trimmed|
|useEntities | true  | If `true`, the [EntityResolver](EntityResolver) is in use, otherwise `&...;` may occur in output|

# Computed properties
|Name|Type|Description|
|-|-|-|
|fixText | string => string | if `useEntities` is set on, [EntityResolver](EntityResolver)'s main method exposed; identity transformation otherwise |

# Data transformation
## Event substitution
* on stream end, the `{type: 'EndDocument'}` fake event (not a [SAXEvent](SAXEvent) instance) is published;
* for self enclosed elements, the extra `EndElement` event is generated with the same source as `StartElement`;

## Text aggregation
Sequences of text/CDATA fragments are reported as atomic `Characters` events.

If `useEntities` option is set on (by default), `Characters` fragments are transformed by [EntityResolver](EntityResolver) (CDATA never are).

To drop insignificant whitespace, use the `stripSpace` option. When it's set to `true`, every aggregated text fragment is [`trim`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trim)med down, emptied lines are ignored completely. So, for example, `<foo/>\n\n<bar/>` yields no `Characters` at all, but for `a <![CDATA[cdata]]> section` spaces are left in place.