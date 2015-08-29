```php
// scalar
echo AIIXForm::control('option1');
echo AIIXForm::label('option1');
```
```html
<input id="option1" name="option1" type="checkbox"/>
<label for="option1">option1</label>
```
```php 
// array
$object_id = 123;
echo AIIXForm::control(array('option1', $object_id));
echo AIIXForm::label(array('option1', $object_id));
```
```html
<input id="option1_123" name="option1[123]" type="checkbox"/>
<label for="option1_123">option1</label>
```

### Filtering ###

```ini
[option1]
-control = checkbox
-filter  = FILTER_VALIDATE_INT
```
```php
$val1 = AIIXForm::filtered('option1');
echo AIIXForm::control('option1');
echo AIIXForm::label('option1');
```
```
$val1: 'on';
```
```html
<input id="option1" name="option1" checked="checked" type="checkbox"/>
<label for="option1">option1</label>
```
```ini
[option2.0]
-control = checkbox
-filter  = FILTER_VALIDATE_INT
```
```php
$object_id = 123;

$val2_0 = AIIXForm::filtered('option2.0');
echo AIIXForm::control(array('option2.0', $object_id));
echo AIIXForm::label(array('option2.0', $object_id));
```
```
$val2_0: false; // ERROR
```
```html
<input id="option2.0_123" name="option2.0[123]" type="checkbox"/>
<label for="option2.0_123">option2.0</label>
```
```ini
[option2.1]
-control = checkbox
-filter[FILTER_VALIDATE_INT] = FILTER_REQUIRE_ARRAY ; notice this 
```
```php
$val2_1 = AIIXForm::filtered('option2.1');
echo AIIXForm::control(array('option2.1', $object_id));
echo AIIXForm::label(array('option2.1', $object_id));
```
```
$val2_1: array (
  123 => false, // CORRECT
);
```
```html
<input id="option2.1_123" name="option2.1[123]" type="checkbox"/>
<label for="option2.1_123">option2.1</label>
```
