# Description

XMLLexerBodyString is the temporary buffer for an [XMLLexer](XMLLexer) receiving character (not binary) data.

# Implementation

## Members

| Name | Type | Description |
|-|-|-|
| body | String | The container |

## Methods

| Name, Params | Type | Description |
|-|-|-|
| append (chunk) | | append this chunk to the body |
| slice (from, to) | String | get the slice from `from` to `to`
| size () | | number of characters `body` |
| trim (start) | | replace the buffer with its slice from `start` |
| indexOfLt (fromPos) | int | indexOf ('<', fromPos) |
| indexOfGt (fromPos) | int | indexOf ('>', fromPos) |
| charCodeAt (pos) | int | As in String |
