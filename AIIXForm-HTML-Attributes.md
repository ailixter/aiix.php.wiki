```ini
[elem]
```
produces
```html
<input type="text" id="elem" name="elem"/>
```
------------------------------------------
```ini
[Not valid html's ident]
id = "count"
```
produces
```html
<input type="text" id="count" name="count"/>
```
------------------------------------------
```ini
[elem]
name = "count"
```
produces
```html
<input type="text" id="elem" name="count"/>
```
