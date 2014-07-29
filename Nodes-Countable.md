# FluentDOM\Nodes Countable

`FluentDOM\Nodes` implements the [Countable](http://www.php.net/Countable) interface.


```php
$fd = new FluentDOM\Nodes(
  '<items><item/><item/><item/></items>'
);
echo count($fd->find('//item'));
```

Output:

```
3
```

See also:
[[$length|Nodes-Length]]