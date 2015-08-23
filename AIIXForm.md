## Basic usage
```php
---- controller.php ------------------------

AIIXForm::create(AIIXData::ini('formdata.ini'));

---- formdata.ini --------------------------

[firstname]
-control    = text
-label      = "First Name"
placeholder = "First Name"
class       = userdata

---- template.php --------------------------

echo AIIXForm::label('firstname');
echo AIIXForm::control('firstname');

```
## Creation
```php
AIIXForm::create($formdata);

AIIXForm::create($formdata, new AIIXInput($_GET));

AIIXForm::create($formdata, new AIIXInput($_GET), '.en');

AIIXForm::create($formdata, new AIIXInput($_GET), '.en', 'english');
AIIXForm::create($formdata, new AIIXInput($_GET), '.fr', 'french');

class MyForm extends AIIXForm {}
AIIXForm::create($formdata, new AIIXInput($_GET), 'special', 3, 'MyForm');

```
## Access
```php
AIIXForm::create($formdata);
AIIXForm::choose()->set('firstname/value', $username);

AIIXForm::create($formdata)
    ->set('firstname/value', $username)
    ->set('password/value', '123456')
    ->set('sex/-options', array('male', 'female'));

$form = AIIXForm::create($formdata);
$form->set(...);

AIIXForm::create($formdata, $input, $mod, 'english');
$formEn = AIIXForm::choose('english');

AIIXForm::choose(new MyForm())->set('my/value', $value);
echo AIIXForm::control('my');
```
## Choosing Forms
```php
$currentForm = AIIXForm::choose();
$englishForm = AIIXForm::choose('english');
$form[3]     = AIIXForm::choose(3);
$newForm     = AIIXForm::choose(new NewForm());
```

**[more: attrs](AIIXForm%3A%3Aattrs%28%29)**