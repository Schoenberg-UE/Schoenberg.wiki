### Leerzeichen:

* „!“ erscheinen normiert ohne Abstand (z. B. „Verehrter Herr Schönberg!“)
* Genauso wie alle anderen Satzzeichen (Ausnahmen "-"?)
* Ebenso Datumsangaben: "12.5.1913"
* Sollen wir mit Abkürzungen genauso verfahren? "P.T.", "d.h."
* „%“ standardisiert mit spationiertem Abstand („7 %“) ???

### Textposition

* Prinzipiell ist alles linksbündig, nur in Sonderfällen weichen wir davon ab (dateline, andere Ausnahmen?)
* dateline kann per `@rendition` rechtsbündig (#r), zentriert (#c) oder linksbündig (standard) gesetzt werden.


### Groß/Kleinschreibung:

* Im Zweifelsfall der Rechtschreibung entsprechend korrigieren ("d" vs. "D")


### Textverlust

* Unleserliche/unbekannte Worte und Daten werden mit "[?]"  als Platzhalter versehen

### Umbrüche/Absätze

* Zeilenumbrüche werden in jedem Fall wiedergegeben
* Mehrere Leerzeilen werden zu einer einzigen Leerzeile (?)
* Absätze werden kodiert, Einzüge nicht


## Metadaten

* Erschlossene Briefdaten/Orte bekommen einen Kommentar in `<correspDesc><note>erschlossen</note>`. Man könnte das im Brieftitel mit spitzen Klammern kenntlich machen?
* Sind Ort oder Datum weder vorhanden noch erschließbar, steht in der Kopfleiste: „Ohne Datum“ bzw. „Ohne Ort“. [webansicht, nicht XML]