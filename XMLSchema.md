`XMLSchema` is a class representing a set of [XML Schema](https://www.w3.org/XML/Schema) objects belonging to a single target namespace.

Unlike [XMLSchemata](XMLSchemata), it's an internal class not intended for direct use in application code.

Basically, it'a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) of names to plain objects representing simple/complex types and so on. Those objects, produced by [XMLNode.toObject](XMLNode.toObject) and extended with `_type` and `targetNamespace` fields, have the following form:

```
{
  name: 'BaseRequestType',
  sequence: { element: [ [Object], [Object] ] },
  attribute: { name: 'Id', type: 'xs:ID' },
  _type: 'complexType',
  targetNamespace: 'urn://...',
}
```