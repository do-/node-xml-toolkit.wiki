`SOAPHTTP` is a tool for composing SOAP envelopes and converting them to HTTP messages given ready SOAP headers and body.

```js
const http = require ('http')
const {SOAPHTTP} = require ('xml-toolkit')

let rq = new SOAPHTTP ('1.1')

rq.http.headers.SOAPAction = 'urn:SendRequest'

<wsse:Security xmlns:wsse="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-secext-1.0.xsd" xmlns:wsu="http://docs.oasis-open.org/wss/2004/01/oasis-200401-wss-wssecurity-utility-1.0.xsd" soapenv:actor="http://smev.gosuslugi.ru/actors/smev" soapenv:mustUnderstand="1">

rq.soap.Header.content  = '<wsse:Security xmlns:wsse=...  >'
rq.soap.Body.attributes = `Id="${someRandomUUID}"`
rq.soap.Body.content    = '<MyRequest><id>1</id></MyRequest>'
		
const {method, headers, body} = rq.build ().gzip ().http

http.request (endpointURL, {method, headers, body})
```