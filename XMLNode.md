XMLNode is the [SAXEvent](SAXEvent) descendant connected to [XMLReader](XMLReader) internals.

Application code must not construct instances of this class directly. XMLReader (and, thus, [SAXEventEmitter](SAXEventEmitter)) produces XMLNodes instead of raw [SAXEvent](SAXEvent)s.