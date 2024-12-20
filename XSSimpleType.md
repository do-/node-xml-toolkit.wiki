`XSSimpleType` is a class which instances represent XML Schema's [simple type definitions](https://www.w3.org/TR/xmlschema11-2/#rf-defn).

Some of them, the predefined ones, correspond to [built in datatypes](https://www.w3.org/TR/xmlschema11-2/#built-in-datatypes). Others are constructed while loading [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata). Each derived XML type is modelled by a single instance of a class extending the parent representation. All those are internal objects mostly used by [`XMLMarshaller.stringify ()`](https://github.com/do-/node-xml-toolkit/wiki/XMLMarshaller#stringify).

The main method, `stringify (value)`, maps an arbitrary non-[nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) `value` into the corresponding string from the type's [lexical space](https://www.w3.org/TR/xmlschema11-2/#dt-lexical-space), or throws an error when the argument is unacceptable. In the base implementation, it simply calls [toString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString). This is a fallback solution for exotic XML Schema types like [gYearMonth](https://www.w3.org/TR/xmlschema11-2/#gYearMonth) not having any natural counterpart in javaScript.

Specific ancestor classes do some necessary validation and conversion for numbers, dates and so on. Here is the reference on the class family:

| Subclass | XML Types | Acceptable Values 
| - | - | - |
| `XSSimpleTypeBoolean` | [`boolean`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#boolean) | `true`, `false`, `'true'`, `'false'`, `1`, `0`, `'1'`, `'0'` | 
| `XSSimpleTypeDate` | [`date`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#date) | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) (ISO), [Date() constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date) argument  | 
| `XSSimpleTypeDateTime` | [`dateTime`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#dateTime) | [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) (ISO), [Date() constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date) argument  | 
| `XSSimpleTypeDecimal` | [`decimal`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#decimal) | ! [isNaN()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN) | 
| `XSSimpleTypeInteger` | [`integer`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#integer) | [Number.isInteger()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isInteger) | 
| `XSSimpleTypeFloat` | [`double`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#double), [`float`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#float) | ! [isNaN()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN) |
| `XSSimpleTypeQName` | [`QName`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#QName) | `{localName, namespaceURI}` |
| `XSSimpleType` | all other | non-[nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) |

# Limitations
In general, the output is not guaranteed to be valid for any possible incoming value. 

There is a certain functionality/performance trade-off here. The application developer is expected to supply some reasonable content.

# Date & Time

`XSSimpleTypeDate` and `XSSimpleTypeDateTime` receive either a string or any other [Date () parameter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date#parameters), including a `Date` instance.

Input strings are mentioned separately because they are considered preformatted according to [XML standards](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#dt-dt-7PropMod) (which comply to the widely supported [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html) specification). In this case, no `Date` object is constructed to be serialized back, but, for the sake of performance, the value is mostly passed through, optionally trimmed down.

For instance, `XSSimpleTypeDate` leaves any 10 char long string as is, without spending a CPU cycle on checking for YYYY-MM-DD format, month number, leap year etc. It's OK to supply a `dateTime` value for a `date` placeholder, the time part will be truncated based on length only, but `xml-toolkit` will never try to fix any random content.

# [Restriction Facets](https://www.w3.org/TR/xmlschema11-2/#restriction) supported
## fractionDigits
For simple types derived from [`decimal`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#decimal) by applying restrictions, the last [fractionDigits](https://www.w3.org/TR/xmlschema11-2/#rf-fractionDigits) facet is used. For instance, for a type restricted with
```xml
<fractionDigits value='2'/>
```
the output will be calculated with [`toFixed (2)`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toFixed).

## pattern

Each `XSSimpleType` instance keeps the list of [RegExp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp)s mentioned in all [pattern](https://www.w3.org/TR/xmlschema11-2/#rf-pattern) restricting facets up by the inheritance tree. The `stringify (value)` method  scans through possible textual representations and returns the first one satisfying all restrictions.

For instance, the base `XSSimpleTypeBoolean` outputs `true` as the [canonical](https://www.w3.org/TR/xmlschema11-2/#f-booleanCanmap) `true`, but its ancestor generated for SOAP 1.1's [`mustUnderstand`](https://schemas.xmlsoap.org/soap/envelope/#:~:text=attribute%20name%3D%22-,mustUnderstand,-%22%3E) attribute

```xml
<xs:simpleType>
  <xs:restriction base="xs:boolean">
    <xs:pattern value="0|1"/>
  </xs:restriction>
</xs:simpleType>
```
prints `1` instead.