# FluentDOM\Element::appendXml()

```
void appendXml(string $xmlFragment)
```

Appends an XML fragment to the XML element node.

## Usage

```php
$dom = new FluentDOM\Document();
$dom->appendChild($dom->createElement('div'));
$dom->documentElement->appendXml(
  'Hello <b>World</b>!'
);

echo $dom->saveXML();
```

### Output

```xml
<?xml version="1.0" encoding="UTF-8"?>
<div>Hello <b>World</b>!</div>
```