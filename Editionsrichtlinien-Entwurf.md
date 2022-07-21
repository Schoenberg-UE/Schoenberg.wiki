### Leerzeichen

* „!“ erscheinen normiert ohne Abstand (z. B. „Verehrter Herr Schönberg!“)
* Genauso wie alle anderen Satzzeichen (auch Binde-Strich. Aber: Gedanken - Strich)
* Datumsangaben werden originalgetreu wiedergegeben, unklare Leerzeichen werden zu "12.5.1913" standardisiert (bei anderen Schreibweisen immer Original)
* Abkürzungen standardisiert "P. T.", "d. h."


### Sonderzeichen

* Sonderzeichen und Symbole werden laut DIN 5008 mit Leerzeichen getrennt (weil sie als Stellvertreter für ausgeschriebene Wörter gelten):
("5 %", "$ 200", "1.50 RM") !! d. h. % jetzt DOCH mit Leerzeichen!!
* Im Original als Trennungsstriche verwendete „=“-Zeichen werden stillschweigend als normale Trennungsstriche wiedergegeben.
* Generell deutsche Anführungszeichen `&#8222;` `&#8220;`
* Trennungsstriche u.ä. sind bei uns per Definition Bindestrich-Minus, egal ob getippt (= halbgeviert) oder Handschrift. Ansonsten werden Gedankenstriche als Halbgeviertstriche (`&#8211;` oder alt + 0150) wiedergegeben. Gelegentlich wird der lange Strich in getippten Dokumenten durch zwei kurze Bindestriche ersetzt. In solchen Fällen (Bsp.: "S 50.--" als Geldbetrag) stehen bei uns zwei Bindestrich-Minus.
* Brüche werden standardisiert zu "1/2"


### Textposition

* Prinzipiell ist alles linksbündig, nur in Sonderfällen weichen wir davon ab:
1. dateline kann per `@rendition` linksbündig (#l), zentriert (#c) oder rechtsbündig (standard) gesetzt werden
2. andere Elemente sollen händisch quellengetreu positioniert werden: `<closer>`, `<dateline>`, `<salute>`, `<signed>`, `<stamp>`


### Rechtschreibung

1. Einfach ausgezeichnet werden:
* Autographe Korrekturen (mit `<subst><del/>` und `<add/>`)
2. Korrigiert und ausgezeichnet werden:
* sinnentstellende Fehler (mit `<choice><sic/><corr/>`)
* fehlende Satzzeichen werden nur dann ergänzt, wenn der Fehler sinnentstellend ist (mit `<supplied>` )
3. Stillschweigend korrigiert/aufgelöst (ohne "sic") werden:
* fehlende Leerzeichen
* fehlende öäü Striche
* Geminationsstriche
* Buchstabenrdeher und kLeine Vershreiber in Typoskripten. Bei Manuskripten auch, aber Achtung vor 4.2
* bei unsicherer Lesart wird im Zweifelsfall für die moderne Rechtschreibung bzw. Autorgewohnheit entschieden ("ss" vs "ß", Groß- vs Kleinschreibung)
4. Unkommentiert übernommen werden:
* alte Rechtschreibungen
* idiomatische Fehler/Varianten (Bsp: "Synphonie")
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
* Ergänzungen/Anmerkungen von fremder/Empfängerhand werden im Haupttext transkribiert, mit ´@hand="p_1234"´



### Umbrüche/Absätze

* Zeilenumbrüche werden in jedem Fall wiedergegeben
* Leerzeilen zwischen Briefteilen und Absätzen werden nicht genau wiedergegeben, sondern in der Webansicht standardisiert  
* Absätze werden kodiert, Abstand statt Einzug
* Wortwiederholungen durch Seitenumbruch/Zeilenumbruch werden stillschweigend korrigiert


### Metadaten

* Erschlossene Briefdaten/Orte bekommen einen Kommentar in `<correspDesc><note>Datum erschlossen aus Poststempel/Eingangsstempel/ID 1234 (genaue Terminologie festlegen!)</note>`. "Ort erschlossen" ist auch eine Option.
* Wenn kein Datum ermittelbar, steht im Brieftitel: „Ohne Datum“.


### Bezüge zwischen Briefen

* direkte Bezüge auf vorangegangene/nachfolgende Briefe werden ausgezeichnet ("in Ihrem Schreiben vom 2.1."; "bitte antworten Sie sofort"; "Brief folgt") `<ref target="letter.1234">` !konkretes Schreiben! ist gemeint
* konkret zuordnbare Textstellen in anderen Briefen werden ausgezeichnet
1. wenn explizite Verweiszeichen auf Einzelstellen benutzt werden (Geidel)
2. in Ausnahmefällen, wenn die Situation es aus anderen Gründen erfordert
* implizit dialogische/intertextuelle Bezüge sind für Briefwechsel zu erwarten und werden NICHT jedesmal ausgezeichnet

### Was wird transkribiert?

* Eintragungen eindeutig archivarischen Charakters von fremder Hand werden weder übertragen noch in der Textkritik nachgewiesen, sondern nur in der textkritischen Einleitung pauschal erwähnt. Ausnahmen können lediglich Vermerke sein, die auf interessante Details der Editionsgeschichte hinweisen.
* Seitenzahlen nur im Einzelfall, bei Fragmenten o.ä.
* Poststempel, Telegrammkartenvordrucke, Werbung, **Eingangsstempel** und deren Inhalt etc. werden nicht transkribiert
* Sonderzeichen in Telegrammen "+", "=" sind Satzzeichenäquivalente und werden transkribiert
* Bei Ansichtskarten wird lediglich die Bildunterschrift transkribiert in `<figure><p>` auf der Bildseite
* Postkarten: Vorgedruckte Angaben wie „Carte postale“ etc. werden nicht wiedergegeben. Ebenso entfallen Angaben zum Hersteller der Karte (Druckerei etc.). Werbemarken werden in der Textkritik beschrieben, nicht zitiert, Neben- oder Reklamestempel nur im Einzelfall erwähnt.

### Brieftitel

* "echte" Mehrfachautorschaft: bis zwei Autor/EmpfängerInnen stehen beide im Titel, bei mehr steht "XY und andere an UE"
* Mehrfachautorschaft mit Beteiligung einer Organisation: nur die Organisation als Autor/Empfänger im Titel, konkreter Schreiber in den Metadaten

### Diverses

* Bei Postkarten werden folgende Begriffe verwendet: recto (= p.1 Adressseite, zuerst angezeigt und codiert) und verso (= p.2 Rückseite).
* Auf Kursivierung von Werktiteln verzichten wir [P: das ist für die Angabe von Konzertprogrammen kein Problem, aber im Fließtext kann man diese Werke dann überhaupt nicht markieren, es sei denn mit dem Link ins Register... vielleicht wäre eine Auszeichnung a la `<bibl type="work">` dann doch nicht schlecht, sodass wir sie wenigstens schnell wiederfinden können - zumindest im Fliesstext?]
* Anapher Auszeichnung wird bei indirekten Personen- und Ortsangaben ("Herr Direktor", "in die Heimat") benutzt
* Unterstreichungen in Unterschriften werden stillschweigend ignoriert
* Als Sende- bzw. Empfangsadresse ist immer der Wortlaut auf der Quelle entscheidend, es werden keine erschlossenen Adressen eingetragen.
* Angaben zu Briefbeilagen: "Beilage: 1 Vertrag, 3 Urheberrechtsabtretungen" kommen in den closer, nicht ins postscript.