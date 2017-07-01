# FluentDOM\XMLReader

`FluentDOM\XMLReader` extends [XMLReader](http://php.net/manual/en/book.xmlreader.php) with some namespace support. 

## FluentDOM\XMLReader::read()
```php
public function read(string $name = NULL, string $namespaceUri = NULL)
```
`FluentDOM\XMLReader::read()` now allows you to provide a tag name and a namespace URI.

## FluentDOM\XMLReader::next()
```php
public function next(string $name = NULL, string $namespaceUri = NULL)
```
FluentDOM\XMLReader::next() had the `$name` parameter, already. It got namespace URI added.

## FluentDOM\XMLReader::registerNamespace()
```php
public function registerNamespace(string $prefix, string $namespace)
```

This method registers a namespace on the `XMLReader` itself. This allows other methods to resolve prefixes in tag name arguments. The namespaces are propagated to `FluentDOM\Document` instances created by `expand()`.

## Example

The improvements may not look like much, but they considerably reduce the source needed for an implementation.

```php
$reader = new FluentDOM\XMLReader();
$reader->open($file);
$reader->registerNamespace('s', 'http://www.sitemaps.org/schemas/sitemap/0.9');
$reader->registerNamespace('v', 'http://www.google.com/schemas/sitemap-video/1.1');

if ($reader->read('s:url')) {
  do {
    $url = $reader->expand();
    var_dump(
      [
        $url('string(v:video/v:title)'),
        $url('string(s:loc)')
      ]
    );
  } while ($reader->next('s:url'));
}
```