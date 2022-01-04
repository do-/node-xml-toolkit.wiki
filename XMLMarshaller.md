`XMLMarshaller` is a companion class to [XMLSchemata](XMLSchemata) implementing serialization of data objects to XML string according to a given XML schema element (normally, a complex type).

```js
const xs = await XMLSchemata.fromFile ('wsdl_related_stuff.xsd')

const m = createMarshaller (localName, namespaceURI)

const xml = m.stringify (data)
```
# Limitations

* No validation of any kind is implemented (and may not ever be at all).
* No polymorphism (`xsi:type`) is supported.
* `choice` is considered an alias to `sequence`: it's the developer's responsibility to supply data for only one branch of each `choice`;
  * by the way: `all` is treated equally, but it seems to be OK.
* `xsi:nil` is not supported, all `null`, `undefined` and non existing values are represented by missing elements. `minOccurs` and `nillable` are ignored.
* All scalar data are written just `asString`, no format is checked for `date`, `decimal` etc.

Last items have higher TODO priority.