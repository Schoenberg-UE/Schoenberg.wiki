### Leerzeichen:

* „!“ erscheinen normiert ohne Abstand (z. B. „Verehrter Herr Schönberg!“)
* Genauso wie alle anderen Satzzeichen (Ausnahmen "-"?)
* Ebenso Datumsangaben: "12.5.1913"
* Sollen wir mit Abkürzungen genauso verfahren? "P.T.", "d.h."
* „%“ standardisiert mit spationiertem Abstand („7 %“) ???

### Textposition

* Prinzipiell ist alles linksbündig, nur in Sonderfällen weichen wir davon ab (dateline, andere Ausnahmen?)
* dateline kann per `@rendition` rechtsbündig (#r), zentriert (#c) oder linksbündig (standard) gesetzt werden


### Rechtschreibung:

* Grundsatzregeln
1. Schreibweisen (alte Rechtschreibungen, idiomatische Fehler etc.) werden übernommen.
 - "sic!" entfällt. (?)
2. Sinnentstellende Fehler werden durch Herausgeberergänzung aufgelöst
3. Im Zweifelsfall der modernen Rechtschreibung entsprechend entscheiden (Klein vs Großschreibung, ss vs ß)
4. Stillschweigende Korrekturen gibt es nur in Typoskripten (Buchstabenrdeher, kLeinere Vershreiber) (?)
5. öäü Striche werden stillschweigend ergänzt (?)
6. Falsche Satzzeichen werden übernommen
7. Fehlende Satzzeichen werden NICHT stillschweigend ergänzt, sondern als `<supplied>` ausgezeichet. Ausnahme: nach ")" braucht es keinen Punkt
> up for debate, ob wir fehlende Punkte wirklich auszeichnen müssen
8. Autographe Korrekturen fehlender Satzzeichen werden hingegen stillschweigend übernommen



### Textverlust

* Unleserliche/unbekannte Worte und Daten werden mit "[...]" als Platzhalter versehen
* Herausgeberergänzungen in "[eckigen Klammern]"


### Streichungen



### Umbrüche/Absätze

* Zeilenumbrüche werden in jedem Fall wiedergegeben
* Mehrere Leerzeilen werden zu einer einzigen Leerzeile (?)
* Absätze werden kodiert, Einzüge nicht
* Wortwiederholungen durch Seitenumbruch/Zeilenumbruch werden stillschweigend korrigiert


### Metadaten

* Erschlossene Briefdaten/Orte bekommen einen Kommentar in `<correspDesc><note>erschlossen</note>`. Man könnte das im Brieftitel mit spitzen Klammern kenntlich machen?
* Sind Ort oder Datum weder vorhanden noch erschließbar, steht in der Kopfleiste: „Ohne Datum“ bzw. „Ohne Ort“. [webansicht, nicht XML]



### Was wird transkribiert?

* Eintragungen eindeutig archivarischen Charakters von fremder Hand werden weder übertragen noch in der Textkritik nachgewiesen, sondern nur in der textkritischen Einleitung pauschal erwähnt. Ausnahmen können lediglich Vermerke sein, die auf interessante Details der Editionsgeschichte hinweisen.
* Seitenzählung??
* Poststempel, Telegrammkartenvordrucke, Werbung etc. werden ignoriert