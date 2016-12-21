# SimpleXML Migration

If you worked with SimpleXML before the following examples should help you to understand FluentDOM. Like SimpleXML, FluentDOM uses PHP language features and interfaces to provide an easier and more compact syntax. Unlike SimpleXML, FluentDOM tries not to hide DOM, but to extend it. PHP itself implements DOM Level 2, FluentDOM adds DOM Level 3 methods.

The complete source of the following examples can be found in the repository: [/examples/SimpleXML Migration](https://github.com/FluentDOM/FluentDOM/tree/master/examples/SimpleXML%20Migration).

## Load

`FluentDOM::load()` returns an extended DOM document.

### SimpleXML load xml from string
```php
$element = simplexml_load_string($string);
echo $element->saveXML();
```
### SimpleXML load xml from file
```php
$element = simplexml_load_file($file);
echo $element->saveXML();
```
### FluentDOM load xml from string
```php
$document = FluentDOM::load($string);
echo $document->saveXML();
```
### FluentDOM load xml from file
```php
$document = FluentDOM::load($file, 'xml', [FluentDOM\Loader\Options::IS_FILE => TRUE]);
echo $document->saveXML();
```
### FluentDOM load html from string
```php
$document = FluentDOM::load('<div/>', 'html');
echo $document->saveHTML();
```
### FluentDOM load json from string
```php
$document = FluentDOM::load('{"foo": "bar"}', 'json');
echo $document->saveXML();
```

## Elements

In SimpleXML you can use object property syntax to access the tag structure.
The property can be cast to string to fetch the direct text children content.
```php
$element = simplexml_load_string($xml);
echo $element->channel->title, "\n";
```

FluentDOM uses Xpath to accomplish that. Nodes can be used like functions to
execute an Xpath expression in the context of the node. Xpath has a string cast
built in.
```php
$document = FluentDOM::load($xml);
echo $document('string(/rss/channel/title)'), "\n";
```

### Property of a non-object

A problem with the object syntax is that it can result in error
messages if an expected node structure does not exists.
```php
$element = simplexml_load_string('<foo/>');
var_dump($element->some->other->element);
// PHP Notice:  Trying to get property of non-object in
```

Using Xpath avoids the problem. If the location path returns
and empty list, the result of the string cast will be an
empty string.
```php
$document = FluentDOM::load('<foo/>');
var_dump($document('string(/root/some/other/element)'));
// string(0) ""
```

You can use Xpath to validate if a node exists of course.
```php
$document = FluentDOM::load('<foo/>');
var_dump($document('count(/root/some/other/element) > 0'));
// bool(false)
```

## Traversing

SimpleXML implements Traversable and __toString().
This allows to iterate nodes with foreach() and allow them
to be cast into strings.
```php
$element = simplexml_load_string($xml);
foreach ($element->channel->item as $item) {
  echo $item->title, "\n";
}
```

FluentDOM depends heavily on XPath. If your
Xpath expression is a location path it will return a node list,
but using xpath functions, you can return strings, number or booleans.
```php
$document = FluentDOM::load($xml);
foreach ($document('/rss/channel/item') as $item) {
  echo $item('string(title)'), "\n";
}
```

The nodes it self implement __toString(), so they can be cast into a string.
```php
$document = FluentDOM::load($xml);
foreach ($document('/rss/channel/item/title') as $title) {
  echo $title, "\n";
}
```

## Attributes

SimpleXML allows to use Array Syntax to access the attribute of an element node.
```php
$element = simplexml_load_string($xml);
echo $element['attribute'], "\n";
```

If you use a qualified name FluentDOM does also, ...
```php
$element = FluentDOM::load($xml)->documentElement;
echo $element['attribute'], "\n";
```
... but if it is an integer it will access the child nodes.
```php
$element = FluentDOM::load($xml)->documentElement[1];
echo $element->localName, "\n";
```