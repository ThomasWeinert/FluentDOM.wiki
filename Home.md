## FluentDOM

FluentDOM is a small library that encapsulates PHPs DOM API. Up to version 4.x it was mostly an implementation of the jQuery Traversing and Manipulation APIs. Version 5 is an reimplementation. This interface is still here and implemented in the [[FluentDOM\Query|Query]] class. 

But it now provides several classes that extend the PHP DOM classes. They provide shortcuts, syntax sugar and some workarounds for bugs.

The original idea for the project was born in a workshop of Tobias Schlitt (http://schlitt.info) about
the PHP XML extensions at the IPC Spring in Berlin. He used this idea to show
XPath samples in the session. Since then he contributed several ideas and hints.
The basic loader concept was his idea, too.

## Static Class: FluentDOM

The [[FluentDOM]] class provides static functions that are entry points into the library.

## Node Lists

This two classes are list classes for element and text nodes.

 * [[Nodes]] - basic traversing, chaining and loading
 * [[Query]] - jQuery API

## DOM Child Classes

 * [[Attribute]] - extends DOMAttribute
 * [[CdataSection]] - extends DOMCdataSection
 * [[Comment]] - extends DOMComment
 * [[Document]] - extends DOMDocument
 * [[DocumentFragment]] - extends DOMDocumentFragment
 * [[EntityReference]] - extends DOMEntityReference
 * [[Element]] - extends DOMElement
 * [[ProcessingInstruction]] - extends DOMProcessingInstruction
 * [[Text]] - extends DOMText
 * [[Xpath]] - extends DOMXpath

### DOM Living Standard

FluentDOM (_5.2_) implements parts of [DOM Living Standard](https://dom.spec.whatwg.org/#node-tree).

* NonElementParentNode
* ParentNode
* NonDocumentTypeChildNode
* ChildNode

## XMLReader/XMLWriter

FluentDOM (_6.1_) extends the [[XMLReader]] and [[XMLWriter]] classes to provide improved namespace handling.

## Interfaces and Traits

 * [[Appendable|Appendable]] - Append an object to an XML element node
 * [[XmlSerializable|XmlSerializable]] - serialize an object into an XML fragment
 * [[Loadable]] - Loaders for `FluentDOM\Nodes` and `FluentDOM\Query`



