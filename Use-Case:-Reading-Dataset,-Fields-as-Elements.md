# Input
Consider the following XML:
```xml
<Data>
  <Record>
    <Id>1</Id>
    <Name>John Doe</Name>
  </Record>
  <!-- ... millions of rows ...-->
</Data>
```
# Problem
The main goal is to transfrorm `xmlSource`, a readable utf8 bytes stream representing the input xml, into `records`: a stream of objects like
```js
//...
{
  Id: "1",
  Name: "John Doe",
}
//...
```
# Basic Solution
```js
const {XMLReader, XMLNode} = require ('xml-toolkit')

const records = new XMLReader ({

  filterElements : 'Record', 

  map            : XMLNode.toObject ()

}).process (xmlSource)

// await someLoader.load (records)
```