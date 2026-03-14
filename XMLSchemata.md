`XMLSchemata` is a class representing a complete set of [XMLSchema](https://github.com/do-/node-xml-toolkit/wiki/XMLSchema) instances, with all [import](https://www.w3.org/TR/xmlschema11-1/#composition-schemaImport)s resolved.

More precisely, it's a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) of target namespace URIs to corresponding [XMLSchema](XMLSchema) objects, with some additional fields and methods.

This class has two basic purposes:

1) to produce [XMLMarshaller](https://github.com/do-/node-xml-toolkit/wiki/XMLMarshaller) instances for translating data objects into valid XML documents according to a given XML Schema:

```js
const xs = new XMLSchemata ('wsdl_related_stuff.xsd')

const m = xs.createMarshaller (
  localName 
  , namespaceURI
  , {space: 2} // see XMLPrinter for more
)

const xml = m.stringify (data)
```

2) To represent an XML Schema for validation while parsing:

```js
const xs  = new XMLSchemata ('business_data.xsd')
const p   = new XMLParser ({xs})
const doc = XMLNode.toObject () (p.process (xml))
```

# Constructor

```js
const xs = new XMLSchemata ('wsdl_related_stuff.xsd') // or some.wsdl
```

This loads XML schemata starting with the provided file and then hierarchically by `import` elements.

### Limitations

* `import` is supported, but `include` is not yet;
* only relative paths are supported as `schemaLocation`s.

# Instance Methods

## `createMarshaller`

This method creates an instance of [XMLMarshaller](XMLMarshaller) corresponding to the complex type with the mentioned `localName` and `namespaceURI`. That object is ready to serialize data to XML according to that schema fragment.

## `stringify`

This method does exactly the opposite to [XMLNode.toObject](XMLNode.toObject) but somewhat analogous to `JSON.stringify`: it serializes a plain object to XML according to the schema[ta] loaded.

The input object must consist of exactly one entry with the key corresponding to the local name of some complex type: 

```js

const xs = new XMLSchemata ('wsdl_related_stuff.xsd')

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

# Static Methods

## `any`
Wraps a pair of arguments in a special object to fill in `xs:any` [wildcards](https://www.w3.org/TR/xmlschema11-1/#Wildcards) during `stringify`.

`xml` and `attr` may be passed as two separate arguments or as a 2-element Array.

```js

const xml = '<someRequest>CODE</someRequest>'
const attr = {Id: 1}

const Envelope = {Body: XMLSchemata.any (xml, attr)}
  // = {null: {"<someRequest>CODE</someRequest>": {Id: 1}}}

const Envelope = {Body: XMLSchemata.any ([xml, attr])}
  // same result
```

### Parameters

#### `xml`

A raw String to be injected by `stringify` as `any`'s content without any additional processing (e. g. escaping unsafe characters).

#### `attr`

An object to be injected as `anyAttribute`'s attribute-like key/value pairs: real attributes, or maybe namespace definitions. Values are not processed, neither are keys, so the latter may contain raw namespace prefixes.

This parameter is optional.

# Some Details

The `[Symbol ('_index')]` field contains the map of all named schema objects to Sets of corresponding target namespaces. Normally, each of such sets must contain only one element. In this case, it's possible to unambiguously detect the schema by only a local element name (like `MyVerySpecialRequestType`). 