Die Ausgabe auf der Konsole kann auf verschiedene Arten erfolgen. Die einfachste Möglichkeit ist einfach die Methode `writeln` zu verwenden.
Hierbei wird automatisch ein Zeilenumbruch an das Ende der Zeile angehängt.

```php
<?php
Console::writeln("Hello World");
```

Möchte man auf den Zeilenumbruch verzichten, so muss man die Methode `write` verwenden.

```php
<?php
Console::write("Hello World");
```

Außerdem können Fehler- und Erfolgsmeldungen generiert werden, welche farblich entsprechend hervorgehoben werden.

```php
<?php
Console::error("This is an error message");
Console::success("This is an success message");
```


