# FluentDOM\DOM\Element::appendXml()

```
void appendXml(string $xmlFragment)
```

Appends an XML fragment to the XML element node.

## Usage

```php
$document = new FluentDOM\DOM\Document();
$document->appendChild($document->createElement('div'));
$document->documentElement->appendXml(
  'Hello <b>World</b>!'
);

echo $document->saveXML();
```

### Output

```xml
<?xml version="1.0" encoding="UTF-8"?>
<div>Hello <b>World</b>!</div>
```