# Serializers

Classes that can be used to convert the DOM document into a specific output format. They implement the magic method `__toString()`.

The general usage syntax is:

```php
echo new \FluentDOM\Serializer\Json\JsonML($node);
```

## Json Serializers

These serializer classes implement JsonSerializeable. They can be used with `json_encode()`.

```php
echo json_encode(new \FluentDOM\Serializer\Json\JsonML($node), JSON_PRETTY_PRINT);
```

### Supported Formats

_(FluentDOM >= 5.1)_

 * [BadgerFish](http://badgerfish.ning.com/)
 * [JsonML](http://www.jsonml.org/)
 * [RabbitFish](http://www.bramstein.com/projects/xsltjson/)
 * [Rayfish](http://www.bramstein.com/projects/xsltjson/)
