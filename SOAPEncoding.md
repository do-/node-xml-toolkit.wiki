`SOAPEncoding` is a class partially implementing the [SOAP Encoding](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383512) style.

# Constructor
```js
 const se = new SOAPEncoding (
//  {
//    emptyScalar: undefined, // may be null
//  }
 )
```

## Options
|Name|Defaullt|Description|
|-|-|-|
|`emptyScalar` | `undefined` | The value for empty simple typed elements without `xsi:nil` set, e.g. `<value xsi:type="xsd:string"/>`

# Methods

## `decode (node)`
For a given [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode), returns the corresponding plain javaScript Object.

Any value with truthy `xsi:nil` is read as `null`.

All values of [simple Types](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383514) <u>having some text content</u> are read as strings (numbers are NOT parsed).

Empty elements of simple Types are read as `emptyScalar` (`undefined` by default).

`Map`s from `http://xml.apache.org/xml-soap` namespace are read as Objects. Entries with `undefined` values are skipped, so empty scalar elements are ignored by default, but this can be changed by setting `emptyScalar` to `null`.

[Arrays](https://www.w3.org/TR/2000/NOTE-SOAP-20000508/#_Toc478383522) are read as regular [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)s.

