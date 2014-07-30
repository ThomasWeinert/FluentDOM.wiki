# FluentDOM\Query::is()

```
FluentDOM\Query is(string $selector);
```

Checks the current selection against an expression and returns true, if at least one element of the selection fits the given expression.

## Usage 

```php
$html = <<<HTML
<html>
  <head>
    <title>Examples: FluentDOM\Query::is()</title>
  </head>
  <body>
    <form><input type="checkbox" /></form>
    <div> </div>
  </body>
</html>
HTML;

$dom = FluentDOM($html, 'text/html');
var_dump(
  $dom
    ->find('//input[@type = "checkbox"]')
    ->parent()
    ->is('name() = "form"')
);
```

### Output

```
bool(true)
```

