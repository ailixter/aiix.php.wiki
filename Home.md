Welcome to the aiix.php wiki!

## \AIIX\Data ##
```php
$data = new \AIIX\data($array);
$data->set('key1/key2', 'value1')->set('key3', 'value2');
$value = $data->get('key1/key2', 'default');
```
_to be continued_

## \AIIX\Form ##
```ini
[firstname]
-label = "First Name"
class  = userdata
```
```php
\AIIX\Form::create($formdata);

----------------------------

echo \AIIX\Form::label('firstname');
echo \AIIX\Form::control('firstname');
```
**[more...](AIIXForm)**
