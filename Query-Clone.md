# FluentDOM\Query::clone()

```
FluentDOM\Query clone();
```

Clone matched DOM Elements and select the clones.

## Usage

```php
$html = <<<HTML
<html>
  <head>
    <title>Examples: FluentDOM\Query::children()</title>
  </head>
  <body>
    <span>I have nothing more to say... </span>
    <div id="foo">FOO! </div>
  </body>
</html>
HTML;

echo FluentDOM($html)
  ->find('//span')
  ->clone()
  ->appendTo('//div[@id = "foo"]');
```

### Output

```xml
<?xml version="1.0"?>
<html>
  <head>
    <title>Examples: FluentDOM\Query::children()</title>
  </head>
  <body>
    <span>I have nothing more to say... </span>
    <div id="foo">FOO! <span>I have nothing more to say... </span></div>
  </body>
</html>
```