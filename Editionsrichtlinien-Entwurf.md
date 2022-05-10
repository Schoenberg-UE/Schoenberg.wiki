### Leerzeichen

* „!“ erscheinen normiert ohne Abstand (z. B. „Verehrter Herr Schönberg!“)
* Genauso wie alle anderen Satzzeichen (Ausnahmen "-"?)
* Ebenso Datumsangaben: "12.5.1913"
* Sollen wir mit Abkürzungen genauso verfahren? "P.T.", "d.h."
* „%“ standardisiert mit spationiertem Abstand („7 %“) ???

### Sonderzeichen

* Im Original als Trennungsstriche verwendete „=“-Zeichen werden stillschweigend als normale Trennungsstriche wiedergegeben.
* Laut Buchrichtlinien wollen wir unabhängig von der Quelle typographische Anführungszeichen (= d.h.: überall die gleichen). Welche nehmen wir?
* Trennungsstriche sind bei uns per Definition Bindestrich-Minus, egal ob getippt (= halbgeviert) oder Handschrift. Ansonsten werden Gedankenstriche als Halbgeviertstriche (`&#8211;` oder alt + 0150) wiedergegeben


### Textposition

* Prinzipiell ist alles linksbündig, nur in Sonderfällen weichen wir davon ab (dateline, andere Ausnahmen?)
* dateline kann per `@rendition` rechtsbündig (#r), zentriert (#c) oder linksbündig (standard) gesetzt werden
* zu klären wäre, ob wir wie in den Buch Richtlinien salute oder Unterschrift auch links/rechs/zentriert platzieren wollen


### Rechtschreibung

1. Einfach ausgezeichnet werden:
* Autographe Korrekturen (mit `<subst><del/>` und `<add/>`)
2. Korrigiert und ausgezeichnet werden:
* sinnentstellende Fehler (mit `<choice><sic/><corr/>`)
* fehlende Satzzeichen (mit `<supplied>`). _Ausnahme: nach ")" braucht es keinen Punkt. es steht zur Debatte, ob wir fehlende Punkte und Kommas wirklich auszeichnen müssen. vgl. 4.3_
3. Stillschweigend korrigiert/aufgelöst (ohne "sic") werden:
* fehlende öäü Striche
* Geminationsstriche
* Buchstabenrdeher und kLeine Vershreiber in Typoskripten _(d.h. in Manuskripten nicht?)_
* bei unsicherer Lesart wird im Zweifelsfall für die moderne Rechtschreibung entschieden ("ss" vs "ß", Groß- vs Kleinschreibung)
4. Unkommentiert übernommen werden:
* alte Rechtschreibungen
* idiomatische Fehler/Varianten
* falsche Satzzeichen
* Grammatikfehler
* autographe Korrekturen fehlender Satzzeichen/Zeichenabstände


### Textverlust

* Unleserliche/unbekannte Worte und Daten werden mit "[...]" als Platzhalter versehen
* Herausgeberergänzungen in "[eckigen Klammern]"


### Ergänzungen/Anmerkungen

* Ergänzungen sind syntaktisch in den Text integriert: `<add @place="sublinear">` _bezieht sich räumlich auf die Zeile_
* Anmerkungen sind syntaktisch autonom: `<note @place="mBottom">` _bezieht sich räumlich auf die Seite_
* der Plan ist, Ergänzungen IM Text anzuzeigen und Anmerkungen im Randbereich (mit irgendeiner Form von Platzhalterzeichen/Markierung)
* bezieht sich eine Anmerkung auf mehrere Textstellen, werden diese als Verweisziele (`<anchor>`) markiert und mittels `<note @target="xy">` angesteuert



### Umbrüche/Absätze

* Zeilenumbrüche werden in jedem Fall wiedergegeben
* Leerzeilen zwischen Briefteilen und Absätzen werden nicht genau wiedergegeben, sondern in der Webansicht standardisiert  
* Absätze werden kodiert, Einzüge nicht
* Wortwiederholungen durch Seitenumbruch/Zeilenumbruch werden stillschweigend korrigiert


### Metadaten

* Erschlossene Briefdaten/Orte bekommen einen Kommentar in `<correspDesc><note>erschlossen</note>`. Man könnte das im Brieftitel mit spitzen Klammern kenntlich machen?
* Sind Ort oder Datum weder vorhanden noch erschließbar, steht in der Kopfleiste: „Ohne Datum“ bzw. „Ohne Ort“. [webansicht, nicht XML]



### Was wird transkribiert?

* Eintragungen eindeutig archivarischen Charakters von fremder Hand werden weder übertragen noch in der Textkritik nachgewiesen, sondern nur in der textkritischen Einleitung pauschal erwähnt. Ausnahmen können lediglich Vermerke sein, die auf interessante Details der Editionsgeschichte hinweisen.
* Seitenzahlen nur im Einzelfall, bei Fragmenten o.ä.
* Poststempel, Telegrammkartenvordrucke, Werbung etc. werden ignoriert
* Sonderzeichen in Telegrammen: "+", "="
* Bei Ansichtskarten wird lediglich die Bildunterschrift transkribiert in `<figure><p>` auf der Bildseite
* Postkarten: Vorgedruckte Angaben wie „Carte postale“ etc. werden nicht wiedergegeben. Ebenso entfallen Angaben zum Hersteller der Karte (Druckerei etc.). Werbemarken werden in der Textkritik beschrieben, nicht zitiert, Neben- oder Reklamestempel nur im Einzelfall erwähnt. 


### diverses

* Bei Postkarten werden folgende Begriffe verwendet: recto (=Adressseite) und verso (=Rückseite).
* Echte Werktitel kursiv, Gattungsnamen nicht kursiv (das betrifft nur Kommentare, nicht den Brieftext)