# Description
XMLLexer is a [transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)
* from a [Readable](https://nodejs.org/docs/latest/api/stream.html#readable-streams) stream representing the content of an XML (HTML and so on) document;
* to an **object** mode stream **of strings** representing its lexemes,

where by a lexeme we mean either 
* a text node
* or some pointy brackets delimited tag
  * including comments, processing instructions and all weird `<!` stuff inherited from SGML
    * and, yes `<![CDATA[` belongs here.

# Usage
```js
const lexer = XMLLexer ({...options})

someInputStream.pipe (lexer).pipe (someObjectOutputStream)

// or

lexer.on  ('data', s => console.log (s))
lexed.end ('<root>...</root>')

```
# Options
|Name|Default|Description|
|-|-|-|
|maxLength |1 << 20 |Maximum lexeme length (in bytes or characters)|

# Lexeme types
XMLLexer splits the incoming stream into strings matching following patterns:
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

The following combinations are precomputed:

| Constant | Value | Explanation |
|-|-|-|
|LX_SET_COMPLETE|511|Anything possible|
|LX_SET_DATA|LX_CDATA + LX_TAG + LX_TEXT|Practical data representing XML|

# Implementation

XMLLexer is a finite state machine with the following states:

| Constant | Buffer contetnts | Explanation |
|-|-|-|
|ST_TEXT| anyting but `<` ||
|ST_LT| `<` |Some tag opened|
|ST_LT_X| `<!` |Comment/CDATA/doctype opened|
|ST_TAG| `<...` |Awaiting the enclosing bracket|
|ST_TAG_X| `<!...` |Awaiting the enclosing bracket, adjusting it|

Following transitions are possible:

| From | To | Awaited | Explanation |
|-|-|-|-|
|ST_TEXT | ST_LT   | | `<` occured, buffered text is given out (if any)|
|ST_TEXT | ST_TEXT | | some other char occured|
|ST_LT | ST_LT_X | | `!` occured
|ST_LT | ST_TAG | `?>` | `!` occured
|ST_LT | ST_TAG | `>` | not `!`, normal tag
|ST_LT_X | ST_TAG | `-->` | `-` occured, must be a comment (unless broken)
|ST_LT_X | ST_TAG_X | `>` / `]>` / `]]>` | counting `[`s
|ST_TAG | ST_TEXT | | `>` occured, previous characters match -- giving out the tag
|ST_TAG_X | ST_TEXT | | `>` occured, previous characters match -- giving out the tag

All possible enclosing sequences (`>` chopped):

| Name | Value | Explanation |
|-|-|-|
| CL_DEAFULT | '' | default |
| CL_PI | `?` | for `<?` |
| CL_COMMENT | `--` | for `<!-` |
| CL_SQ_1 | `]` | if `[` occured in ST_TAG state and CL_DEAFULT awaited|
| CL_SQ_2 | `]]` | if `[` occured in ST_TAG state and CL_SQ_1 awaited |

Members

| Name | Type | Description |
|-|-|-|
| isBinary | Boolean |  |
| bodyBuffer | Buffer | What's left unparsed, if isBinary |
| bodyString | String | What's left unparsed, unless isBinary |
| state | int | Current state |
| start | int | Start of the current lexeme in buffer |
| pos | int | Position of the character to analyze |
| awaited | Buffer | Enclosing sequence |

Methods

| Name, Params | Type | Description |
|-|-|-|
| append (chunk) | | append this chunk to the buffer |
| slice () | String | find a lexem at `start`, move `start` and return the lexem found or null|
| trim () | | replace the buffer with its slice from `start` |
| indexOfLt () | int | indexOf ('<', this.start) |
| indexOfGt (fromPos) | int | indexOf ('<', fromPos) |
| charCodeAt (pos) | int | As in String |
| isClosed () | boolean | charCodeAt (pos) === '>', previous chars match awaited |
