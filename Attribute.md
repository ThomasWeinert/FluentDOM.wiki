# FluentDOM\Attribute

`FluentDOM\Attribute` extends [DOMAttr](http://www.php.net/manual/en/class.domattr.php) and allows it to be cast to a string.

```php
$document = new FluentDOM\Document();
$document->loadXml('<xml attr="Hello World!"/>');
echo $document->documentElement->getAttributeNode('attr');
```

Output:

```
Hello World!
```