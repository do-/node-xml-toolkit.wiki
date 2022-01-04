`XMLMarshaller` is a companion class to [XMLSchemata](XMLSchemata) implementing serialization of data objects to XML string according to a given XML schema element (normally, a complex type).

```js
const xs = await XMLSchemata.fromFile ('wsdl_related_stuff.xsd')

const m = createMarshaller (localName, namespaceURI)

const xml = m.stringify (data)
```
# Limitations

* Probably forever:
  * No validation of any kind
  * No `xsi:type` polymorphism
* Minor performance issues not to be fixed shortly:
  * Each element has separate opening and closing tag, self enclosing is not used;
  * Namespace prefixes are always prepended, `...FormDefault="unqualified"` are ignored.
* Pesky things
  * `choice` is implemented as an alias to `sequence`: the application code must supply data for only one branch 
* TODO:
  * `xsi:nil` is not supported, all `null`, `undefined` and non existing values are represented by missing elements. `minOccurs` and `nillable` are ignored.
  * All scalar data are written just `asString`, no format is checked for `date`, `decimal` etc.