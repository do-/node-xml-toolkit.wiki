# Description
XMLNodeReader8 is a [transform](https://nodejs.org/docs/latest/api/stream.html#class-streamtransform)
* from a binary [Readable](https://nodejs.org/docs/latest/api/stream.html#readable-streams) stream representing the content of an XML (HTML and so on) document;
* to an object mode stream of [Buffer](https://nodejs.org/docs/latest/api/buffer.html)s representing complete raw byte sequences corresponding to its nodes.

# Limitations
* The input stream must be either in `utf-8` or in an 8-bit encoding which first half (up to 127th character) is equal to `ascii`'s one.