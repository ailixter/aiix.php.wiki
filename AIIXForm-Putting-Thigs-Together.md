```ini
[name]
-control  = text
-validate = requitred

[comment]
-control  = textarea

[fieldset]
1         = name
2         = comment

[save]
-control  = button
-label    = Edit
name      = operation

[delete]
-control  = button
-label    = Delete
name      = operation

[operation]

```

```php
class Custom {

    function listObjects () {
        if (\AIIXForm::submitted()) {
            $operation = \AIIXForm::filtered('operation');
            list($object_id, $method) = each($operation);
            if (method_exists($this, $method)) {
                $this->{$method}($object_id);
            }
            else {
                trigger_error(__class__."::$method does not exists");
            }
        }

        $objects = $this->dbQuery('select id, name, comment, protected from t_objects');
        foreach ($objects as $object) {
            /* there are several dufferent ways to put data into
             * the form elements, but you could use the way below:
             */
            \AIIXForm::choose()
                ->set('name/value',        $object['name'])
                ->set('comment/value',     $object['comment'])
                ->set('protected/checked', $object['protected'] ? 'checked' : null);

            echo "<!-- $object[id] -->\n";
            // output name & comment
            foreach (\AIIXForm::fieldsetIDs('fieldset1') as $control_id) {
                echo \AIIXForm::label(array($control_id, $object['id']));
                foreach (\AIIXForm::message($control_id) as $message) {
                    echo "<p class=error>$message</p>";
                }
                echo \AIIXForm::control(array($control_id, $object['id']));
            }
            // output checkbox, if it's for example optional
            echo \AIIXForm::checkbox(\AIIXForm::attrs(array('protected', $object['id'])));
            // ouput operation buttons
            echo \AIIXForm::button(\AIIXForm::attrs(array('save', $object['id'])));
            echo \AIIXForm::button(\AIIXForm::attrs(array('delete', $object['id'])));
            echo "<!-- /$object[id] -->\n";
        }
    }

    private function save ($object_id) {
        if (\AIIXForm::validateAll(\AIIXForm::fieldsetIDs('fieldset1'))) {
            \AIIXForm::filtered("protected/$object_id"); // just to put it to filtered values
            $all_safe_data = \AIIXForm::filtered();
            // use it somehow
        }
    }

    private function dbQuery ($sql) {
        return array(
            array(
                'id'        => 123,
                'name'      => 'John',
                'comment'   => null,
                'protected' => false
            ),
            array(
                'id'        => 456,
                'name'      => 'Mary',
                'comment'   => 'got a lamb',
                'protected' => true
            )
        );
    }
}

$controller = new Custom;
$controller->listObjects();
```