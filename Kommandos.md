## Kommandos

Es besteht die Möglichkeit benutzerdefinierte Kommandos für die Konsole zu erstellen.
Hierfür definiert man eine Klasse die das `ICommand`-Interface implementiert.

Anschließend kann das Kommando registriert werden.

```php
<?php
Command::register("mycmd", MyCommand::class);
```

Anschließend kann das Tool gestartet werden und versucht die übergebenen `$argv` auszuwerten.

```php
<?php
Command::execute($argv);
```

> `$argv` beinhaltet an erster Stelle den Namen der Datei, dieser wird sozusagen ignoriert. Das 2. Element wird als Kommando-Name aufgefasst unter welchem das Kommando registriert wurde. Das 3. Element stellt die Methode dar, die von der Kommando-Klasse aufgerufen werden soll, während die restlichen Argumente als Parameter an die entsprechende Methode übergeben werden.