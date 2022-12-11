# Input

You have:
* a WSDL file `our.wsdl` stored in a local filesystem with all dependencies;
* a function named `calculateResponse (rq)` that calculates a response for any given [HTTP request](https://nodejs.org/docs/latest/api/http.html#class-httpclientrequest):
  * normally, the output is a single property object `{MyMethodResponse: {...}}`, where `MyMethodResponse` is a local name of the element representing the corresponding message type;
  * otherwise, an `Error` is thrown. 

# Problem

Send the [HTTP response](https://nodejs.org/docs/latest/api/http.html#class-httpserverresponse) representing the obtained result as a SOAP message.