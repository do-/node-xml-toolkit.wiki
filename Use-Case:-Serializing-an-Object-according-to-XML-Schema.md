# Input

Consider an XML Schema with a fragment

```xml
  <xs:element name="ExportDebtRequestsResponse">
    <xs:annotation>
      <xs:documentation>Корневой элемент ответа экспорта из ГИС ЖКХ запросов о наличии задолженности за ЖКУ</xs:documentation>
    </xs:annotation>
    <xs:complexType>
      <xs:choice>
        <xs:sequence>
          <xs:element name="request-data" type="tns:ExportDebtRequestType" maxOccurs="unbounded">
          <!-- ... and so on ... -->
```xml