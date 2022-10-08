`SOAP11` is a tool for composing SOAP 1.1 HTTP requests from plain data objects according to a given WSDL.

This is not a complete WS client as it hasn't ability to actually send messages and receive responses: those tasks are left to the [satandard](https://nodejs.org/docs/latest/api/http.html#httprequesturl-options-callback) HTTP agent or any of its alternatives.

What `SOAP11` do exactly is:
* composing the SOAP XML text (basically serializing data objects with [[XMLMarshaller]] according to the XML Schema)
* setting the HTTP headers, including the one named `SOAPAction`.

```js
const http = require ('http')
const {SOAP11} = require ('xml-toolkit')

const soap = await SOAP11.fromFile ('their.wsdl')


soap.http ({RequestElementNameOfTheirs})


const {method, headers, body} = rq.build ().gzip ().http

// body ==
// `<?xml version="1.0" encoding="utf-8"?>
// <soap:Envelope xmlns:soap="...">
//   <soap:Header><wsse:Security xmlns:wsse=...  ></soap:Header>
//   <soap:Body Id="${someRandomUUID}"><MyRequest><id>1</id></MyRequest></soap:Body>
// </soap:Envelope>`

http.request (endpointURL, {method, headers, body})