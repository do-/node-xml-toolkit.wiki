`MoxyLikeJsonEncoder` is an [XMLNode](XMLNode) to JSON compatible Object transformer acting in a manner similar to [MOXy](https://www.eclipse.org/eclipselink/#moxy).

This is a function that, given a bag of options, returns a function to use as [XMLReader](XMLReader)'s `map` option.

````js
	const sax = new XMLReader ({
		stripSpace: true,
		collect: e => true,
		find: e => true
			&& e.localName === 'MessagePrimaryContent'
			&& e.type  === SAXEvent.TYPES.END_ELEMENT
		,
		map: MoxyLikeJsonEncoder ({})
	})
```