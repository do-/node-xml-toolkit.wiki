
# Constructor
```js
const xp = new XMLPrinter ({
//  space: 2, 
//  attrSpace: 1, 
//  EOL: '\n',
//  level: 0, 
//  encodeLineBreaks: false,
})
```
## Options
|Name|Description|
| - | - |
| `EOL` | [os.EOL](https://nodejs.org/docs/latest/api/os.html#oseol) by default, this value is used for line breaks |
| `attrSpace` | The additional indent for attributes. Similarly to `space`, can be set as a string or a number. When set, a line is added for each attribute. Otherwise, each opening tag belong to one line|
| `encodeLineBreaks` | Whether to print line breaking characters as nuberical entities |
| `space` | A literal string or the number of space (0x20) characters to indent opening and closing tags |
| `level` | The additional indent level for each string |

 