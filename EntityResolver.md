EntityResolver is used by [XMLReader](XMLReader) for resolving [Character and Entity References](https://www.w3.org/TR/xml/#sec-references).

# Limitations
Currently, only [5 predefined entities](https://www.w3.org/TR/xml/#sec-predefined-ent) and numerical ones are supported.

# Methods
| Name, Params | Type | Description |
|-|-|-|
| fix (string) | string | Replace all entity references with the corresponding values and return the resulting string |

# Members
| Name| Type | Description |
|-|-|-|
| body | Map | Entity definition cache: `'amp' => '&'` etc.|