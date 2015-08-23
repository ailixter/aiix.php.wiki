## INI Example ##
```ini
[firstname]
-control = text
-label   = "First Name"
class    = userdata
style    = font-size:82%

[text1]
-control = text
-label[-text] = "Text 1"
-label[class] = redtext
-class[]      = class0
-class[]      = class2
style[]       = font-size:82%
style[]       = font-weight:bold

[text2]
-control = text
-label   = @shared-label
-class   = @shared-class
-style   = @shared-style

[@shared-label]
-text = "Text 1"
class = redtext
[@shared-class]
a     = class0
b     = class2
[@shared-style]
x     = font-size:82%
y     = font-weight:bold


```
## Control Options ##

### -control: ###
- button      - `<button>[-label]</button>`
- inputbutton - `<input type="button" value="[-label]"/>`
- input       - `<input type="[type]"/>`
- hidden      - `<input type="hidden"/>`
- password    - `<input type="password"/>`
- file        - `<input type="file"/>`
- checkbox    - `<input type="checkbox"/>`
- radio       - `<input type="radio"/>`
- select      - `<select>[-options...]</select>`

### -value / `value`:
```ini
[preset]
-control = text
value    = "Change me!"
; <input type="text" name="preset" value="Change me!"/>

[preset]
-control = textarea
-value   = "Change me!"
; <textarea name="preset">Change me!</textarea>

[preset]
-control      = select
-options[One] = Apples
-options[Two] = Oranges
-value        = Two; selects Oranges
```

### -default:
```ini
[amount]
-control = text
-default = 100
; !isset($_REQUEST['amount']) : <input type="text" name="amount" value="100"/>
; $_REQUEST['amount'] == 235  : <input type="text" name="amount" value="235"/>
```

### -filter:
```ini
[integer]
-filter[FILTER_VALIDATE_INT] = null ; no filter options

[1-to-3]
-filter[FILTER_VALIDATE_INT] = @1-to-3 ; use filter options
[@1-to-3]
options[min_range] = 1
options[max_range] = 3

[date]
-filter [FILTER_VALIDATE_REGEXP] = @ansi-date
[@ansi-date]
options[regexp] = /^\d{4}-\d{2}-\d{2}$|^$/
```
[more...](AIIXForm%Filtering)

### -validate:

### -message:

### -suffix:
```ini
[test2]
-suffix = 'product/id'
```
↓
```html
<input id="test2_product_id" name="test2[product][id]" type="text"/>
```
Notice the -path, you wouldn't want to set it:
```php
$attrs_with_path = AIIXForm::attrs('test2');
```
↓
```
$attrs_with_path: array (
  '-suffix' => 'product/id',
  'id' => 'test2',
  'name' => 'test2',
  '-path' => 'test2/product/id',
);
```
but could use it in some case:
```php
$aiixform = AIIXForm::choose();
$test2_product_id = $aiixform->input->get($aiixform->get('test2/-path'));
```

### -array:
```ini
[single]
-control = checkbox
; <input type="checkbox" name="single"/>

[multi]
-control = checkbox
-array   = yes
; <input type="checkbox" name="multi[]"/>

[multi]
-control = select
-array   = yes
multiple = yes
; <select name="multi[]">...</select>
```
### -label{-suffix}{mod}:

### -label-data:

### -text:

### -options:
```ini
[sex]
-control = select
-options = Male||Female

[sex]
-control = select
-options[m] = Male
-options[f] = Female

[sex]
-control = select
-options = @sex

[@sex]
m[-label] = Male
m[class]  = bluetext
f[-label] = Female
f[class]  = pinktext
```

### -dont-enumerate:
```ini
[important]
-control = text
[ignored]
; notice no -control
value = "Will be ignored!"
[neglected]
-control        = radio
-dont-enumerate = yes
```
```php
echo "controls:\n"
foreach (AIIXForm::controls as $control_id => $attrs) {
    echo "$control_id: attrs ";
    print_r($attrs);
}
echo "\nend";
```
prints:
```
controls:
<input type="text" id="important" name="important"/>
end
```


-------------------------------------------------------
**[Regular HTML Attributes Explained](AIIXForm%20HTML%20Attributes)**

**[Form Options Explained](AIIXForm%20Options)**