`NamespacePrefixesMap` is a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) descendant representing aliases of [namespace declarations](https://www.w3.org/TR/xml-names/#dt-NSDecl) when writing XML text.

Unlike [NamespacesMap](NamespacesMap) it maps namespace URIs to generated prefixes: `ns0`, `ns1` etc. which makes sense solely for XML serialization tasks. Naturally, this is an [XMLMarshaller](XMLMarshaller) internal class.

# Constructor

```js
const NamespacePrefixesMap = require ('node-xml-toolkit/lib/NamespacePrefixesMap.js')
let ns = new NamespacePrefixesMap (myXMLSchemata)
```

Generates prefixes for all namespaces in a given [XMLSchemata](XMLSchemata).

# Methods
## `QName`

```js
let qName = ns.QName (localName, namespaceURI)
```

