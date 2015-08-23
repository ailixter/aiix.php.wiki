Welcome to the aiix.php wiki!

##AIIXData
```php
$data = new AIIXdata($array);
$data->set('key1/key2', 'value1')->set('key3', 'value2');
$value = $data->get('key1/key2', 'default');
```
##AIIXForm
```php
AIIXForm::create($formdata);

----------------------------

echo AIIXForm::label('firstname');
echo AIIXForm::control('firstname');
```
[more...](AIIXForm)
