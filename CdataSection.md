# FluentDOM\CdataSection

`FluentDOM\CdataSection` extends [DOMCdataSection](http://www.php.net/manual/en/class.domcdatasection.php) and allows it to be cast to a string.

```php
$document = new FluentDOM\Document();
$document->loadXml('<xml><![CDATA[Hello World!]]></xml>');
echo $document->documentElement->firstChild;
```

Output:

```
Hello World!
```