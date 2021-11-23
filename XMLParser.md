XMLParser is 
* a [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams)
* consuming [XMLLexer](XMLLexer)'s output,
* tranforming incoming strings into [SAXEvent](SAXEvent) objects,
* adjusting data
* and feeding `SAXEvent`s to its **abstract** method `publish`.

