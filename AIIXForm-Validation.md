## Predefined validators ##

```ini
[length]
-validate[longer]  = 5 ; min
-message[shorter]  = "It is shorter %d"

[length]
-validate[shorter] = 9 ; max
-message[longer]   = "It is longer %d"

[password1]
...
[password2]
-validate[thesame] = password1
-message[is different from] = "Must be the same"

[abc]
-validate[not]     = "xyz"
-validate[is]      = "Must not be %s"
```

## Custom Validators ##

```php
class Custom {
    function validate_value1 ($path, $value1, $value2) {
        $value2 = AIIXForm::filtered($value2);
        AIIXForm::msgIfFalse(!strlen($value2) || (float)$value1 <= (float)$value2, $path, null, '<');
    }
}

if (AIIXForm::validate('value1')) {
    // do something with value1 & value2
}
```
```ini
[value1]
-control          = text
-validate[value1] = value2
-message[<]       = "Must be smaller"

[value2]
-control          = text
```
