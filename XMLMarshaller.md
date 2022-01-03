`XMLMarshaller` is a companion class to [XMLSchemata](XMLSchemata) implementing serialization of data objects to XML string according to a given XML schema element (normally, a complex type).

```js
const xs = await XMLSchemata.fromFile ('wsdl_related_stuff.xsd')

const m = createMarshaller (localName, namespaceURI)

const xml = m.stringify (data)
```
# Limitations

* No validation of any kind is implemented (and may not ever be at all).
* No polymorphism is available to date: no `choice` nor `xsi:type`.
* `xsi:nil` is not yet supported, all `null`s are represented by missing elements. `minOccurs` and `nillable` are ignored.
* Attributes are not yet supported, data fields are mapped to child elements only.
* All scalar data are written just `asString`, no format is checked for `date`, `decimal` etc.

Last items have higher TODO priority.