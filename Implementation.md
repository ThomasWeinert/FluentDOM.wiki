# FluentDOM\DOM\Implementation

`FluentDOM\DOM\Implementation` extends [DOMImplementation](http://www.php.net/manual/en/class.domimplementation.php).

```php
$implementation = new FluentDOM\DOM\Implementation();
$document = $implementation->createDocument(
  NULL,
  'html',
  $implementation->createDocumentType(
    'html',
    '-//W3C//DTD XHTML 1.0 Strict//EN',
    'http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd'
  )
);
echo $document;
```

Output:

```XML
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">.
<html xmlns="http://www.w3.org/1999/xhtml"></html>        
```