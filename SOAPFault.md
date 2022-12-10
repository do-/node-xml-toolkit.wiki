A lightweight object to represent SOAP faults in a version agnostic manner.

```js
const {SOAP11, SOAPFault} = require ('xml-toolkit')
const soap = new SOAP11 ('our.wsdl'), header = '<SecureToken/>'

function SomeSOAPServiceImpl (rq) {

  try {
 
    const rp = handleRequest (rq)

    return SOAP11.message (rp, header)

  }
  catch (xxx) {

//  const fault = new SOAPFault (xxx) // too easy
  
    const fault = new SOAPFault (xxx.message, {
      actor:  'Client',
      detail: '<id>1</id>',
    })

    return SOAP11.message (fault, header)

  }

}
```

# Constructor

In simplest form, SOAPFault can be constructed with just a `faultString` value:

```js
  const fault = new SOAPFault ('Internal Server Error')
```

This is exactly the same as passing an object with a property named `message`:

```js
  const fault = new SOAPFault ({message: 'Internal Server Error'})
```

which may happen to be a standard Error instance:

```js
  catch (x) {
    const fault = new SOAPFault (x)    
  }
```

That object can have some additional properties:

```js
  catch (x) {
    x.actor = 'Client'
    const fault1 = new SOAPFault (x)    
  }

  const fault2 = new SOAPFault ({
    message: "It's totally your fault",
    x.actor = 'Client'
  })    
```

Finally, a two-argument form is available, where the message text is mentioned first, followed by a bag of other options:

```js
  const fault = new SOAPFault ("It's totally your fault", {
    x.actor = 'Client'
  })    
```
## Options

| name   | SOAP 1.1 | SOAP 1.2 | Notes |
| ------ | -------- | -------- | ----- |
| `message` | `faultstring` | `Reason / Text` | mandatory |
| `code` | `faultcode` | `Code / Value` | |
| `actor` | `faultactor` | `Role` | `Server` by default; attached to SOAP namespace|
| `role` | `faultactor` | `Role` | alias for `actor`|
| `detail` | `detail` | `Detail` | injected as is, so must be a well formed XML fragment|


