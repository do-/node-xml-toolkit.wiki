`XMLMarshaller` is a means for generating valid XML according to a given [XML Schema](https://www.w3.org/XML/Schema) using it as a template to be filled in with data from plain [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)s.

The conception is based on EclipseLink MOXy's [Marshaller](https://eclipse.dev/eclipselink/documentation/4.0/moxy/moxy.html#JAXBJSON002) features related to JSON Documents.

# Instance methods

## stringify

```js
const xs = new XMLSchemata ('wsdl_related_stuff.xsd')

const m = xs.createMarshaller (localName, namespaceURI)

const xml = m.stringify (data /*, {
// localName   : 'otherThanDataRootKey', 
// declaration : {encoding: 'UTF-5'},
}*/)
```

### Scalar type conversions
See [XSSimpleType](XSSimpleType)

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

### Limitations

* Probably forever:
  * Virtually no validation of any kind
    * except for edge cases like a `true` value for a `dateTime` field: then, XMLMarshaller will throw an error
    * and, maybe, later, for exotic scalar types like [gDay](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#gDay))
  * No `xsi:type` polymorphism
* Pesky things
  * `choice` is implemented as an alias to `sequence`: if data are supplied for two or more branches of one `choice`, the result will be invalid.
  * `hexBinary` and `base64Binary` encoding should be supported for `Buffer` values.