# Description
XMLLexer8 is a [transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)
* from a binary [Readable](https://nodejs.org/docs/latest/api/stream.html#readable-streams) stream representing the content of an XML (HTML and so on) document;
* to an object mode stream of [Buffer](https://nodejs.org/docs/latest/api/buffer.html)s representing complete raw byte sequences corresponding to its nodes.

# Limitations
* The input stream must be either in `utf-8` or in an 8-bit encoding which first half (up to 127th character) is equal to `ascii`'s one.

# Usage
```js
const nr = XMLLexer8 ({...options})

someBinaryInputStream.pipe (nr).pipe (someObjectOutputStream)
```

# Options
|Name|Default|Description|
|-|-|-|
|maxLength|1048576|Maximum length of a single node source, bytes|

# What it does
XMLLexer8 splits the incoming stream into byte ranges matching with following templates:
| ID | Template | Explanation |
|-|-|-|
|0|`<?` ... `?>`|PI / prolog|
|1|`<!--` ... `-->`|Comment|
|2|`<![CDATA[`  ...  `]]>`|CDATA|
|4|`<!` ... `[` ... `[`  ...  `]]>`|Conditional, complex doctype|
|8|`<!` ... `[` ... `]>`|Medium doctype|
|16|`<!` ... `>`|Doctype, atomic|
|32|`<` ... `>`|Element tag (opening, closing or both)|
|64| ... |Text node|