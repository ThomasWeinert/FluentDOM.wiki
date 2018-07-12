# FluentDOM\Comment

`FluentDOM\Comment` extends [DOMComment](http://www.php.net/manual/en/class.domcomment.php) and allows it to be cast to a string.

```php
$document = new FluentDOM\Document();
$document->loadXml('<xml><!--Hello World!--></xml>');
echo $document->documentElement->firstChild;
```

Output:

```
Hello World!
```