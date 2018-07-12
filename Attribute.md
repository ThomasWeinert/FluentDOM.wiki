# FluentDOM\DOM\Attribute

`FluentDOM\DOM\Attribute` extends [DOMAttr](http://www.php.net/manual/en/class.domattr.php) and allows it to be cast to a string.

```php
$document = new FluentDOM\DOM\Document();
$document->loadXml('<xml attr="Hello World!"/>');
echo $document->documentElement->getAttributeNode('attr');
```

Output:

```
Hello World!
```