# FluentDOM\Text

`FluentDOM\Text` extends `DOMText` and allows it to be cast to a string.

```php
$dom = new FluentDOM\Document();
$dom->loadXml('<text>Hello World!</text>');
echo $dom->documentElement->firstChild;
```

Output:

```
Hello World!
```