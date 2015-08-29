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
[item]
-filter[FILTER_VALIDATE_INT] = FILTER_REQUIRE_ARRAY
```
```