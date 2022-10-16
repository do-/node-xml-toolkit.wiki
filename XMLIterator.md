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

* `XMLLexer` takes the source in the form of a Stream and represents a Transform (thus, an asynchronous iterator) designed to process documents of any size with a limited memory footprint;
* `XMLIterator` requires the source to be completely loaded in memory as a finite string, but provides the regular `Iterator` that can be used in synchronous environments (e. g. in object constructors).

So, `XMLLexer` vs. `XMLIterator` is basically like [fs.createReadStream](https://nodejs.org/dist/latest/docs/api/fs.html#fscreatereadstreampath-options) vs. [fs.readFileSync](https://nodejs.org/dist/latest/docs/api/fs.html#fsreadfilesyncpath-options).