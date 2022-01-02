`XMLSchemata` is a class representing a complete XML Schema.

It'a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) of target namespace URIs to corresponding [XMLSchema](XMLSchema) objects, with some additional fields and methods.

Currently, its main purpose is to provide the `stringify` method doing the opposite to [XMLNode.toObject](XMLNode.toObject) but somewhat analogous to `JSON.stringify`: serializing a plain object to XML according to the schema[ta].

# Some Details

The `[Symbol ('_index')]` field contains the map of all named schema objects to Sets of corresponding target namespaces. Normally, each of such sets must contain only one element. In this case, it's possible to unambiguously detect the schema by only a local element name (like `MyVerySpecialRequestType`). 