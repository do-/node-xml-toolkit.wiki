`XSSimpleType` is a class which instances represent XML Schema's [simple type definitions](https://www.w3.org/TR/xmlschema11-2/#rf-defn).

Some of them are predefined, they correspond to [built in datatypes](https://www.w3.org/TR/xmlschema11-2/#built-in-datatypes). Others are constructed while loading [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata).

Its main method, `stringify (value)`, maps an arbitrary javaScript value into the corresponding string from the type's [lexical-space](https://www.w3.org/TR/xmlschema11-2/#dt-lexical-space), or throws an error unless such conversion is possible.

While `XSSimpleType` itself is abstract, its ancestors are heavily used by [`XMLMarshaller.stringify ()`](https://github.com/do-/node-xml-toolkit/wiki/XMLMarshaller#stringify). Hereafter, those derived classes are described with their specific `stringify` rules.

| Subclass | XML Types | Argument |
| - | - | - |
| `XSSimpleTypeQName` | [`QName`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#QName) | `{localName, namespaceURI}` |
| `XSSimpleTypeFloat` | [`double`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#double), [`float`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#float) | ! [isNaN()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/isNaN) |

# XSSimpleTypeQName 

Represents the [QName](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#QName) type. Input values must be `{localName, namespaceURI}` objects with `namespaceURI`s known to the containing [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata). Stringifies such objects as prefixed names.

# XSSimpleTypeFloat

Represents [`float`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#float) and [`double`](https://www.w3.org/TR/2012/REC-xmlschema11-2-20120405/datatypes.html#double). Input values must be numbers, more specifically must not comply to .