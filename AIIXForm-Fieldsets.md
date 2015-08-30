```ini
[fieldset]
checks1     = a,b,c

[a]
value       = "a.value"
; -testval  = "post{a}"

[c]
value       = "post{c}"
; -testval  = "post{c}"

```
```php
foreach (AIIXForm::fieldsetIDs('fieldset/checks1') as $control_id) {
    echo AIIXForm::control($control_id);
}
```
```
<input value="post{a}" id="a" name="a" type="text"/>
<input id="b" name="b" type="text"/>
<input value="post{c}" id="c" name="c" type="text"/>
```