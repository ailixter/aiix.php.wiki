## id & name ##
```ini
[elem]
```
```html
<input type="text" id="elem" name="elem"/>
```
------------------------------------------
```ini
[Not valid html's ident]
id = "count"
```
```html
<input type="text" id="count" name="count"/>
```
------------------------------------------
```ini
[elem]
name = "count"
```
```html
<input type="text" id="elem" name="count"/>
```
-------------------------------------------
```ini
[test1]

[test2]
-suffix = 'product/id'
```
```php
// get salar input
$attrs = AIIXForm::attrs('test1');
echo AIIXForm::input($attrs);

// get array input
$attrs_with_suffix = AIIXForm::attrs(array('test1', 'product', 'id'));
echo AIIXForm::input($attrs_with_suffix);
```
```html
<input id="test1" name="test1"/>
<input id="test1_product_id" name="test1[product][id]"/>
```
```
$attrs: array (
  '-suffix' => '',
  'id' => 'test1',
  'name' => 'test1',
  '-path' => 'test1',
);

$attrs_with_suffix: array (
  '-suffix' => 'product/id',
  'id' => 'test1',
  'name' => 'test1',
  '-path' => 'test1/product/id',
);
```

## value ##

```ini
[preset]
-control = text
value    = "Change me!"
```
```html
<input type="text" name="preset" value="Change me!"/>
```
```ini
[preset]
-control = textarea
value   = "Change me!"
```
```html
<textarea name="preset">Change me!</textarea>
```
```ini
[preset]
-control      = select
-options[One] = Apples
-options[Two] = Oranges
value        = Two; selects Oranges
```

