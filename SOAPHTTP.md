`SOAPHTTP` is a tool for composing SOAP envelopes and converting them into HTTP messages given ready SOAP headers and body.

```js
const http = require ('http')
const {SOAPHTTP} = require ('xml-toolkit')

let rq = new SOAPHTTP ('1.1')

rq.http.headers.SOAPAction = 'urn:SendRequest'

rq.soap.Header.content  = '<wsse:Security xmlns:wsse=...  >'
rq.soap.Body.attributes = `Id="${someRandomUUID}"`
rq.soap.Body.content    = '<MyRequest><id>1</id></MyRequest>'
		
const {method, headers, body} = rq.build ().gzip ().http

// body ==
// `<?xml version="1.0" encoding="utf-8"?>
// <soap:Envelope xmlns:soap="...">
//   <soap:Header><wsse:Security xmlns:wsse=...  ></soap:Header>
//   <soap:Body Id="${someRandomUUID}"><MyRequest><id>1</id></MyRequest></soap:Body>
// </soap:Envelope>`

const rq = http.request (endpointURL, {method, headers})
rq.write (body)
```

# Constructor
```js
new SOAPHTTP (version) // either '1.1' or '1.2'
```
Inter alia, sets the `http.headers ['Content-type']` according to the version in use.

# Members
|Name|Type|Description|
|-|-|-|
|charset|String|`utf-8` by default, to be inserted both in `Content-Type` HTTP header and the XML prolog|
|soap|Object|`{Header, Body}`, both consisting of `{attributes: '', content: ''}`. These strings are to be set to construct the message|
|http|Object|`{method: 'POST', headers, body}`: as to be passed to [the standard http agent](https://nodejs.org/docs/latest/api/http.html#httprequesturl-options-callback) + the `body` to send|

# Methods
## `build`
```js
const {http: {method, headers, body}} = rq.build ()
```
Assembles the `http.body` and appends the `charset` to `http.headers ['Content-Type']`. 

The `charset` may be altered, but `http.body` is still a native `String` and it's the user responsibility to convert it properly.

## `gzip`
```js
const {http: {method, headers, body}} = rq.gzip (options)
```
Compresses the `http.body` replacing it with the resulting `Buffer` and sets `http.headers ['Content-Encoding']` and `http.headers ['Content-Length']`.