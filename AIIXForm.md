#AIIXForm

Basic usage
```
---- controller.php ------------------------

AIIXForm::create(AIIXData::ini('formdata.ini'));

---- formdata.ini --------------------------

[firstname]
-control    = text
-label      = "First Name"
placeholder = "First Name"
class       = userdata

---- template.php --------------------------

AIIXForm::label('firstname');
AIIXForm::control('firstname');

```
