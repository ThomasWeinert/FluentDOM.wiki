The `FluentDOM\Query::$document` property provides access to the associated `DOMDocument`. By default this will be a `FluentDOM\Document` instance, but it depends on how you created the `FluentDOM\Query` instance.

```php
$fd = new FluentDOM\Query();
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