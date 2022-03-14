`XMLSchemata` is a class representing a complete XML Schema.

It'a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) of target namespace URIs to corresponding [XMLSchema](XMLSchema) objects, with some additional fields and methods.

Currently, its main purpose is to provide the `createMarshaller` and `stringify` methods.

# Static Methods
## `fromFile`

```js
const xs = await XMLSchemata.fromFile ('wsdl_related_stuff.xsd')
```

This asynchronous method loads XML schemata starting with the provided file and then hierarchically by `import` elements.

### Limitations

* `import` is supported, but `include` is not yet;
* only relative paths are supported as `schemaLocation`s.

# Instance Methods

## `createMarshaller`

```js
const xs = await XMLSchemata.fromFile ('wsdl_related_stuff.xsd')

const m = xs.createMarshaller (localName, namespaceURI)

const xml = m.stringify (data)
```

This method creates an instance of [XMLMarshaller](XMLMarshaller) corresponding to the complex type with the mentioned `localName` and `namespaceURI`. That object is ready to serialize data to XML according to that schema fragment.

## `stringify`

This method does exactly the opposite to [XMLNode.toObject](XMLNode.toObject) but somewhat analogous to `JSON.stringify`: it serializes a plain object to XML according to the schema[ta] loaded.

The input object must consist of exactly one entry with the key corresponding to the local name of some complex type: 

```js

const xs = await XMLSchemata.fromFile ('wsdl_related_stuff.xsd')

const xml = xs.stringify ({
  MySoapRequest: {
    id: 1,
    amount: 1000,
    //...
  }
})
```

Actually, the serialization is done by [XMLMarshaller](XMLMarshaller) -- see the corresponding page for details, e. g. on current limitations.

`XMLSchemata`'s `stringify` method is only a convenience wrapper method creating a temporary `XMLMarshaller` guessing (if possible) the schema by the root element name and using it.

# Some Details

The `[Symbol ('_index')]` field contains the map of all named schema objects to Sets of corresponding target namespaces. Normally, each of such sets must contain only one element. In this case, it's possible to unambiguously detect the schema by only a local element name (like `MyVerySpecialRequestType`). 