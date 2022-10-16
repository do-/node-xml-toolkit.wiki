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
