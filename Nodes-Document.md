# FluentDOM\Nodes::$document

The `FluentDOM\Nodes::$document` property provides access to the associated 
`DOMDocument`. By default this will be a `FluentDOM\DOM\Document` instance, but it 
depends on how you created the `FluentDOM\Nodes` instance.

```php
$fd = new FluentDOM\Nodes();
$fd->document->appendChild(
  $fd->document->createElement('example')
);
echo $fd;
```

Output:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<example/>
```