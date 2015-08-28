```php
class Custom {
    static $dictionary = array(
        "Labeled Control"   => "Элемент с меткой",
        "Complex"           => "Сложный",
        "labeled5"          => "По-русски",
        "abcd"              => "АБВГ"
    );
    static function translate ($text) {
        return isset(self::$dictionary[$text]) ?
            self::$dictionary[$text] : $text;
    }
}

AIIXForm::translator("Custom::translate");

echo AIIXForm::label('labeled1');
echo AIIXForm::label('labeled3');
echo AIIXForm::label('labeled5');
```

```php
echo AIIXForm::translate('abcd');
echo AIIXForm::translate('xyz');
```