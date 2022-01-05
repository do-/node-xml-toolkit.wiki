`XMLMarshaller` is a companion class to [XMLSchemata](XMLSchemata) implementing serialization of data objects to XML string according to a given XML schema element (normally, a complex type).

```js
const xs = await XMLSchemata.fromFile ('wsdl_related_stuff.xsd')

const m = createMarshaller (localName, namespaceURI)

const xml = m.stringify (data)
```
# Description

`XMLMarshaller` can be considered a JSON to XML converter: it does the exactly opposite to [XMLNode.toObject](XMLNode.toObject), with similar (but inverse) structure transformations.

# Limitations

* Probably forever:
  * Virtually no validation of any kind
    * except for edge cases like a `true` value for a `dateTime` field: then, XMLMarshaller will throw an error
  * No `xsi:type` polymorphism
* Minor performance issues not to be fixed shortly:
  * Namespace prefixes are always prepended, `...FormDefault="unqualified"` are ignored.  
  * Elements with zero length content have explicit closing tags, self enclosing is not used.
  * `"` are escaped as `&quot;` not only in attribute values, but in text nodes too.
* Pesky things
  * `choice` is implemented as an alias to `sequence`: if data are supplied for two or more branches of one `choice`, the result will be invalid.
  * `xsi:nil` is not supported, all `null`, `undefined` and non existing values are represented by missing elements. `minOccurs` and `nillable` are ignored.