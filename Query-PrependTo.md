# FluentDOM\Query::prependTo()

```
FluentDOM\Query prependTo(string|array|\DOMNode|\DOMNodeList|Query $selector);
```

Prepend all of the matched elements to another, specified, set of elements. Returns all of the inserted elements.

## Usage

```php
$html = <<<HTML
<html>
  <head>
    <title>Examples: FluentDOM\Query::prependTo()</title>
  </head>
  <body>
    <div id="foo">Yellow! </div>
    <span>He thought </span>
  </body>
</html>
HTML;

echo FluentDOM($html)
  ->find('//span')
  ->prependTo('//div[@id = "foo"]');
```

### Output

```xml
<?xml version="1.0"?>
<html>
  <head>
    <title>Examples: FluentDOM\Query::prependTo()</title>
  </head>
  <body>
    <div id="foo"><span>He thought </span>Yellow! </div>
    
  </body>
</html>
```