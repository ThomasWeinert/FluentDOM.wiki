Optionally you can use CSS selectors with `FluentDOM\Query` and the extended DOM (_FluentDOM >= 5.3 only_).

FluentDOM _<= 5.2_ can use [Carica/PhpCss](https://github.com/ThomasWeinert/PhpCss) or [Symfony/CssSelector](https://github.com/symfony/CssSelector). With version _5.3_ an interface and connector packages were added. The connectors use a library to parse the CSS selector and convert it into an Xpath expression.

Connector packages:

  * [FluentDOM/Selectors-PHPCss](https://github.com/FluentDOM/Selectors-PHPCss)
  * [FluentDOM/Selectors-Symfony](https://github.com/FluentDOM/Selectors-Symfony)

## FluentDOM::QueryCss()

This static function of the `FluentDOM` class returns an instance of `FluentDOM\Query`. It allows to use CSS selectors as arguments that are expected to be an selector string.

### Example:

```php
$result = \FluentDOM::QueryCss($html, 'text/html')
  ->find('p')
  ->find('span')
  ->filter('.mark')
  ->addClass('red');
```

## Selectors API (_>= 5.3_)

`FluentDOM\Document`, `FluentDOM\Element`, `FluentDOM\DocumentFragment` support the [Selectors API Level 1](http://www.w3.org/TR/selectors-api/). You can use `querySelector()` and `querySelectorAll()`.

```php
$document = new FluentDOM\Document();
$document->loadHTML($html);

foreach ($document->querySelectorAll('li') as $li) {
  var_dump((string)$li);
}

var_dump(
  $document->querySelector('ul li:nth-child(2)')->textContent
);
```



 

 