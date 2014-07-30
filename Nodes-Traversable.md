# FluentDOM\Nodes Traversable

`FluentDOM\Nodes` implements the [Traversable](http://www.php.net/Traversable) interface. More specific it implements [IteratorAggregate](http://www.php.net/IteratorAggregate). 

The returned iterator is an recursive iterator. You can iterate the found nodes and their children. 

# Usage

```php
$xml = <<<XML
<html>
<body>
  <p>Hello</p>
  <p>cruel</p>
  <p>World</p>
</body>
</html>
XML;

foreach (FluentDOM($xml)->find('//p') as $key => $value) {
  echo $key, ': ', $value, "\n";
}
```

### Output

```
0: Hello
1: cruel
2: World
```