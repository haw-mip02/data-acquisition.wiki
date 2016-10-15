Dieses Programm ist dafür da, Twitter Posts aus der Api von Twitter zu ziehen die im Großraum Hamburg getwittert wurden und mit Geo Daten versehen sind. Dabei wurde eine Fläche von Rotenburg(Wümme) bis Wismar definiert.

Um das Programm nutzen zu können müssen vorher Access Token von Twitter eingeholt werden. Dafür wird ein Account benötigt bei dem eine Mobiltelefonnummer hinterlegt und verifiziert wurde. 
Danach ist es möglich über https://apps.twitter.com/ eine neue App zu entwerfen.

Unter dem Reiter `Keys` zeigt Twitter den Consumer-Key und Consumer-Secret. Um die OAuth Access-Token und das Access-Token-Secret zu bekommen müssen diese nochmal angefordert werden (ein Klick etwas weiter unten auf der Seite). Mithilfe dieser Schlüsselparameter kann das Docker-Image/Python-Skript genutzt werden.
