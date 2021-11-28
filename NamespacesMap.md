AttributesMap is a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) descendant representing [namespace declarations](https://www.w3.org/TR/xml-names/#dt-NSDecl) of an XML element in the context of all his ancestors.

# Constructor
```js
 const n = new NamespacesMap (xmlNode)
```
If xmlNode has a `parent`, copies the concent from its `namespacesMap`.

# Methods
|Name|Type|Description|
|-|-|-|
|getNamespaceURI (qName)|string|URI of the namespace for this [Qualified name](https://www.w3.org/TR/xml-names/#NT-QName)|
|getQName (localName, namespaceURI)|string|Construct the qualified name for the given pair|
