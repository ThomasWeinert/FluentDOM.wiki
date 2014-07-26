# FluentDOM\Appendable

An interface that can be used to define a class as appendable to an Element node.

### Usage

````php
class Example implements \FluentDOM\Appendable {

  public function appendTo(\FluentDOM\Element $parent) {
    $parent->appendChild(
      $parent->ownerDocument->createTextNode('Hello World!')
    );
  }
}
$dom = new FluentDOM\Document();
$dom->appendChild($dom->createElement('xml'));
$dom->documentElement->append(new Example());
echo $dom->saveXml();
```

### Output

```xml
<?xml version="1.0" encoding="UTF-8"?>
<xml>Hello World!</xml>
```

See also:
[[FluentDOM\Element::append()|Element-Append]]
