`FluentDOM\Nodes` is an extended node list for element and text nodes. It allows traversing
a XML Document and fetching data from it. It is the superclass for [[FluentDOM\Query|Query]].

It implements the loading, chaining and namespace features. 
 
## Properties
 
* [[->contentType|Nodes-ContentType]]
* [[->document|Nodes-Document]] 
* [[->length|Nodes-Length]]
* [[->onPrepareSelector|Nodes-onPrepareSelector]]
* [[->xpath|Nodes-Xpath]] 

## Interfaces

* [[Countable|Nodes-Countable]]
* [[ArrayAccess|Nodes-ArrayAccess]]
* [[Traversable|Nodes-Traversable]]

## Traversing

* [[->each()|Nodes-Each]]
* [[->end()|Nodes-End]]
* [[->find()|Nodes-Find]]
* [[->index()|Nodes-Index]]
* [[->item()|Nodes-Item]]
* [[->unique()|Nodes-Unique]]

## Others

* [[->load()|Nodes-Load]]
* [[->loaders()|Nodes-Loaders]]
* [[->push()|Nodes-Push]]
* [[->registerNamespace()|Nodes-RegisterNamespace]]
* [[->spawn()|Nodes-Spawn]]
* [[->toArray()|Nodes-ToArray]]
* [[->formatOutput()|Nodes-FormatOutput]]