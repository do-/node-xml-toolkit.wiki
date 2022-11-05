# Description

`XMLIterator` is a low level synchronous XML parser implemented as an ECMAScript [iterator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols).

It takes a [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) containing a whole XML document and parses it giving out a sequence of [XMLNode](XMLNode) instances.

For self enclosed tags, a pair of objects (StartElement / EndElement) is emitted.

# Usage
```js
  const xml = fs.readFileSync ('small.xml', 'utf-8')
	
  for (const node of new XMLIterator (xml, {})) 
    if (node.isStartElement && node.localName === 'user') 
      return node.attributes.get ('id')  
```
# Options
|Name|Default|Description|
|-|-|-|
|entityResolver | [EntityResolver](EntityResolver) | to be used with generated [XMLNode](XMLNode)s|

# Comparison to `XMLLexer`

`XMLLexer` and `XMLIterator` and are both low level XML parsers splitting pointy bracket delimited text to syntactically atomic tokens. But:

|Name|Proto|XML Source|Pro|Contra|
|-|-|-|-|-|
|`XMLLexer`|[`Transform`](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamtransform)|[`Readable`](https://nodejs.org/dist/latest/docs/api/stream.html#readable-streams)| limited memory footprint with any XML size | asynchronous by nature |
|`XMLIterator`|[`Iterable`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)|`String`|can be used in synchronous `for ... of`,  e. g. in object constructors| limited size XML only |

So, `XMLLexer` vs. `XMLIterator` is basically like [fs.createReadStream](https://nodejs.org/dist/latest/docs/api/fs.html#fscreatereadstreampath-options) vs. [fs.readFileSync](https://nodejs.org/dist/latest/docs/api/fs.html#fsreadfilesyncpath-options).

# Comparison to `XMLParser`

`XMLParser` and `XMLIterator` and are both synchronous XML parsers reading a complete `String`. But:

|Name|Proto|Pro|Contra|
|-|-|-|-|-|
|`XMLParser`| none | ... | ... |
|`XMLIterator`|[`Iterable`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)|...| ... |

So, `XMLLexer` vs. `XMLIterator` is basically like [fs.createReadStream](https://nodejs.org/dist/latest/docs/api/fs.html#fscreatereadstreampath-options) vs. [fs.readFileSync](https://nodejs.org/dist/latest/docs/api/fs.html#fsreadfilesyncpath-options).