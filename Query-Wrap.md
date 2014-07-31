# FluentDOM\Query::wrap()

```
FluentDOM\Query wrap(string|array|\DOMNode|\Traversable|callable $content);
```

Wrap each matched element with the specified content. If $content contains several elements the first one is used.

## Usage

```php
$html = <<<HTML
<html>
  <head>
    <title>Examples: FluentDOM\Query::wrap()</title>
  </head>
  <body>
    <p>Hello</p>
    <p>cruel</p>
    <p>World</p>
  </body>
</html>
HTML;

echo FluentDOM($html)
  ->find('//p')
  ->wrap('<div class="outer"><div class="inner"></div></div>');
```

### Output

```xml
<?xml version="1.0"?>
<html>
  <head>
    <title>Examples: FluentDOM\Query::wrap()</title>
  </head>
  <body>
    <div class="outer"><div class="inner"><p>Hello</p></div></div>
    <div class="outer"><div class="inner"><p>cruel</p></div></div>
    <div class="outer"><div class="inner"><p>World</p></div></div>
  </body>
</html>
```