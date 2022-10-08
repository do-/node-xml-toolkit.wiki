`SOAPHTTP` is a tool for composing SOAP envelopes and converting them to HTTP messages given ready SOAP headers and body.

```js
const http = require ('http')
const {SOAPHTTP} = require ('xml-toolkit')

let rq = new SOAPHTTP ('1.1')

rq.http.headers.SOAPAction = 'urn:SendRequest'

rq.soap.Header.content  = '<wsse:Security xmlns:wsse=...  >'
rq.soap.Body.attributes = `Id="${someRandomUUID}"`
rq.soap.Body.content    = '<MyRequest><id>1</id></MyRequest>'
		
const {method, headers, body} = rq.build ().gzip ().http

http.request (endpointURL, {method, headers, body})
```

# Members
|Name|Type|Description|
|-|-|-|
|soap|Object|{Header, Body}|
