# FluentDOM\Comment

`FluentDOM\Comment` extends [DOMComment](http://www.php.net/manual/en/class.domcomment.php) and allows it to be cast to a string.

```php
$dom = new FluentDOM\Document();
$dom->loadXml('<xml><!--Hello World!--></xml>');
echo $dom->documentElement->firstChild;
```

Output:

```
Hello World!
```