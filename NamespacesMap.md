AttributesMap is a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) descendant representing [namespace declarations](https://www.w3.org/TR/xml-names/#dt-NSDecl) of a parsed XML element in the context of all his ancestors.

The special key `''` corresponds to the default namespace.

# Constructor
```js
 const n = new NamespacesMap (xmlNode)
```
If xmlNode has a `parent`, copies all entries from its `namespacesMap`.

# Properties
|Name|Type|Description|
|-|-|-|
|`default` | `string` | For an instance attached to a node, the value read from the `xmlns` attribute. Not copied from parent nodes.|


# Methods
|Name|Type|Description|
|-|-|-|
|getNamespaceURI (qName, useDefault = false)|string|URI of the namespace for this [Qualified name](https://www.w3.org/TR/xml-names/#NT-QName)|
|getQNames (localName, namespaceURI)|* string|Iterates over all possible qualified names for the given pair|
