## Beispiel

```php
<?php

abstract class MyCommand implements ICommand
{
    public static function exec($param = "")
    {
        Console::writeln("Führe exec mit $param aus.");
    }

    public static function help()
    {
        Console::writeln("Dies ist die Hilfe von MyCommand");
    }
}

Command::register("mycommand", MyCommand::class);
Command::execute($argv);
```

> In diesem Fall wird beim Aufruf des Scripts über die Konsole die `exec`-Methode der `MyCommand`-Klasse aufgerufen wenn das Script wie folgt aufgerufen wird. `php name_des_scripts.php mycommand exec 123` (123 wird als `$param` eingesetzt)
