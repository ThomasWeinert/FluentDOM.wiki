## FluentDOM\Nodes::$onPrepareSelector

The `FluentDOM\Nodes::$onPrepareSelector` allows to define a function that is called whenever
a selector is used. This allows to replace the default Xpath expressions with others - like CSS selectors. The function needs to convert the selector to an Xpath expression.

The `FluentDOM::QueryCss()` method uses this property to attach [Carica PhpCss](https://github.com/ThomasWeinert/PhpCss) or [Symfony Css-Selector](https://github.com/symfony/CssSelector) to
a `FluentDOM\Query` instance.