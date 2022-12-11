# Input

You have:
* a WSDL file `myService.wsdl` stored in a local filesystem with all dependencies;
* a function named `myMethod (rq)` that calculates a response for any given [HTTP request](https://nodejs.org/docs/latest/api/http.html#class-httpclientrequest):
  * normally, the output is a single property object `{MyMethodResponse: {...}}`, where `MyMethodResponse` is a local name of the element representing the corresponding message type;
  * otherwise, an `Error` is thrown. 

# Problem

Send the [HTTP response](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse) `rp` representing the obtained result as a SOAP message.

# Solution outline

```js
const {XMLSchemata, SOAP11, SOAPFault} = require ('xml-toolkit')

const xs = new XMLSchemata (`myService.wsdl`)

let body, statusCode

try {  
  body = xs.stringify (myMethod (rq))
  statusCode = 200
}
catch (x) {
  body = new SOAPFault (x)
  statusCode = 500
}

rp.writeHead (statusCode, {
  'Content-Type': SOAP11.contentType,
})

rp.end (SOAP11.message (body))
```