# Description
XMLLexer8 is a [transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)
* from a binary [Readable](https://nodejs.org/docs/latest/api/stream.html#readable-streams) stream representing the content of an XML (HTML and so on) document;
* to an **object** mode stream **of strings** representing its lexemes.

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
|encoding|utf-8|The input stream encoding|
|maxLength|1048576|Maximum length of a single node source, bytes|
|types|LX_SET_DATA|Bit mask of lexeme types|

# Lexeme types
XMLLexer8 splits the incoming stream into byte ranges matching with following templates:
| ID | Constant | Template | Explanation |
|-|-|-|-|
|1|LX_PROLOG|`<?xml` ... `?>`|Prolog|
|2|LX_PI|`<?` ... `?>`|Processing instruction|
|4|LX_COMMENT|`<!--` ... `-->`|Comment|
|8|LX_CDATA|`<![CDATA[`  ...  `]]>`|CDATA|
|16|LX_EXCL_2|`<!` ... `[` ... `[`  ...  `]]>`|Conditional, complex doctype|
|32|LX_EXCL_1|`<!` ... `[` ... `]>`|Medium doctype|
|64|LX_EXCL_0|`<!` ... `>`|Doctype, atomic|
|128|LX_TAG|`<` ... `>`|Element tag (opening, closing or both)|
|256|LX_TEXT| ... |Text node|

| Constant | Value | Explanation |
|-|-|-|
|LX_SET_COMPLETE|511|Anything possible|
|LX_SET_DATA|LX_CDATA + LX_TAG + LX_TEXT|Practical data representing XML|
