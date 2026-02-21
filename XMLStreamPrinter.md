`XMLStreamPrinter` is a stream mode XML generator with [`XMLPrinter`](XMLPrinter)'s API.

```js
const {XMLStreamPrinter} = require ('xml-toolkit')

const xp = new XMLStreamPrinter ({
//  out: 
//  decl: {encoding: 'UTF-8', standalone: 1},
//  space: 2, 
//  attrSpace: 1, 
//  EOL: '\n',
//  level: 0, 
//  encodeLineBreaks: false,
})

const xml = xp
.openElement ('outer')
	.writeAttribute ('id', '1')
	.openElement ('inner')
		.writeCharacters ('txt')
	.closeElement ()
	.openElement ('leaf').closeElement ()
.closeElement ()
.text
```