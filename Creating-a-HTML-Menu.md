# Creating a HTML Menu

FluentDOM provides some shortcut functions to create nodes. The following examples shows how to use them to create HTML by creating a menu.

## Step 1: Create the base node

```php
$dom = new FluentDOM\Document();

// add the base menu node
$menu = $dom->appendChild(
  $dom->createElement('ul', ['class' => 'navigation'])
);

// step 2

// output the created ul element as html
echo $dom->documentElement->saveHtml();
```

### Output:

```html
<ul class="navigation"></ul>
```

## Step 2: Add menu items

```php
// add the first menu item
$menu
  ->appendElement('li')
  ->appendElement('a', 'Sample', ['href' => '/sample.php']);

// add the second menu item
$menu
  ->appendElement('li')
  ->appendElement('a', 'FluentDOM', ['href' => 'http://fluentdom.org']);
```

### Output

```html
<ul class="navigation">
<li><a href="/sample.php">Sample</a></li>
<li><a href="http://fluentdom.org">FluentDOM</a></li>
</ul>
```

 