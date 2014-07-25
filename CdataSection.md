# FluentDOM\CdataSection

`FluentDOM\CdataSection` extends [DOMCdataSection](http://www.php.net/manual/en/class.domcdatasection.php) and allows it to be cast to a string.

```php
$dom = new FluentDOM\Document();
$dom->loadXml('<xml><![CDATA[Hello World!]]></xml>');
echo $dom->documentElement->firstChild;
```

Output:

```
Hello World!
```