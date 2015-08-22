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
Creation
```
AIIXForm::create($formdata);

AIIXForm::create($formdata, new AIIXInput($_GET));

AIIXForm::create($formdata, new AIIXInput($_GET), '.en');

AIIXForm::create($formdata, new AIIXInput($_GET), '.en', 'english');
AIIXForm::create($formdata, new AIIXInput($_GET), '.fr', 'french');

class MyForm extends AIIXForm {}
AIIXForm::create($formdata, new AIIXInput($_GET), 'special', 3, 'MyForm');

```