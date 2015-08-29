```php
class Custom {

    static function translate ($text, $context) {
        return isset(self::$dictionary[$text]) ?
            self::$dictionary[$text] : $text;
    }

    static $dictionary = array(
        "Labeled Control"   => "Элемент с меткой",
        "Complex"           => "Сложный",
        "labeled5"          => "По-русски",
        "abcd"              => "АБВГ"
    );
}

AIIXForm::setTranslator("Custom::translate");

echo AIIXForm::label('labeled1');
echo AIIXForm::label('labeled3');
echo AIIXForm::label('labeled5');
```
```html
<label for="labeled1">Элемент с меткой</label>
<label class="test" for="labeled3">Сложный</label>
<label for="labeled5">По-русски</label>
```
```php
echo AIIXForm::translate('abcd');
echo AIIXForm::translate('xyz');
```
```
АБВГ
xyz
```
```php
AIIXForm::setTranslator(false);
```
```html
<label for="labeled5">labeled5</label>
```