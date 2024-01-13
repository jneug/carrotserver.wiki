Die Konfiguration von **CarrotServer** wird über `.ini` Dateien vorgenommen. Die App sucht beim Start an verschiedenen Orten nach Konfigurationsdateien, die nacheinander geladen werden und Einstellungen der zuvor geladenen Dateien überschreiben. Einzelne Einstellungen können beim Start über Kommandozeilenparameter gesetzt werden.

Die geladenen Konfigurationen sind:

1. Konfigurationsdatei gesetzt mit `--config` Parameter **oder** `carrot.config` im Arbeitsverzeichnis.
2. `carrot.config` im Daten-Verzeichnis (kann zuvor durch die Kommandozeile oder Konfigurationsdatei geändert werden).
3. Parameter der Kommandozeile, gesetzt mit der `-D` Option.