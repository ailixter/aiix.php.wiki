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