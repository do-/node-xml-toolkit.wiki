# Input

Consider a file `xs.xsd` containing an XML Schema with a fragment

```xml
  <xs:element name="ExportDebtRequestsResponse">
    <xs:annotation>
      <xs:documentation>Blah-blah</xs:documentation>
    </xs:annotation>
    <xs:complexType>
      <xs:choice>
        <xs:sequence>
          <xs:element name="request-data" type="tns:ExportDebtRequestType" maxOccurs="unbounded">
          <!-- ... and so on ... -->
```

and a plain js `Object`

```js
const data = {ExportDebtRequestsResponse: {	
  "request-data": {
   // ...
  }
}
```

# Problem

The goal is to obtain the valid XML text representing the `data` object according to the schema definition.

# Basic Solution

```js
  const xs = await XMLSchemata.fromFile ('xs.xsd')

  const xml = xs.stringify (data)
```