## Basic usage
```php
---- controller.php ------------------------

\AIIX\Form::create(\AIIX\Data::ini('formdata.ini'));

---- formdata.ini --------------------------

[firstname]
-control    = text
-label      = "First Name"
placeholder = "First Name"
class       = userdata

---- template.php --------------------------

echo \AIIX\Form::label('firstname');
echo \AIIX\Form::control('firstname');

```
## Creation
```php
\AIIX\Form::create($formdata);

\AIIX\Form::create($formdata, new \AIIX\Input($_GET));

\AIIX\Form::create($formdata, new \AIIX\Input($_GET), '.en');

\AIIX\Form::create($formdata, new \AIIX\Input($_GET), '.en', 'english');
\AIIX\Form::create($formdata, new \AIIX\Input($_GET), '.fr', 'french');

class MyForm extends \AIIX\Form {}
\AIIX\Form::create($formdata, new \AIIX\Input($_GET), 'special', 3, 'MyForm');

```
## Access
```php
\AIIX\Form::create($formdata);
\AIIX\Form::choose()->set('firstname/value', $username);

\AIIX\Form::create($formdata)
    ->set('firstname/value', $username)
    ->set('password/value', '123456')
    ->set('sex/-options', array('male', 'female'));

$form = \AIIX\Form::create($formdata);
$form->set(...);

\AIIX\Form::create($formdata, $input, $mod, 'english');
$formEn = \AIIX\Form::choose('english');

\AIIX\Form::choose(new MyForm())->set('my/value', $value);
echo \AIIX\Form::control('my');
```
## Choosing Forms
```php
$currentForm = \AIIX\Form::choose();
$englishForm = \AIIX\Form::choose('english');
$form[3]     = \AIIX\Form::choose(3);
$newForm     = \AIIX\Form::choose(new NewForm());
```

**more: [AIIXForm Data](AIIXForm-Data)**