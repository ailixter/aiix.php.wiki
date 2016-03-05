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
        if (\AIIX\Form::submitted()) {
            $operation = \AIIX\Form::filtered('operation');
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
            \AIIX\Form::choose()
                ->set('name/value',        $object['name'])
                ->set('comment/value',     $object['comment'])
                ->set('protected/checked', $object['protected'] ? 'checked' : null);

            echo "<!-- $object[id] -->\n";
            // output name & comment
            foreach (\AIIX\Form::fieldsetIDs('fieldset1') as $control_id) {
                echo \AIIX\Form::label(array($control_id, $object['id']));
                foreach (\AIIX\Form::message($control_id) as $message) {
                    echo "<p class=error>$message</p>";
                }
                echo \AIIX\Form::control(array($control_id, $object['id']));
            }
            // output checkbox, if it's for example optional:
            // notice, there is no [protected] in formdata above
            echo \AIIX\Form::checkbox(\AIIX\Form::attrs(array('protected', $object['id'])));
            // ouput operation buttons
            echo \AIIX\Form::control(array('save', $object['id']));
            echo \AIIX\Form::control(array('delete', $object['id']));
            echo "<!-- /$object[id] -->\n";
        }
    }

    private function save ($object_id) {
        if (\AIIX\Form::validateAll(\AIIX\Form::fieldsetIDs('fieldset1'))) {
            \AIIX\Form::filtered("protected/$object_id"); // just to put it to filtered values
            $all_safe_data = \AIIX\Form::filtered();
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

```html
<!-- 123 -->
<label for="name_123">name</label>
<input id="name_123" name="name[123]" value="John" type="text"/>
<label for="comment_123">comment</label>
<textarea id="comment_123" name="comment[123]"></textarea>
<input id="protected_123" name="protected[123]" type="checkbox"/>
<button name="operation[123]" value="save" id="save_123">Edit</button>
<button name="operation[123]" value="delete" id="delete_123">Delete</button>
<!-- /123 -->
<!-- 456 -->
<label for="name_456">name</label>
<input id="name_456" name="name[456]" value="Mary" type="text"/>
<label for="comment_456">comment</label>
<textarea id="comment_456" name="comment[456]">got a lamb</textarea>
<input checked="checked" id="protected_456" name="protected[456]" type="checkbox"/>
<button name="operation[456]" value="save" id="save_456">Edit</button>
<button name="operation[456]" value="delete" id="delete_456">Delete</button>
<!-- /456 -->
```