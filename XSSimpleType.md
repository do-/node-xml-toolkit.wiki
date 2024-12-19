`XSSimpleType` is a class which instances represent XML Schema's [simple type definitions](https://www.w3.org/TR/xmlschema11-2/#rf-defn).

Some of them are predefined, they correspond to [built in datatypes](https://www.w3.org/TR/xmlschema11-2/#built-in-datatypes). Others are constructed while loading [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata). Anyway, those are internal objects basically used by [`XMLMarshaller.stringify ()`](https://github.com/do-/node-xml-toolkit/wiki/XMLMarshaller#stringify).

The main method, `stringify (value)`, maps an arbitrary non-[nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) `value` into the corresponding string from the type's [lexical-space](https://www.w3.org/TR/xmlschema11-2/#dt-lexical-space), or throws an error unless such conversion is possible. In the base implementation, it simply calls [toString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/toString), but specific ancestor classes do some necessary validation and conversion.

| Subclass | XML Types | Acceptable Values 
| - | - | - |
| `XSSimpleTypeBoolean` | [`boolean`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#boolean) | `true`, `false`, `'true'`, `'false'`, `1`, `0`, `'1'`, `'0'` | 
| `XSSimpleTypeDate` | [`date`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#date) | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date), [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) (ISO)  | 
| `XSSimpleTypeDateTime` | [`dateTime`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#dateTime) | [Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date), [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String) (ISO)  | 
| `XSSimpleTypeDecimal` | [`decimal`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#decimal) | ! [isNaN()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN) | 
| `XSSimpleTypeInteger` | [`integer`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#integer) | [Number.isInteger()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isInteger) | 
| `XSSimpleTypeFloat` | [`double`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#double), [`float`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#float) | ! [isNaN()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN) |
| `XSSimpleTypeQName` | [`QName`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#QName) | `{localName, namespaceURI}` |
| `XSSimpleType` | all other | non-[nullish](https://developer.mozilla.org/en-US/docs/Glossary/Nullish) |
