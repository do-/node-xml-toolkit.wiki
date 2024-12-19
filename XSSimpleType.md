`XSSimpleType` is a class which instances represent XML Schema's [simple type definitions](https://www.w3.org/TR/xmlschema11-2/#rf-defn).

Some of them are predefined, they correspond to [built in datatypes](https://www.w3.org/TR/xmlschema11-2/#built-in-datatypes). Others are constructed while loading [XMLSchemata](https://github.com/do-/node-xml-toolkit/wiki/XMLSchemata).

The main purpose of this class and its ancestors is to perform a mapping from arbitrary javaScript values into valid XML fragments for 
[XMLMarshaller.stringify](https://github.com/do-/node-xml-toolkit/wiki/XMLMarshaller#stringify).