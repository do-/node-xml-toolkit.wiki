`XMLMarshaller` is a means for generating valid XML according to a given [XML Schema](https://www.w3.org/XML/Schema) using it as a template to be filled in with data from plain [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)s.

The conception is based on EclipseLink MOXy's [Marshaller](https://eclipse.dev/eclipselink/documentation/4.0/moxy/moxy.html#JAXBJSON002) features related to JSON Documents.

# Constructor

```js
// const fs = require ('node:fs')
// out = fs.createWriteStream ('out.xml')

const xs = new XMLSchemata ('wsdl_related_stuff.xsd')

const m = xs.createMarshaller (localName, namespaceURI
//, {
//  out,
//  decl: {encoding: 'UTF-8', standalone: 1},
//  space: 2, 
//  attrSpace: 1, 
//  EOL: '\n',
//  level: 0, 
//  encodeLineBreaks: false,
// })
)
```

The 3rd, optional, argument is the bag of options for:
* either an [XMLStreamPrinter](XMLStreamPrinter) instance (with the `out` provided);
* or [XMLPrinter](XMLPrinter) (without one).


# Instance methods

## stringify

```js
// no `out` option: appending a string, the result is available immediately
const xml = m.stringify (data
//, {declaration : {encoding: 'UTF-5'}}
)

// `out` option set: writing to a stream
await new Promise ((ok, fail) => {
  out.on ('error', fail)
  out.on ('close', ok)
  m.stringify (data 
    //, {declaration : {encoding: 'UTF-5'}}
  )
})
```

### Synchronous vs. Streaming Mode

Based on whether the `out` option was passed to the constructor, the `stringify ()` method's semantics differs sligthtly:

* with no `out` option set, the serialization is totally synchronous and the resulting XML is the `stringify ()` return value;
* when the `out` option is provided, it must be a [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams) where the XML content is written to, so `stringify ()` returns `undefined` (unless an error is thrown) and it's up to the API consumer to watch for the `'finish'` or `'close'` event.

### Arrays and Readable Streams
Schema elements with `maxOccurs > 1` act like placeholders transforming [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)s into series of sibling tags:
```
[
  {Order: {amount: 1, price: 2.34}},
  {Order: {amount: 2, price: 1.60}},
]

<Order amount="1" price="2.34"/>
<Order amount="2" price="1.60"/>
```

In streaming mode (see the previous section), [Readable streams](https://nodejs.org/docs/latest/api/stream.html#readable-streams) may be used along with arrays:

```
Readable.from ([
  {Order: {amount: 1, price: 2.34}},
  {Order: {amount: 2, price: 1.60}},
])
```

This makes sense when generating huge, but almost flat XML documents from large datasets.

### Scalars

[Nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) values are represented either with no text at all (for [`minOccurs="0"`](https://www.w3.org/TR/xmlschema11-1/#Particle_details)) or with [`xsi:nil`](https://www.w3.org/TR/xmlschema11-1/#xsi_nil) attribute, according to the schema definition.

For all other values, see [XSSimpleType](XSSimpleType).

### Text content vs. attributes

Attribute only elements are naturally mapped from scalar valued plain objects:

```js
{Order: {amount: 1, price: 2.34}} // <Order amount="1" price="2.34"/>
```

Text only child elements are normally represented by scalar properties of data objects:

```js
{Outer: {Inner: 123}} // <Outer><Inner>123</Inner></Outer>
```

But how to represent data for elements with both attributes and text content? In this case, the text must be presented as a `null` named pseudo attribute:

```js
{Request: {Id: 1, null: 'HELO'}} // <Request Id="1">HELO</Request>
```

### Polymorphism with `xsi:type`

Sometimes, the element name is not enough to choose the right complex type, you have to point it explicitly with the `xsi:type` attribute. In xml-toolkit, `Symbol.for ('type')` can be used in such situations:

```js
AppData: {
  data: {
    [Symbol.for ('type')]: 'TheSpecialRequest',
    id:    123456,
    count: 1,
    page:  1
  }
}
```

### Dealing with wildcards

Some schemata (like [SOAP 1.1](https://schemas.xmlsoap.org/soap/envelope/)) contain `any` and `anyAttribute` [wildcards](https://www.w3.org/TR/xmlschema11-1/#Wildcards) corresponding to XML fragments of unknown structure.

For `stringify` to fill in such a wildcard, the content must be presented as a special object with `null` key is provided:

```js
xs.stringify ({
  Envelope: {
    Body: {                                // contains xs:any, xs:anyAttribute
      null: { // cannot be localName, so no possible confilct here
        '<someRequest>CODE</someRequest>': // raw XML content to be injected as xs:any
        {Id: 1 /*, ...*/}                  // "any" attributes key/value pairs
      }},
    }
  }
)
```
yields
```xml
<ns0:Envelope xmlns:ns0="http://schemas.xmlsoap.org/soap/envelope/">
  <ns0:Body Id="1"><someRequest>CODE</someRequest></ns0:Body>
</ns0:Envelope>
```

In application code, such values may be produced with the [`XMLSchemata.any`](XMLSchemata#any) convenience method.