# FluentDOM\Query

`FluentDOM\Query` is a node list for element and text nodes. It is an implementation of jQuery APIs for traversing and manipulation of XML DOMs. `FluentDOM\Query` extends from [[FluentDOM\Nodes|Nodes]].

## Basic Usage

`FluentDOM\Query` can be created using the `FluentDOM()` function, the `FluentDOM` factory class functions or by creating a `FluentDOM\Query` object.

```php
$fd = FluentDOM('<greeting>Hello World</greeting>');
echo $fd->find('//greeting')->text();
```
## Traversing

* [[->add()|Query-Add]]
* [[->addBack()|Query-AddBack]]
* [[->children()|Query-Children]]
* [[->closest()|Query-Closest]]
* [[->contents()|Query-Contents]]
* [[->each()|Nodes-Each]] (inherited)
* [[->end()|Nodes-End]] (inherited)
* [[->eq()|Query-Eq]]
* [[->filter()|Query-Filter]]
* [[->find()|Nodes-Find]] (inherited)
* [[->first()|Query-First]]
* [[->get()|Query-Get]]
* [[->has()|Query-Has]]
* [[->is()|Query-Is]]
* [[->last()|Query-Last]]
* [[->map()|Query-Map]]
* [[->next()|Query-Next]]
* [[->nextAll()|Query-NextAll]]
* [[->nextUntil()|Query-NextUntil]]
* [[->not()|Query-Not]]
* [[->parent()|Query-Parent]]
* [[->parents()|Query-Parents]]
* [[->parentsUntil()|Query-ParentsUntil]]
* [[->prev()|Query-Prev]]
* [[->prevAll()|Query-PrevAll]]
* [[->prevUntil()|Query-PrevUntil]]
* [[->reverse()|Query-Reverse]]
* [[->siblings()|Query-Siblings]]
* [[->slice()|Query-Slice]]

## Manipulation

* [[->after()|Query-After]]
* [[->append()|Query-Append]]
* [[->appendTo()|Query-AppendTo]]
* [[->before()|Query-Before]]
* [[->clone()|Query-Clone]]
* [[->empty()|Query-Empty]]
* [[->html()|Query-Html]]
* [[->insertAfter()|Query-InsertAfter]]
* [[->insertBefore()|Query-InsertBefore]]
* [[->outerHtml()|Query-OuterHtml]]
* [[->outerXml()|Query-OuterXml]]
* [[->prepend()|Query-Prepend]]
* [[->prependTo()|Query-PrependTo]]
* [[->remove()|Query-Remove]]
* [[->replaceAll()|Query-ReplaceAll]]
* [[->replaceWith()|Query-ReplaceWith]]
* [[->text()|Query-Text]]
* [[->wrap()|Query-Wrap]]
* [[->wrapAll()|Query-WrapAll]]
* [[->wrapInner()|Query-WrapInner]]
* [[->xml()|Query-Xml]]

### Manipulation - Attributes

* [[->attr()|Query-Attr]]
* [[->hasAttr()|Query-HasAttr]]
* [[->removeAttr()|Query-RemoveAttr]]

### Manipulation - Data Attributes

* [[->data()|Query-Data]]
* [[->hasData()|Query-HasData]]
* [[->removeData()|Query-RemoveData]]

### Manipulation - Css

* [[->addClass()|Query-AddClass]]
* [[->css()|Query-Css]]
* [[->hasClass()|Query-HasClass]]
* [[->removeClass()|Query-RemoveClass]]
* [[->toggleClass()|Query-ToggleClass]]