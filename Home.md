As of moment of writing this line, `node-xml-toolkit` is merely a hobby module, yet it's used in a couple of real world projects.

There already is a plethora of XML parsers for node.js, the author is well aware of this fact.

The motive behind `node-xml-toolkit`, other than to practice in node.js, is to build a set of isolated, configurable and easy combinable components to implement real XML processing scenarios with best performance possible using low level optimizations.

# Installation

```
npm i xml-toolkit
```

# Using
* [Reading a Record List](https://github.com/do-/node-xml-toolkit/wiki/Use-Case:-Reading-a-Record-List)
* [Getting a Single Element](https://github.com/do-/node-xml-toolkit/wiki/Use-Case:-Getting-a-Single-Element)
* [Patching XML](https://github.com/do-/node-xml-toolkit/wiki/Use-Case:-Patching-XML)

# Components
* Stream readers:
  * [XMLLexer](XMLLexer)
  * [XMLReader](XMLReader)
* Standalone transformers:
  * [XMLNode.toObject](XMLNode.toObject) (aka MoxyLikeJsonEncoder)
* XML Data objects
  * [SAXEvent](SAXEvent)
    * [XMLNode](XMLNode)
  * [AttributesMap](AttributesMap)
  * [NamespacesMap](NamespacesMap)
* Helper objects
  * [EntityResolver](EntityResolver)

# References
* W3C specifications
  * [XML](https://www.w3.org/TR/xml/)
  * [DOM](https://www.w3.org/TR/WD-DOM/)
  * [Namespaces in XML](https://www.w3.org/TR/xml-names/)
* [The original SAX Project](http://www.saxproject.org/)
* [StAX: JSR-000173 Streaming API for XML Specification 1.0](https://download.oracle.com/otndocs/jcp/streaming_xml-1.0-fr-spec-oth-JSpec/)

