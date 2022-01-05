# Input

Consider an XML Schema with a fragment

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

and a plain js data `Object`

```js
{ExportDebtRequestsResponse: {	
  "request-data": {
   // ...
  }
}
```

# Problem

The goal is to obtain the valid XML text representing the data object according to the schema definition.