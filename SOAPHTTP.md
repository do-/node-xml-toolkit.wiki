`SOAPHTTP` is a tool for composing SOAP envelopes and converting them to HTTP messages given ready SOAP headers and body.

```js
const http = require ('http')
const {SOAPHTTP} = require ('xml-toolkit')

let rq = new SOAPHTTP ('1.1')

rq.http.headers.SOAPAction = SOAPAction

rq.soap.Body.content = this.xs.stringify (o)
		
const {method, headers, body} = rq.build ().http

http.request (endpointURL, {method, headers, body})
```