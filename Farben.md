## Farben ändern

Die Schrift- und Hintergrundfarbe kann jederzeit geändert werden. Hierfür gibt es die Methoden `setColor` zum Ändern der Schriftfarbe und `setBgColor` zum Setzen der Hintergrundfarbe.

Mit der Methode `reset` werden die Farben zurückgesetzt.

```php
<?php
Console::setColor("blue");
Console::writeln("Blau");
Console::reset();
```

Folgende Farben stehen zur Verfügung:

**Schriftfarben:**

 - `black`
 - `dark_gray`
 - `blue`
 - `light_blue`
 - `green`
 - `light_green`
 - `cyan`
 - `light_cyan`
 - `red`
 - `light_red`
 - `purple`
 - `light_purple`
 - `brown`
 - `yellow`
 - `light_gray`
 - `white`
 - `black_u`
 - `red_u`
 - `green_u`
 - `yellow_u`
 - `blue_u`
 - `purple_u`
 - `cyan_u`
 - `white_u`

 **Hintergrundfarben**

 - `black`
 - `red`
 - `green`
 - `yellow`
 - `blue`
 - `magenta`
 - `cyan`
 - `light_gray`