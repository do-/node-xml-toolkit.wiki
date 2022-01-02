`NamespacePrefixesMap` is a [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) descendant representing aliases of [namespace declarations](https://www.w3.org/TR/xml-names/#dt-NSDecl) when writing XML text.

Unlike [NamespacesMap](NamespacesMap) it maps namespace URIs to generated prefixes `ns0`, `ns1` etc., not vice versa.

Instances of this class are not to be created from nor used in application code. They appear internally when [XMLSchemata](XMLSchemata) writes XML text for a given object.