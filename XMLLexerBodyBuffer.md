# Description

XMLLexerBodyBuffer is the temporary buffer for an [XMLLexer](XMLLexer) receiving binary data.

# Implementation

## Members

| Name | Type | Description |
|-|-|-|
| body | Buffer | The container |
| encoding | string | Encoding to use in `slice`|
| isVirgin | boolean | `true` until `slice` is called for the 1st time|

## Methods

| Name, Params | Type | Description |
|-|-|-|
| append (chunk) | | append this chunk to the body |
| sliceWithBOM (from, to) | String | get the slice from `from` to `to`
| slice (from, to) | String | same as `sliceWithBOM`, but trims the byte order mark if present
| size () | | number of bytes in `body` |
| trim (start) | | replace the buffer with its slice from `start` |
| indexOfLt (fromPos) | int | indexOf ('<', fromPos) |
| indexOfGt (fromPos) | int | indexOf ('>', fromPos) |
| charCodeAt (pos) | int | As in String |
