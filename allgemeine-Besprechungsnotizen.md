Aqui escribo algunas apuntes : 

- Für die Zellen wäre eine Form schön, bei der man einfach an den Andockstellen eine Art Öffnung hat, 
  in welche eine Röhre reingeschoben werden kann

- Wo genau sollte das Handling verschiedener Zelltypen für an sich gleiche Aufgaben stattfinden? 
  Ein Beispiel wäre Möglichkeit des Andockens an eine Zelle, man kann an jede Zelle andocken, wie viele Verbindungen 
  möglich sind ist aber unterschiedlich

- Für die Verbindungen wäre es schön wenn nicht nur das Ausfahren animiert ist, sondern die Verbindung auch nachdem sie
 ausgefahren ist. Dies ist so, da der Organismus sonst ziemlich statisch aussieht, man könnte eine Art Pumpe machen, der 
 man ansieht, ob das Innere der Verbindung zirkuliert und in welche Richtung 

- Wie genau sollte ein Spezialisierungsmenü organisiert sein, und wie sieht ein grober Grundriss aus?

- Der Name viewDrag erscheint mir irreführend

- Sind wirklich nur die sinnvollen Daten im Git? und lol wir haben eine sqlite Datenbank bei den versionierten Dateien

- Wir sollten Tammo viel klarere Vorgaben machen, wenn wir ihn einen Sprite zeichnen lassen, so exakte Angabe von Pixeln
 und Format, svg geht ja zum Beispiel nicht

- Es wäre cool, wenn man den Bildschirm drehen kann, und das Spiel immer noch korrekt angezeigt wird, tendenziell ist dies 
 auch einfach möglich, da die Spiellogik nichts mit dem Bildformat zu tun hat 

- Ich denke wir sollten uns entscheiden, Doppelklick oder Einfachklick, weil beides zusammen sich einfach nur weird anfühlt

- Ich habe eine große Architekturfrage, momentan würde man etwa im Touchmanager einfach eine Abfrage machen, welchen Typ  
 eine Zelle hat, um dann ihr Spec abzurufen, aber das scheint mir irgendwie ziemlich unelegant, es wäre glaub ich besser wenn alle Zellen in ihrem Spec ein Interface implementieren, welches Aufgaben regelt, welche jede Zelle hat aber einfach bisschen anders aussehen 