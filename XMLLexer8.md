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
|0|`<?xml` ... `?>`|Prolog|
|1|`<?` ... `?>`|Processing instruction|
|2|`<!--` ... `-->`|Comment|
|4|`<![CDATA[`  ...  `]]>`|CDATA|
|8|`<!` ... `[` ... `[`  ...  `]]>`|Conditional, complex doctype|
|16|`<!` ... `[` ... `]>`|Medium doctype|
|32|`<!` ... `>`|Doctype, atomic|
|64|`<` ... `>`|Element tag (opening, closing or both)|
|128| ... |Text node|