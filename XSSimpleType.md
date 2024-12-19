`XSSimpleType` is a class which instances represent XML Schema's [simple type definitions](https://www.w3.org/TR/xmlschema11-2/#rf-defn).

Some of them are predefined, they correspond to [built in datatypes](https://www.w3.org/TR/xmlschema11-2/#built-in-datatypes). Others are constructed while loading [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata).

Its main method, `stringify (value)`, maps an arbitrary javaScript value into the corresponding string from the type's [lexical-space](https://www.w3.org/TR/xmlschema11-2/#dt-lexical-space).