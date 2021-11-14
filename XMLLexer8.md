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
| Template | Explanation |
|-|-|
|`<?` ... `?>`|PI / prolog|
|`<!--` ... `-->`|Comment|
|`<![CDATA[`  ...  `]]>`|CDATA|
|`<!` ... `[` ... `[`  ...  `]]>`|Conditional, complex doctype|
|`<!` ... `[` ... `]>`|Medium doctype|
|`<!` ... `>`|Doctype, atomic|
|`<` ... `>`|Element tag (opening, closing or both)|
| ... |Text node|