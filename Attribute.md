# FluentDOM\Attribute

`FluentDOM\Attribute` extends [DOMAttr](http://www.php.net/manual/en/class.domattr.php) and allows it to be cast to a string.

```php
$dom = new FluentDOM\Document();
$dom->loadXml('<xml attr="Hello World!"/>');
echo $dom->documentElement->getAttributeNode('attr');
```

Output:

```
Hello World!
```