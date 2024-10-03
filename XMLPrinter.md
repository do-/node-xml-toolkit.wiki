`XMLPrinter` is a utility class for generating well formed XML text using a minimalistic low level API.

Depending on the `space` option, the output can be either onelined (undefined `space`) or pretty printed, when each nesting level is indented with the `space` string or `space` number of `0x20` characters.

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
| Name | Default | Description |
| - | - | - |
| `attrSpace` | `undefined` | The additional indent for attributes. Similarly to `space`, can be set as a string or a number. When set, a line is added for each attribute. Otherwise, each opening tag belong to one line|
| `encodeLineBreaks` | `true` | Whether to print line breaking characters as nuberical entities |
| `space` | `undefined` | A literal string or the number of space (0x20) characters to indent opening and closing tags |
| `level` | `0` | The additional indent level for each string |
| `EOL` | `undefined` | [os.EOL](https://nodejs.org/docs/latest/api/os.html#oseol) by default, this value is used for line breaks |

 