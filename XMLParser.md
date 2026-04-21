`XMLParser` is a... synchronous XML parser.

It takes the source XML text in the form of a String (that must be loaded entirely) and gives out an [XMLNode](XMLNode) instance representing  its root (aka document) node with all hierarchy filled in.

If an [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata) is provided as the `xs` option, the content is additionally validated against it.

Elements and text/CDATA nodes are present in the output, all other (comments, prolog/processing instructions and exotic stuff like DTD) are ignored.

In application code, it may be convenient not to use raw [XMLNode](XMLNode), but somehow normalize it with:
* the `detach` instance method (as shown in the example below) or
* the [XMLNode.toObject](XMLNode.toObject) standalone transformer.

# Usage 

```js
const fs = require ('fs')
const {XMLParser, XMLSchemata} = require ('xml-toolkit')

const xml    = fs.readFileSync ('doc.xml')
// const xs  = new XMLSchemata ('schema.xsd')

const parser = new XMLParser  ({
// xs,
})

const document = parser.process (xml)

// Check for validation messages (if xs was provided)
if (parser.validationMessages.length > 0) {
  console.warn('Validation issues:', parser.validationMessages)
}

for (const element of document.detach ().children) {
  console.log (element.attributes)
}
```

# Options
|Name|Default|Description|
|-|-|-|
|useEntities | `true`  | If `true`, the [EntityResolver](EntityResolver) is in use, otherwise `&...;` may occur in output|
|useNamespaces | `true`  | If `true`, all element attributes are scanned for `xmlns...` prefixes|
|stripSpace  | `true` | If `true`, text fragments are trimmed|
|xs  | `undefined` | [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata) used for validation (if provided) |

# Properties
| Name | Type | Description |
|------|------|-------------|
| `validationMessages` | `Array<string>` | Array of validation messages (warnings/errors) collected during parsing. Populated only if `xs` option was provided. Safe to inspect after `process()` completes. |
| `document` | `XMLNode` \| `null` | Reference to the root node returned by `process()`. May be `null` if source was empty or contained no root element. |

# Methods
## `process (src)`

...

| Name, Params | Type | Description |
|-|-|-|
| src | String | XML to parse |

Return value: the [XMLNode](XMLNode) object representing the document element.

# Data transformation

Sequences of text/CDATA fragments are concatenated together to atomic `Characters` nodes.

If `useEntities` option is set on (by default), `Characters` fragments are transformed by [EntityResolver](EntityResolver) (CDATA never are).

To drop insignificant whitespace, use the `stripSpace` option. When it's set to `true`, every aggregated text fragment is [`trim`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/trim)med down, emptied lines are ignored completely. So, for example, `<foo/>\n\n<bar/>` yields no `Characters` at all, but for `a <![CDATA[cdata]]> section` spaces are left in place.

# Comparison to `XMLIterator`

`XMLParser` and `XMLIterator` and are both synchronous XML parsers reading a complete `String`. But:

|Name|Proto|Pro|Contra|
|-|-|-|-|
|`XMLIterator`|[`Iterable`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)| scans XML tag by tag, allows early completion| doesn't build hierarchy |
|`XMLParser`| none | simple | always allocates the complete document tree in memory |

In fact, `XMLParser` is built on top of `XMLIterator`.

# Comparison to `XMLReader`

`XMLParser` and `XMLReader` and are both high level XML parsers producing [XMLNode](XMLNode)s. But:

|Name|Proto|XML Source|Pro|Contra|
|-|-|-|-|-|
|`XMLReader`|[`Transform`](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamtransform)|[`Readable`](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams)| allows to scan huge XML with limited memory footprint| asynchronous by nature |
|`XMLParser`|none|`String`|can be used in synchronous contexts, e. g. in object constructors|limited size XML only|

So, `XMLReader` vs. `XMLParser` is basically like [fs.createReadStream](https://nodejs.org/dist/latest/docs/api/fs.html#fscreatereadstreampath-options) vs. [fs.readFileSync](https://nodejs.org/dist/latest/docs/api/fs.html#fsreadfilesyncpath-options).