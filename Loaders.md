# Loaders

Loaders are used to import data sources into DOM documents. They implement the [[Loadable]] interface. [[FluentDOM\Nodes::load()|Nodes-Load]] uses the loaders to provide support for different formats.

FluentDOM 5.2 includes a [[plugin registration|Loader-Plugins]] for additional loaders. 

## Standard Loaders:

### XML

_(FluentDOM 5.0)_

Types: `xml`, `text/xml`, `application/xml`

### HTML

_(FluentDOM 5.0)_

Types: `html`, `text/html`

### JSON

_(FluentDOM 5.0)_

Types: `json`, `text/json`

Converts Json into a XML optimized for Xpath named [[JsonDOM|Formats-JsonDOM]]. Data that can not be mapped is stored in a separate namespace.

## Json Formats

This are loaders for specific Json formats. The formats are used to map XML to Json.

### JsonML 

_(FluentDOM 5.1)_

Types: `jsonml`, `application/jsonml`, `application/jsonml+json`

http://www.jsonml.org/

### BadgerFish

_(FluentDOM 5.1)_

Types: `badgerfish`, `application/badgerfish`, `application/badgerfish+json`

http://badgerfish.ning.com/

### Rayfish

_(FluentDOM 5.1)_

Types: `rayfish`, `application/rayfish`, `application/rayfish+json`

http://www.bramstein.com/projects/xsltjson/

## PHP Objects

Loaders for specific PHP classes

### SimpleXML

_(FluentDOM 5.1)_

Types: `php/simplexml`

Basically a wrapper for `dom_import_simplexml()`.

### PDO

_(FluentDOM 5.1)_

Types: `php/pdo`

Converts the result in a \PDOStatement. 

## Text

### CSV

_(FluentDOM 5.2)_

Types: `text/csv`

Converts CSV from different sources into JsonDOM XML. 

