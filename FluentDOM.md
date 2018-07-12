# FluentDOM

Up to version 5.1 this class is a set of static function to access the library. This changes with 5.2, it now contains the loader plugin registration too.

## FluentDOM::Query()

Returns a new [[FluentDOM\Query|Query]] instance. This is a jQuery like implementation of a node list for traversing and manipulation. 

## FluentDOM::QueryCss()

Returns a new [[FluentDOM\Query|Query]] instance with a callback that allows to use CSS selectors.

## FluentDOM::create() _(5.1)_

Returns a functor ([[FluentDOM\Nodes\Creator|Creator]] that allows to create XML documents using nested functions.

## FluentDOM::load() _(5.2)_

Returns a [[FluentDOM\DOM\Document|Document]] instance using the registered loaders. This is an extended DOMDocument.

## FluentDOM::registerLoader() _(5.2)_

Registers a new loader usable by the other functions. It allows additional loaders provided by separate Composer packages.