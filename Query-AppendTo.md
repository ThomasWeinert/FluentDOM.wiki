# FluentDOM\Query::appendTo()

```
FluentDOM\Query appendTo(string|array|\DOMNode|\DOMNodeList|Query $selector);
```

Append all of the matched elements to another, specified, set of elements. Returns all of the inserted elements.

## Usage

```php
$html = <<<HTML
<html>
  <head>
    <title>Examples: FluentDOM\Query::appendTo()</title>
  </head>
  <body>
    <span>I have nothing more to say... </span>
    <div id="foo">FOO! </div>
  </body>
</html>
HTML;

echo FluentDOM($html)
  ->find('//span')
  ->appendTo('//div[@id = "foo"]');
```

### Output

```xml
<?xml version="1.0"?>
<html>
  <head>
    <title>Examples: FluentDOM\Query::appendTo()</title>
  </head>
  <body>
    
    <div id="foo">FOO! <span>I have nothing more to say... </span></div>
  </body>
</html>
```