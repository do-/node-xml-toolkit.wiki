# Input
Consider the following XML:
```xml
<root>
  <row>
    <Id>1</Id>
    <Name>John Doe</Name>
  </row>
  <!-- ... millions of rows ...-->
</root>
```
# Problem
The main goal is to transfrorm a readable stream representing the input xml into a stream of objects like
```js
//...
{
  Id: "1",
  Name: "John Doe",
}
//...
```