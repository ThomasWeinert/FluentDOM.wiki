# FluentDOM\Nodes ArrayAccess

`FluentDOM\Nodes` implements the [ArrayAccess](http://www.php.net/ArraAccess) interface. You can access the found nodes using array syntax. 

## Usage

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

$dom = FluentDOM($xml)->find('//p');
echo $dom[0], ' ', $dom[2];
```

### Output

```
Hello World
```