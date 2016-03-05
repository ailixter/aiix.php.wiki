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
foreach (\AIIX\Form::fieldsetIDs('fieldset/checks1') as $control_id) {
    echo \AIIX\Form::control($control_id);
}
```
```
<input value="post{a}" id="a" name="a" type="text"/>
<input id="b" name="b" type="text"/>
<input value="post{c}" id="c" name="c" type="text"/>
```
```ini
[fieldset]
; the same  - \AIIX\Form::fieldsetIds('fieldset/checks2')
checks2[]   = a
checks2[]   = b
checks2[]   = c
; and this  - \AIIX\Form::fieldsetIds('fieldset/checks3')
checks3     = @fieldset3

[@fieldset3]
; and even this itself - \AIIX\Form::fieldsetIds('@fieldset3)
10 = a
20 = b
30 = c
```