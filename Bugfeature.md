# Bug 1
## Autor
Hao Wen
## Modul
Erkennung der Tastendrücke
## Beschreibung des Fehlers
Mehrere Punkte wurden gesammelt, wenn die Taste nur einmal gedrückt wurde.
## Wie ist der Fehler zu reproduzieren
commit 176993b77ef581c5fe2b59e369acdea15d7cb709

preButtonState einsetzen und mit ButtonState vergleichen
# Bug 2

## Autor
Hao Wen
## Modul
Increasing Difficulty
## Beschreibung des Fehlers
Das Arduino unterstützt Multi-Loops nicht.
## Wie ist der Fehler zu reproduzieren
commit 241db170a9cf2288d590579691f527dbcd3821d0

Nur eine Stufe einsetzen, aber mit aufsteigender Schwierigkeit