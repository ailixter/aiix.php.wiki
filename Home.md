As of version 0.5.0 `aiix.php` could be installed with composer:

    $ php composer install ailixter/aiix

It could also be autoloaded, but for the sake of speed it is recommended to just `require()` it. 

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
