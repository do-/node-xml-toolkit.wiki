`SOAPEncoding` is a class partially implementing the [SOAP Encoding](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383512) style.

# Constructor
```js
 const se = new SOAPEncoding (
//  {
//    emptyScalar: undefined, // may be null
//  }
 )
```
# Methods

## `decode (node)`
For a given [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode), returns the corresponding plain javaScript Object.

Anything with truthy `xsi:nil` is read as `null`.

[Arrays](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383522) are read as Arrays.

`Map`s from `http://xml.apache.org/xml-soap` namespace are read as Objects.

All [simple Types](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383514) are read as strings.