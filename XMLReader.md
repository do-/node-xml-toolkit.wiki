XMLReader is 
* an object mode [Writable stream](https://nodejs.org/docs/latest/api/stream.html#writable-streams)
* consuming [XMLLexer](XMLLexer)'s output (distinct XML tags and text fragments),
* tranforming incoming strings into [SAXEvent](SAXEvent) objects,
* adjusting data
* and feeding `SAXEvent`s to its **abstract** method `publish`.

