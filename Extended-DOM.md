FluentDOM provides extended versions the most DOM node classes.

 * [[FluentDOM\DOM\Attribute|Attribute]] extends `DOMAttribute`
 * [[FluentDOM\DOM\CdataSection|CdataSection]] extends `DOMCdataSection`
 * [[FluentDOM\DOM\Comment|Comment]] extends `DOMComment`
 * [[FluentDOM\DOM\Document|Document]] extends `DOMDocument`
 * [[FluentDOM\DOM\DocumentFragment|DocumentFragment]] extends `DOMDocumentFragment`
 * [[FluentDOM\DOM\EntityReference|EntityReference]] extends `DOMEntityReference`
 * [[FluentDOM\DOM\Element|Element]] extends `DOMElement`
 * [[FluentDOM\DOM\Implementation|Implementation]] extends `DOMImplementation`
 * [[FluentDOM\DOM\ProcessingInstruction|ProcessingInstruction]] extends `DOMProcessingInstruction`
 * [[FluentDOM\DOM\Text|Text]] extends `DOMText`

### Functor

Nodes can be called as functions. This will evaluate an Xpath expression in the context of the node.
The following two statements are equal:

```php
$xpath = new FluentDOM\DOM\Xpath($node->ownerDocument);
$result = $xpath->evaluate($expression, $node);

$result = $node($expression);
```
 
### String Cast

Except for the FluentDOM\DOM\Document casting a node into a string will return the nodes text content.
The document will return an XML string.

### DOM Living Standard

FluentDOM implements parts of [DOM Living Standard](https://dom.spec.whatwg.org/#node-tree). The following interfaces 
are implemented:

* NonElementParentNode
* ParentNode
* NonDocumentTypeChildNode
* ChildNode



