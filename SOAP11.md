`SOAP11` is a tool for composing SOAP 1.1 HTTP requests from plain data objects according to a given WSDL.

This is not a complete WS client as it hasn't ability to actually send messages and receive responses: those tasks are left to the [satandard](https://nodejs.org/docs/latest/api/http.html#httprequesturl-options-callback) HTTP agent or any of its alternatives.

What `SOAP11` do exactly is:
* composing the SOAP XML text (basically serializing data objects with [[XMLMarshaller]] according to the XML Schema)
* setting the HTTP headers, including the one named `SOAPAction`.