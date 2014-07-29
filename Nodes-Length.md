# FluentDOM\Nodes::$length

Returns the count of the nodes. 

```php
$fd = new FluentDOM\Nodes(
  '<items><item/><item/><item/></items>'
);
echo $fd->find('//item')->length;
```

Output:

```
3
```

See also:
[[Countable|Nodes-Countable]]