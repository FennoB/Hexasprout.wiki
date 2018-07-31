- Wie genau sollte ein Spezialisierungsmenü organisiert sein, und wie sieht ein grober Grundriss aus?

- Der Name viewDrag erscheint mir irreführend FIXEN

- Git ignore einbinden

- Spiel ausschließlich Horizontal auf dem Smartphone ausrichen

- Ich denke wir sollten uns entscheiden, Doppelklick oder Einfachklick, weil beides zusammen sich einfach nur weird anfühlt

- Ich habe eine große Architekturfrage, momentan würde man etwa im Touchmanager einfach eine Abfrage machen, welchen Typ  
 eine Zelle hat, um dann ihr Spec abzurufen, aber das scheint mir irgendwie ziemlich unelegant, es wäre glaub ich besser wenn alle Zellen in ihrem Spec ein Interface implementieren, welches Aufgaben regelt, welche jede Zelle hat aber einfach bisschen anders aussehen 
    - F: Kann das nicht einfach über den Zellmanager laufen? Der Touchmanager ruft den Zellmanager auf (onTouch Funktion
         schreiben oder so) und der hat eine Schnittstelle zur Spezialisierung die wie du meinst implementiert werden 
         könnte. Diese Schnittstelle muss echt gut werden! 

Ideen und Todos F
- Texturfrage nochmal überdenken
     - Sollen wir wirklich auf Tammo vertrauen?
     - Wie wärs mit Pixelart als Übergangslösung? Einfach zu machen...
     - Vielleicht einen Profi ranlassen? 

- Ordnung halten
     - Alles aufräumen und (inklusive oben angesprochener Punkte wie gitignore) besser strukturieren

- Sichten des Nutzers als Monitor der Ressourcen statt angezeigte Werte
     - Sichten die den Saft entsprechend einer Ressourcenanreicherung colorieren
     - Sichten die Kreisläufe visuell machen
     - Sichten die die Zellen selbst colorieren, je nachdem wie gut sie versorgt sind
     -> Möglichst wenige Sichten und möglichst praktisch kombinieren

- Sichtbarkeit von Feldern muss besser realisiert werden
     - Viren sollen später die Felder auch sichtbar machen können
     - Zellen könnten die Karte verschieden weit aufdecken. "Aussichtsspezialisierung" der Zellen

- Spezialisierungen, die jeder Zelltyp ausbauen kann
     - Verteidigungswerte
     - Durchflusswiderstand und Diffusionsfaktor
     - Sparsamkeit -> Geringerer Energieverbrauch
     -> Ein Menü für alle Spezialisierungen. Sollten wir weiter planen, sollte bald funktionieren
          -> Übergangslösung entwickeln?

- Vergleichen der GUI-Möglichkeiten und APIs (wenn nötig)