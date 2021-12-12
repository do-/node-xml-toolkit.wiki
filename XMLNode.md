XMLNode is the [SAXEvent](SAXEvent) descendant connected to [XMLReader](XMLReader) internals.

This is **not** an attempt to implement the [W3C specification](https://www.w3.org/TR/WD-DOM/level-one-core.html#ID-1950641247) directly. XMLNode instances may or may not be parts of more complex structures similar to DOM Document.

Application code must not construct instances of this class directly. XMLReader (and, thus, [SAXEventEmitter](SAXEventEmitter)) produces XMLNodes instead of raw [SAXEvent](SAXEvent)s.

# Members
|Name|Type|Description|
|-|-|-|
|parent|XMLNode|Element node parent to this one, `null` for root element|
|level|int|`0` for root element, `parent.level + 1` otherwise|
|children|null or [XMLNode]|Array of XMLNodes, for which this one is the `parent`|

# Computed Properties
|Name|Type|Description|
|-|-|-|
|namespacesMap|[NamespacesMap](NamespacesMap)|Set of [namespace declarations](https://www.w3.org/TR/xml-names/#dt-NSDecl) for this node|
|localName|string|XMLNode.getLocalName (this.name)|
|namespaceURI|string|URI of the namespace of this node, or `null`|
|<td colspan=2>Inherited from SAXEvent:
|type|SAXEvent.TYPES.*|Getter for the event type|
|name|string|For `StartElement` and `EndElement`, the raw element name (maybe with namespace prefix)|
|attributes|Map|Lazy getter for the Map of attributes|
|text|string|`src.slice (9, -3)` iif the first character is `<` (for `CDATA` it's the body text), `src` otherwise|
|isSelfEnclosed|Boolean|`true` iif the penultimate character is `/`|

# Global functions
|Name, parameters|Type|Description|
|-|-|-|
|XMLNode.getLocalName (name)|string|Part of `name` after `:`, or the whole `name` unless it contains `:`.|
