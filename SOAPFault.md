A lightweight object to represent SOAP faults in a version agnostic manner.

```js
const {SOAP11, SOAPFault} = require ('xml-toolkit')

try {
// do something
}
catch (xxx) {

//const fault = new SOAPFault (xxx) // too easy
  
  const fault = new SOAPFault (xxx.message, {
    actor:  'Client',
    detail: '<id>1</id>',
  })

  const response = SOAP11.message (fault)

  sendOutSomehow (response)

}

```

# Constructor