AttributesMap is a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) descendant connected to [XMLReader](XMLReader) internals to process 
* [attributes](https://www.w3.org/TR/xml/#NT-Attribute) and 
* [namespace declarations](https://www.w3.org/TR/xml-names/#dt-NSDecl).

# Constructor
```js
 const a = new AttributesMap (entityResolver = null, nsMap = null)
```
# Methods

## `set (key, value)`

The [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/set) method is redefined so:
* zero length string value (`''`) is replaced by `null` (Oracle database style);
* if `xmlReader.useEntities` is set on, the `value` is handled with [EntityResolver](EntityResolver) before being set;
* if `nsMap` is not null and the `key` is `'xmlns'` or starts with `'xmlns:'`, the value is stored in `nsMap` instead of the current object.

## `get (name[, namespaceURI])`

If `namespaceURI` is set, `nsMap` is scanned for prefixes mapped to it, corresponding qualified names are constructed and used as lookup keys.

## `getLocalName (qName)`

Returns the part of `qName` after `':'`, or the whole `qName` unless it contains `':'`. Proxy to [XMLNode](XMLNode).getLocalName (qName).

## `getNamespaceURI (qName)`

Returns the namespace URI for this [Qualified name](https://www.w3.org/TR/xml-names/#NT-QName). Proxy to [NamespacesMap](NamespacesMap).getNamespaceURI (qName).
