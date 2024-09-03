# offene Fragen/Probleme


* SOLVED: Ortsregister: Amerika vs Südamerika vs USA, Pötzleinsdorf, Steiermark, Kärnten, Rügen, Europa, Tschechoslowakei, Kalifornien, Hietzinger Hauptstraße, Semmering, Galizien, Bukowina, Riviera passen noch nicht in die Logik. diese Orte werden einfach ignoriert, ggf. kann die genaue "gemeinte" Adresse im Kommentar angegeben werden.
* SOLVED: Auf Kursivierung von Werktiteln verzichten wir [P: das ist für die Angabe von Konzertprogrammen kein Problem, aber im Fließtext kann man diese Werke dann überhaupt nicht markieren, es sei denn mit dem Link ins Register... vielleicht wäre eine Auszeichnung a la `<bibl type="work">` dann doch nicht schlecht, sodass wir sie wenigstens schnell wiederfinden können - zumindest im Fliesstext?]
* SOLVED: JAnnik ändert schema. `<stamp>` ist aktuell außerhalb von `<p>`, `<closer>` und `<opener>` nicht erlaubt, das macht Probleme mit vorgedruckten Fußzeilen (20232, 17614, 17612), die ja eigentlich nicht Teil der Briefsyntax sind. --> vorgedruckte Fußzeilen werden gar nicht an ort und stelle wiedergegeben, sondern "oben" beim rest des vordrucks.
* SOLVED: nach aktuellem Stand stehen die umgebenden Leerzeichen eines eingefügten `<add>` oder gelöschten `<del>` Wortes stets außerhalb der Elemente, resultierende Doppelleerzeichen resp. fehlende Leerzeichen werden in der Darstellung getilgt resp. ergänzt.
* Vertagt: Muss der Mittelpunkt (·) in HTML Notation `&#183;` geschrieben werden? --> Machen wir am ENde
* SOLVED: die Telegrammadresse "Musikedition Wien" ist technisch gesehen ja ein Code für die Adresse am Karlsplatz. d.h. man könnte als Sender/Empfängeradresse schon auch diese adresse eintragen obwohl nicht wörtlich der Karlsplatz 6 genannt ist. wir schreiben einfach Wien
* Vertagt: wir könnten auch nochmal über die Benamsung von Werken und Werkbearbeitungen (im register und im kommentar) sprechen --> ASW
* SOLVED: wir standardisieren "="-Striche zu normalen einfach-Strichen und eckige Klammern zu runden Klammern, sollten wir analog mit "~"-Strichen sowie "//"-Klammern verfahren (das scheint vor allem bei Marschalk vorzukommen)? -->  ja, die Tilde wird zum Gedankenstrich (&#8211;) ersetzt, "//" bleibt bis auf weiteres stehen.
* SOLVED: bei der Redaktion der Zotero Bibliographie darauf achten, dass die Nummerierung von Zeitungen (Jahrgang, laufende Nummer, Nummer im Jahrgang) konsequent ist. Referenzeinträge: 
Buch [Zemlinsky 1995](https://www.zotero.org/groups/4528359/schoenberg-ue/items/M42YVRQR/library); Buchteil [Dümling 2017](https://www.zotero.org/groups/4528359/schoenberg-ue/items/GYRTD253/library); Dissertation [Bouchon 2015](https://www.zotero.org/groups/4528359/schoenberg-ue/items/LQMNNW3Y/library); Zeitschriftenartikel [Stephan 1981](https://www.zotero.org/groups/4528359/schoenberg-ue/items/3F5L5XDT/library); Zeitungsartikel [Arbeiter-Zeitung 1930](https://www.zotero.org/groups/4528359/schoenberg-ue/items/7DTIQKYR/library)
* wir sollten klar definieren, wann wir Ortsregister verlinken. "die deutschen"? (deutschland) "französische Aufführung"? (frankreich) "englische übersetzung"? (nichts) "Amerika" (usa)
* Umgang mit weitergeleiteten Telegrammen (21226/14315): werden angelegt als Drittbriefe ("Kindler an Schönberg") im Sekundärkorpus, die UE (als Vermittlerinstanz) wird als zweiter Sender behandelt. Transkribiert wird nichts, die Frage ist wie/an welcher Stelle die alternativen IDs angegeben werden (oder ob in der DB noch Datensätze gemerged werden)


# ALLGEMEINES

### Leerzeichen

* Satzzeichen erscheinen normiert ohne Abstand (z. B. „Verehrter Herr Schönberg!“), inkl. Binde-Strich und Bis-Strich (z. B. "20–30" anstatt "20 – 30")
* Gedankenstriche erscheinen normiert mit umschließenden Leerzeichen
* Datumsangaben werden originalgetreu wiedergegeben, unklare Leerzeichen werden zu "12.5.1913" standardisiert (bei anderen Schreibweisen immer Original)
* Wenn "römische" Ziffern anstelle der entsprechenden arabischen benutzt werden (wie in letter.12411: "I3. Aug"), dann wird das stillschweigend in eine arabische Ziffer umgewandelt: "13. Aug". Tatsächliche römische Zahlen ("13.VIII.") bleiben stehen wie im Original.
* gängige alltagssprachliche Abkürzungen standardisiert "P. T.", "d. h.", "P. S.". Das gilt auch für Unterschriften/Kürzel: "Dr. K."
* Abkürzungen für Institutionen/Eigennamen/Länder o.ä. werden quellengetreu transkribiert, jeweils mit oder ohne Leerzeichen (U.S.A. oder U. S. A.; G.D.T. oder G. D. T.)
* Abkürzungen ohne Punkt (PT, UE, USA) werden quellengetreu übernommen.



### Sonderzeichen

* Sonderzeichen und Symbole werden laut DIN 5008 mit Leerzeichen getrennt (weil sie als Stellvertreter für ausgeschriebene Wörter gelten):
("5 %", "$ 200", "1.50 RM") !!
* Im Original als Trennungsstriche verwendete „=“-Zeichen werden stillschweigend als normale Trennungsstriche wiedergegeben; ebenso das Tildenzeichen (~) zum halbgevierten Gedankenstrich.
* Generell deutsche Anführungszeichen `&#8222;` `&#8220;` (doppelt) `&#8218;` `&#8216;` (einfach)
* Apostroph: `&#8217;`
* linke bzw. rechte untere Klammer `&#9123;` und `&#9126;` (verwenden wir für das "Abhaken" einzelner Punkte, meist durch UE)
* Trennungsstriche und Bindestriche sind bei uns per Definition Bindestrich-Minus, egal ob getippt (= halbgeviert) oder Handschrift. Ansonsten werden Gedankenstriche sowie Bis-Striche als Halbgeviertstriche (`&#8211;` oder alt + 0150) wiedergegeben.
* In Tabellen werden gelegentlich Punkte/Striche benutzt um die Übersichtlichkeit über die räumliche Aufteilung zu schaffen, diese werden nicht mit transkribiert (weil in edierter Form Zeilen i.d.R. ohnehin leicht erkennbar sind).

Gelegentlich wird der lange Strich in getippten Dokumenten durch zwei oder mehr kurze Bindestriche ersetzt. In solchen Fällen (Bsp.: "S 50.--" als Geldbetrag) wird bei uns zu EINEM Halbgeviertstrich (&#8211;) normalisiert.
* Brüche werden standardisiert zu "1/2"
* ursprünglich hatten wir vereinbart, dass nicht jedes metamark/Einweisungszeichen genau übertragen werden soll, in den meisten Fällen haben wir das aber getan. in ID 1705 kommt ein merkwürdiges "F"-Einfügungszeichen vor, es wird als leeres `<metamark>` wiedergegeben und standarmässig in irgendein platzhalterzeichen umgewandelt. --> Korrektur!!! alle Einweisungszeichen außer Zahlen/Buchstaben (d.h. ordnende Einweisungseichen) sind zu standardisieren!!!


### Textposition

* Prinzipiell steht alles standardmäßig linksbündig, einzige Ausnahme ist die dateline, standardmäßig rechts.
* Abweichungen können händisch quellengetreu mit @rendition="#l" "#r" oder "#c" ausgezeichnet werden.
*zusätzlich steht das `seg ` Element zur verfügung, wenn Textteile ohne zusammenhängendes Element positioniert werden sollen.


### Rechtschreibung

1. Einfach ausgezeichnet werden:
* Autographe Korrekturen (idr. ab Wortgrenze) (mit `<subst><del/>` und `<add/>`)
2. Korrigiert und ausgezeichnet werden:
* alle vom Autor nicht korrigierten Fehler (mit `<choice><sic/><corr/>`), sofern den HerausgeberInnen nicht IRGENDEIN Grund einfällt, warum es so gemeint sein könnte
* das gilt auch für falsche Satzzeichen (d.h. falsche Satzzeichen werden korrigiert oder ggf. gelöscht ":!", aber:
* fehlende Satzzeichen werden nur dann ergänzt, wenn der Fehler sinnentstellend ist (mit `<supplied>` ) [vgl. ID 21772-2: "gebunden, werden dass"]
--> aber fehlende Klammern werden schon ergänzt, vgl. letter.114? ja mit augenmaß, vgl. letter.7064
3. Stillschweigend korrigiert/aufgelöst (ohne "sic") werden:
* fehlende Leerzeichen
* fehlende öäü Striche
* Geminationsstriche
* Buchstabenrdeher sowie autographe Sofortkorrekturen in Typoskripten. Bei Manuskripten auch, aber Achtung vor 4.2
* Eingefügte Formatierungszeichen (wie das "Absatz"-Zeichen) werden stillschweigend in die jeweilige Formatierung aufgelöst.
* bei unsicherer Lesart wird im Zweifelsfall für die moderne Rechtschreibung bzw. Autorgewohnheit entschieden ("ss" vs "ß", Groß- vs Kleinschreibung)
4. Unkommentiert übernommen werden:
* alte Rechtschreibungen, falsche Orts- und Personennamen, falsch geschriebene Fremdwörter
* idiomatische Fehler/Varianten (Bsp: "Synphonie", "gezalt")
* falsche Satzzeichen
* Grammatikfehler
* Austriazismen (z.B. "einem" statt "einen", "ihm" statt "ihn")
* falsche Groß/Kleinschreibung am Wortbeginn (und in Telegrammen). (Großbuchstaben in der Wortmitte in Typoskripten bspw. sind eindeutige Fehler und können korrigiert werden)
* autographe Korrekturen fehlender Satzzeichen/Zeichenabstände
* falsche Zahlen (z.B. falsche Opuszahlen, Hausnummern, Datumsangaben etc.) werden mit <sic><corr> korrigiert und inhaltlich "richtig" ausgezeichnet: `<date when="1923-01-01">1.<choice><sic>IX</sic><corr>I</corr></choice>.23</date>`


### Textverlust

* Unleserliche/unbekannte Worte und Daten werden mit "[...]" als Platzhalter versehen
* Herausgeberergänzungen in "[eckigen Klammern]"


### Einfügungen/Anmerkungen

* Einfügungen sind syntaktisch in den Text integriert (Ausnahme: Metamarks sind ebenfalls Einfügungen/add) und in der Regel von Autorhand: `<add @place="sublinear">` _bezieht sich räumlich auf die Zeile_
* Anmerkungen sind syntaktisch autonom: `<note @place="mBottom">` _bezieht sich räumlich auf die Seite_
* Einfügungen werden IM Text angezeigt und Anmerkungen im Randbereich.
* Randanmerkungen werden räumlich an derjenigen Textstelle platziert, auf die sie sich beziehen. Wenn ein solcher Bezug nicht klar auszumachen ist, stehen sie im Kode als letztes Element vor dem Seitenumbruch.
* bezieht sich eine Anmerkung auf mehrere Textstellen, werden diese als Verweisziele (`<anchor>`) markiert und mittels `<note @target="xy">` angesteuert
* Einfügungen/Anmerkungen von fremder/Empfängerhand mit ´@hand="p_1234"´ bzw. `@hand="#addressee`. im Zweifelsfall, wenn bspw. sowohl UE als auch Kalmus Empfänger sind, gilt die UE als addressee und kalmus als p_1234
* das note element lässt - abweichend vom TEI standard - in Janniks schema auch briefspezifische opener/closer-elemente wie signed, salute etc. zu
* gelegentlich können auch notes zwischen den Zeilen stehen, dann werden sie mit @place="inline" (über die ediarum Funktion "innerhalb der Zeile") an Ort und Stelle ausgezeichnet.
* falls Einweisungszeichen vorhanden, wird es sowohl innerhalb des `<note>` Elements ausgezeichnet als auch an Ort und Stelle im Text:
`<note place="right" hand="#addressee"><metamark>1)</metamark> ja</note>`


### Umbrüche/Absätze

* Zeilenumbrüche werden in jedem Fall wiedergegeben
* Leerzeilen zwischen Briefteilen und Absätzen werden nicht genau wiedergegeben, sondern in der Webansicht standardisiert  
* Absätze werden kodiert, Abstand statt Einzug
* erste Zeile des letzten Absatzes bleibt rendition=“#l“, wenn sie auf Einzugshöhe steht. #c und #r nur dann verwenden, wenn sichtbar abweichend vom standard einzug.
* Wort-/Zeichenwiederholungen durch Seitenumbruch/Zeilenumbruch werden mit "Herausgeberstreichung" gelöscht.
* Gelegentlich wird ein Text von der verso-Seite eines Blattes auf der recto-Seite fortgesetzt (oft bei Postkarten oder auch im Beispielbrief 20730). In diesem Fall wird der "Seitenumbruch" von der 2. zurück auf die 1. Seite so kodiert: `<pb n="3" sameAs="#p.1"/>`


### Metadaten

* Erschlossene Briefdaten/Orte bekommen einen Kommentar in `<correspDesc><note>"Datum laut Poststempel/Eingangsstempel"/"Datum erschlossen aus Arnold Schönberg an XY, 12. Juni 1910</note>`.
* Wenn kein Datum ermittelbar, steht im Brieftitel: „ohne Datum“.
* notBefore und notAfter sind auch "alleine", d.h. unabhängig voneinander erlaubt. Im Titel heisst das dann: "X an Y, nach 3. Jänner 1911" oder "X an Y, vor 26. März 1925"
* auch verschollene Briefdaten können erschlossen werden (Bsp. letter.lost_1924-01-30)


### Bezüge zwischen Briefen

* direkte Bezüge auf vorangegangene/nachfolgende Briefe werden ausgezeichnet ("in Ihrem Schreiben vom 2.1."; "bitte antworten Sie sofort"; "Brief folgt") `<ref target="letter.1234">` !konkretes Schreiben! ist gemeint. erschlossene Briefe werden nie direkt im Text verlinkt, sondern bekommen einen Kommentar, der den Brieftitel [erschlossen] angibt und einen Link zum "leeren" DB Eintrag enthält.
* in den Metadaten wird der Bezug NUR REKURSIV ausgezeichnet: `<correspDesc><correspContext><ref type="response-to" target="letter.114">`. Das gilt analog für erschlossene Briefe. die Funktion "answered-by" ist inhaltlich redundant und kann nachträglich hinzugefügt werden.
* konkret zuordnbare Textstellen in anderen Briefen werden nur ausgezeichnet (anchor: Verweisziel markieren; Verweis auf Textstelle)
1. wenn explizite Verweiszeichen auf Einzelstellen benutzt werden (Geidel)
2. in Ausnahmefällen, wenn die Situation es aus anderen Gründen erfordert
* implizit dialogische/intertextuelle Bezüge sind für Briefwechsel zu erwarten und werden NICHT jedesmal ausgezeichnet
* Absatzförmige, layoutmässig abgesetzte Zitate (z.B. aus Drittbriefen oder Vertragsdokumenten) werden mit `<quote rendition="#blockquote">` ausgezeichnet. das `<quote>` umfasst i.d.R. ein oder mehrere`<p>`-Elemente. Nur solche Zitate werden ausgezeichnet, die graphisch abgesetzt werden sollen: Klein- und Kleinstzitate (einzelne Wörter) werden nicht gesondert ausgezeichnet.

### Was wird transkribiert?

* Eintragungen eindeutig archivarischen Charakters von fremder Hand werden weder übertragen noch in der Textkritik nachgewiesen, sondern nur in der textkritischen Einleitung pauschal erwähnt. Ausnahmen können lediglich Vermerke sein, die auf interessante Details der Editionsgeschichte hinweisen.
* Seitenzahlen nur im Einzelfall, bei Fragmenten o.ä.
* Poststempel, Telegrammkartenvordrucke, Werbung, **Eingangsstempel** und deren Inhalt etc. werden nicht transkribiert
* wiederkehrende Briefköpfe in mehrseitigen Briefen werden nur beim ersten Auftreten transkribiert
* Bei Ansichtskarten wird lediglich die Bildunterschrift transkribiert in `<figure><p>` auf der Bildseite. Nach aktueller Praxis wird der in der Bildunterschrift genannte Ort nicht ausgezeichnet, aber das ist noch nicht konsequent.
* Postkarten: Vorgedruckte Angaben wie „Carte postale“ etc. werden nicht wiedergegeben. Ebenso entfallen Angaben zum Hersteller der Karte (Druckerei etc.). Werbemarken werden in der Textkritik beschrieben, nicht zitiert, Neben- oder Reklamestempel nur im Einzelfall erwähnt.

### Brieftitel

* "echte" Mehrfachautorschaft: bis zwei Autor/EmpfängerInnen stehen beide im Titel, bei mehr steht "XY et al. an UE"
* Mehrfachautorschaft mit Beteiligung einer Organisation: nur die Organisation als Autor/Empfänger im Titel, konkreter Schreiber in den Metadaten

### Telegramme

* sowohl im opener als auch im closer werden Adressen (und adressäquivalente) als solche ausgezeichnet. (Achtung: rendition="#inline" als attribut der addressline kann problematisch sein!)
* Bei Telegrammen wird das empfangene Schriftstück NACH telegrafierung als Original aufgefasst, das vom Sender beim Postamt abgegebene (und dann vom Sender archivierte) Schriftstück gilt als Entwurf. Mir ist noch unklar, wie es sich mit den bei der UE archivierten Telegrammen verhält: sind sie Entwürfe (= vom Postbeamten gelesen, telegrafiert und zurückgegeben) oder Kopien (= im Haus verblieben für die Archivierung)? --> BEIDES <term>Entwurf</term><term>Kopie</term>
* Der Entwurf wird analog zu einem Briefentwurf behandelt: vollständige Transkription inkl. Paratext
* Beim Original wird nur die eigentliche Nachricht transkribiert (also alle Worte, die laut Wortzahl vom Sender aufgegeben wurden), sowie evtl. Hinzufügungen des Empfängers. Telegramm Paratext wird ignoriert.
* Sonderzeichen "+", "=" sind Satzzeichenäquivalente und werden transkribiert
* Telegrammadressen ("Musikedition Wien" --> anapher UE) sowohl des Senders als auch des Empfängers werden als address (inkl. addrlines) aufgefasst
* Einige gängige Abkürzungen, vgl. ID 17727: DL (Day Letter), NL (Night Letter), LC (Deferred Cable), NLT (Cable Night Letter)



### Diverses

* festgelegt wurde die Gender-schreibweise "Leser:innen"
* Bei Postkarten werden folgende Begriffe verwendet: recto (= p.1 Adressseite, zuerst angezeigt und codiert ca. von links oben nach rechts unten) und verso (= p.2 Rückseite).
* Unterstreichungen in Unterschriften werden stillschweigend ignoriert
* in dem seltenen Falle dass Zeichen in Typoskripten durch ähnliche Zeichen ersetzt werden (I für 1 oder o für 0) wird das inhaltlich richtige Zeichen transkribiert, nicht das Ersatzzeichen.
* datelines können prinzipiell mehrzeilig sein (dann enthalten sie lb elemente), anstatt mehrere dateline elemente zu benutzen.
* eine Kritzelei auf dem Brief: `<figure><desc>Bleistiftzeichnung von unbekannter Hand</desc></figure>` (20254)
* geschweifte Klammern werden IGNORIERT
* Generell gilt: wir geben wenn möglich Originalen den Vorzug gegenüber Kopien und Entwürfen. Gelegentlich weichen die verschiedenen Versionen ein und desselben Briefes/Dokumentes so voneinander ab, dass es sich lohnt mehrere Versionen wiederzugeben (z.B. 2806, 6553). In diesem Fall werden die Versionen als getrennte xml-Dateien (und in getrennten Ordnern) abgelegt, der Zusammenhang soll in den "Anmerkungen zum Brief" erläutert werden.


# KODIERUNG

### Entitäten (durch Registerfunktion)

* Datum: `<date when="1900-01-01"/>` [ediarum.Base]
* Personenname: `<persName key="person.2">Emil Hertzka</persName>` [ediarum.Base]
* Organisationsname: `<orgName key="org.3">Kolisch-Quartett</orgName>` [ediarum.Base]
* Ortsname: `<placeName key="place.1.1">Wien</placeName>` [ediarum.Base]     
* Werktitel: `<bibl sameAs="werke.31">Komm, Gott, Schöpfer, Heiliger Geist</bibl>` [ediarum.Base], bei umgangssprachlichen Werktiteleien "Dmoll Quartett", "Fismoll Quartett op. 10" umfasst das Element den gesamten, das Werk bezeichnenden Ausdruck
* es soll vermieden werden, dass ein Registertag innerhalb eines zusammengeschriebenen Wortes endet, in solchen Fällen umfasst der tag das gesamte Wort. (das gilt nicht für Bindestrich-Konstruktionen)
* Bei bearbeiteten Werken wird der eigentliche Titel getaggt, aber nicht die Fassungsbezeichnung (also: `<bibl sameAs="werke.17">Gurrelieder</bibl> Klavierauszug`). Es wird also in diesem Fall nur die Bearbeitung verlinkt, nicht die "Original" Version. (ein gutes Beispiel zum differenzieren ist 2254)
* Sachbegriffe:
* Wenn nicht der Name selbst im Text auftaucht, sondern ein Platzhalter ("Herr Direktor", "der Verlag") wird auf den betreffenden Registereintrag
über die "Anapher"-Funktion von Ediarum verwiesen `<rs @type="person" key="p_1538">` --> NUR das Hauptwort wird indexiert (meine **Frau**)
* Anapher Auszeichnung wird bei indirekten Personen-, Organisations- und Ortsangaben ("Herr Direktor", "mein Verlag", "in die Heimat") benutzt, SOFERN nicht zuvor schon die richtige Bezeichnung des Objekts aufgetaucht ist.
* Bei indirekter Nennung eines musikalischen/text-Werkes wird ebenfalls nur die erste Nennung im Brieftext ausgezeichnet ("mein Monodram", "meine symphonische Dichtung", "das Sextett", "das Werk", "das Textbuch", "die Stimmen")
* Bei Nennung eines konkreten Materials/Ereignisses ("ich sende ihnen die Stimmen", "Korrekturen", "Zustandekommen einer Aufführung") wird das Werk nur im Kommentar referenziert ("Max Marschalk bezieht sich auf <bibl>Arnold Schönberg, Harmonielehre</bibl>" o.ä.), weil Materiale/Ereignisse ja nicht selbst indexiert werden können; die entsprechende Nennung des Werks im Kommentar zählt NICHT als Erstnennung IM BRIEF, d.h. eine eventuell im Brief folgende "Anapher" wird einmalig ausgezeichnet.

### Hervorhebungen

* Fett: `<hi rendition="#b">` _[ediarum.Base]_
* Unterstrichen: `<hi rendition="#u">` _[ediarum.Base]_
* Oberstrichen: `<hi rendition="#o">`
* `<hi rendition="#u">Bläser-Partituren-Stimmen</hi>`_[ediarum.Base]_
* `<hi rendition="#uu">` _[ediarum.Base]_
* gepunktete Unterstreichung: `<hi rendition="#ud">` 
* strichlierte Unterstreichung: `<hi rendition="#uda">` 
* Einkreisungen: `rendition="#circle` 
* "Einkastelungen": `rendition="#rectangle`
* kursiv: `<hi rendition="#i">` _[ediarum.Base]_
* gesperrt: `<hi rendition="#g">` _[ediarum.Base]_
* hochgestellt: `<hi rendition="#sup>` _[ediarum.Base]_
* Anstreichung am Rand ohne spezifischen Ort: `<hi rendition="#mMM>` _[ediarum.Base]_ [das ist die Funktion per button, NICHT BENUTZEN!]
* Anstreichung links am Rand: `<p rendition="#ll">` --> "line left"
* Anstreichung rechts am Rand: `<p rendition="#lr">` --> "line right"
* Doppelte Anstreichung links am Rand: `<p rendition="#lll">` --> "line line left"
* Doppelte Anstreichung rechts am Rand: `<p rendition="#llr">` --> "line line right"

* Kombination mehrere Werte z.B.: `<hi rendition="#sup #u">`

### Streichungen

* Tilgung durch Streichung: `<del rendition="#s">` _[ediarum.Base]_
* Tilgung durch Überschreibung: `<del rendition="#ow">` _[ediarum.Base]_
* Tilgung durch Radieren: `<del rendition="#erased">` _[ediarum.Base]_ GIBT ES NICHT MEHR
* "Tilgung" durch Verschiebung an eine andere Position im Satz_ `<del rendition="#x">` --> gestrichen, stattdessen wird der ganze Zusammenhang mit der "überschreibung des ursprünglichen textes"-funktion ausgezeichnet, das macht die webansicht übersichtlicher.
* Alle graphischen Auszeichnungen sollten auch mit `@hand` ausgezeichnet werden können. (= das geschieht nur dann, wenn der betreffende Textteil EINDEUTIG nicht von Autorhand stammt)
* Abstreichungen längerer Textpassagen (im Sinne von "erledigt") werden mit `<metamark function="done" hand="#XXX" spanTo="xyz"> <anchor type="done" xmi:id="xyz">` ausgezeichnet _[ediarum.Base]_ (Sonderfunktionen/Textpassage erledigt (Streichung) --> markierter Textinhalt
* Abhakungen (Haken links &#9123;, Haken rechts &#9126;, normales Hackerl &#10003;) mittels `<metamark function="done" hand="#XXX">&#10003;</metamark>` _[ediarum.Base]_ --> an fixer Cursorposition
* wenn der gesamte Text mit "erl" o.ä. quer überschrieben ist, wird das nur in der Briefbeschreibung festgehalten, vgl. letter.6983 oder letter.253

```
<subst>
  <del rendition="#s">das</del> 
  <add place="superlinear">etwas</add>
</subst>
```
_[ediarum.Base]_

### Hinzufügungen

* Über der Zeile: `<add place="superlinear">` _[ediarum.Base]_
* Unter der Zeile: `<add place="sublinear">` _[ediarum.Base]_
* Innerhalb der Zeile: `<add place="intralinear">` _[ediarum.Base]_
* Rechts der Zeile: `<add place="right">` _[ediarum.Base]_
* Links der Zeile: `<add place="left">` _[ediarum.Base]_
* Über den ursprünglichen Text: `<add place="across">` _[ediarum.Base]_

* von addressee, person, unknown: `<add place="superlinear" hand="p_1234">` 

### Lesbarkeit

* `<unclear reason="illegible" cert="high|medium|low|unkown">` _[ediarum.Base]_
--> auch ein stamp kann unclear sein! vgl. ID 366

### Korrektur durch den Herausgeber

```
Korrektur eines sinnentstellenden Zeichens:
<choice>
   <sic>to</sic>
   <corr>too</corr>
</choice>
Streichung eines sinnentstellenden Zeichens (vgl. 7235):
<choice>
   <sic>6.</sic>
   <corr type="deleted"/>
</choice>

```
_[ediarum.Base]_


### Listen

* Über `@type` kann man steuern, ob die Liste mit Punkten, gezählt oder einfach ist.

`@rendition="simple|bulleted|numbered"`

```
<list rendition="simple">
  <item>I. 6 Klavierstücke</item>
  <item>II. Lied für Harm. Celesta u. Harfe</item>
  <item>III. Pierrot lunaire.</item>
</list>
```
### Überschrift

* `<head>`

### horizontale Trennlinie
* `<milestone unit="section" rendition="#hr"/>` _[ediarum.Base]_


### Einbindung der Musiknotationen als Bilder [VERTAGT]

* in der Regel bastelt Jannik ein MEI, wenn nicht:
```
<figure hand="p_1234" facs="1914_06_03_23854/note_example/note_example1.jpg">
  <figDesc>Notenbeispiel</figDesc>
</figure>
```
_[ediarum.Base]_

### Einbindung der Digitalisate

* `@start` referenziert auf das `<pb n="1" xml:id="page.1"/>`
* `@url` Dateiname des Digitalisats

```
<facsimile>
  <surface start="#page.1">
    <graphic url="1913_07_08_6852_1.jpg" xml:id="IMG.1"/>
  </surface>
  <surface start="#page.2">
    <graphic url="1913_07_08_6852_2.jpg" xml:id="IMG.2"/>
  </surface>
  <surface start="#page.3">
    <graphic url="1913_07_08_6852_3.jpg" xml:id="IMG.3"/>
  </surface>
  <surface start="#page.4">
    <graphic url="1913_07_08_6852_4.jpg" xml:id="IMG.4"/>
  </surface>
  <surface start="#page.5">
    <graphic url="1913_07_08_6852_5.jpg" xml:id="IMG.5"/>
  </surface>
</facsimile>
```
### Seiten und Zeilenumbruch

* @n Seitenanzahl

`<pb n="1" xml:id="p.1"/>`

`<lb/>` _[ediarum.Base]_

Abtrennung im Wort mit Abtrennungszeichen: `<g ref="#typoHyphen"/><lb break="no"/>` _[ediarum.Base]_
Abtrennung im Wort ohne Abtrennungszeichen: `<lb break="no"/>` _[ediarum.Base]_
Abtrennung im Wort mit Abtrennungszeichen beim Seitenumbruch: `<g ref="typoHyphen"/><pb n="2" xml:id="p.2" break="no"/>`

### supplied

* `<supplied cert="high">mö</supplied>chte.` _[ediarum.Base]_
* `<supplied>[...]</supplied>`

### Gaps

chars, words, lines, pages
* Lochung, Ausriss: `<gap reason="lost" quantity="2" unit="chars"/>` _[ediarum.Base]_
* Durchstreichung, Text darunter unleserlich: `<del rendition="#s"><gap reason="illegible" quantity="2" unit="chars"/></del>` _[ediarum.Base]_
* Durchstreichung, Text darunter unklar: `<del rendition="#s"><unclear reason="illegible">`
* !`<gap>` wird nur verwendet, wenn es absolut keine Anhaltspunkte für `<supplied>` gibt!
* bis zur Auflösung der Stenographierten Schrift steht als Platzhalter: `<gap reason="steno"/>`

### Abkürzungen

Liste: 
* ASCC ASC Briefdatenbank
* ASCI ASC Bilddatenbank

Auflösung:

`<choice>`
     `<abbr>P.T.</abbr>`
     `<expan>pleno titulo</expan>`
`</choice>`
_[ediarum.Base]_

### Normalisierte Schreibung

`<choice>`
  `<orig>Clar.</orig>`
  `<reg>Klarinette</reg>`
`</choice>`

_[ediarum.Base]_
 Unterführungszeichen:

```
<ellipsis>
   <metamark function="ellipsis">&#12291;</metamark>
   <supplied>Kronen</supplied>
</ellipsis>
```


_[ediarum.Base]_

### Position
Mit @rendition kann jedes Element links, rechts oder in der Mitte zentriert werden. 
* zentriert: `<p rendition="#c">` _[ediarum.Base]_
* rechts: `<p rendition="#r">` _[ediarum.Base]_
* links: `<p rendition="#l">` _[ediarum.Base]_


### Stempel und Briefköpfe


* `<stamp sameAs="stamp.1">` für Adressstempel und Briefköpfe gemäß Stempelregister
* Autorergänzungen innerhalb eines `<stamp>` = `<seg hand="#author">`
* stamp und dateline/address schliessen einander aus. wenn wie bei stamp.49 u.a. ein vorgedrucktes "Wien" auf der rechten Seite steht, dann wird das dort jeweils eingetragene Datum als seg @hand="#author" im stamp behandelt.
* Wenn ein Teil eines stamps durch Lochung o.ä. fehlt, dann sollte der fehlende Textabschnitt mit `<supplied>` ergänzt werden (letter.17803). Wenn ein Stempel nur "schlecht abdruckt" und Buchstaben fehlen, dann darf ohne supplied der ganze Text transkribiert werden (letter.7048, 7704)

### Opener 

* Bei   der   Kodierung   von   Adressen   werden   im   Brieftext   die   Elemente `<address>`   und   `<addressline>`  verwendet   (bei   den   Stempeln/Vordrucken vorerst nicht!)
* addresslines sind prinzipiell als Zeilen aufzufassen (d.h. sie ersetzen lb); ES SEI DENN eine einzige Sinneinheit in der Adresse ist auf mehrere Zeilen verteilt (Bsp.: `<addrLine><persName>Arnold<lb/>Schönberg</persName></addrLine>`)
* Bei Adressen mit mehreren Ortsangaben wird nur die genaueste Angabe mit dem Ortsregister verknüpft. (Sonderfall: Wenn es einen Hausnamen wie "Villa Stresa" gibt, aber keine Hausnummer, liegt der Link auf der Villa.)
* `<salute>` als Begrüßung steht _zwischen _`<opener>` und dem ersten `<p>`. Wenn Brieftext ohne Zeilenumbruch an die Anrede anschließt, den ersten Absatz `<p>` mit dem Attribut `@rendition = „#inline“` versehen. 

### Closer

* `<salute>` als Verabschiedung steht _im _`<closer>`. Zeilenumbrüche explizit mittels `<lb/>` kodieren. Wenn   der   `<closer>`   ohne   Umbruch   an   den   vorhergehenden   Brieftext
anschließt,   den   `<closer>`   mit   dem   Attribut   `@rendition   =   „#inline“`versehen.
* Unterschrift `<signed>` (**ausschließlich** handgeschriebene Unterschriften/Paraphen) _[ediarum.Base]_ anschließender Zeilenumbruch manuell
* nach TEI soll der closer strenggenommen EXKLUSIV die closer-Elemente (salute, signed, dateline etc.)  enthalten, ist also strukturell nicht zwingend mit dem letzten "Absatz" eines Briefes identisch!
--> wir weichen diese Regel etwas auf: Der Closer kann mitten im Absatz, aber niemals mitten im Satz beginnen (Ausnahme: wenn der Brief überhaupt nur 1 Satz enthält, darf der closer ausnahmsweise im Satz beginnen). Sofern die salute-Formel nahtlos aus einem Satz hervorgeht ("Ich bitte Sie um eine baldige Antwort, danke Ihnen vielmals und grüße aufs herzlichste, Ihr...") beginnt der closer mit dem Anfang des Satzes; zwischen dem beginn von closer und dem beginn von salute gibt es also "freien" Text. (Bspw. würde man dann in ID 21764 den closer früher beginnen lassen)
* P. S. `<postscript>`_[ediarum.Base]_ postscripta sind in erster Linie "vergessene" Textteile von Autorhand, nach der Unterschrift angefügt (unabhängig davon, ob "P.S." explizit dabeisteht), als note wird entweder eine Anmerkung kodiert, die sich  auf eine präzise Textstelle bezieht oder ist eine Notiz ohne expliziten Mitteilungscharakter. (d.h. zur Unterscheidung zwischen postscriptum und Randnotiz kann u.a. der Adressat herangezogen werden: wenn sich der Text nicht an den Briefadressaten richtet, kann sie auch kein postskriptum sein)
* größere Textpassagen nach dem eigentlichen Briefende, die aus diversen Gründen keine Postscripta sind, werden als div type="appendix" ausgezeichnet (bspw. Tabellen etc.). diese Appendix-Division ist kein Kind von div type="letter", sondern ihm nachgeordnet.
* Angaben über eventuelle Beilagen/Anhänge (bspw. "2 Beilagen") werden ohne spezifische Auszeichnung im closer untergebracht.

### 2 Briefe in einem Dokument
* angeklebte, Entwurf auf Rückseite wird normalerweise getrennt in 2 Dokumente, ggf. auch neue `<div>` möglich _[ediarum.Base]_


### mehrere Schreibakte, mehrere AutorInnen
* in der `<div type="letter">` werden weitere div-Elemente eingefügt: `<div type="writingSession" n="1">`, `<div type="writingSession" n="2">` etc. (Bsp. ID 6564)
* Falls sich einzelne Briefteile klar den verschiedenen Schreiberhänden zuordnen lassen, wird das im @hand attribut festgehalten: "#pers.xxxx" steht für eine genau bestimmte Person, "#author" kann im Falle der UE eine/n unbestimmte/n mitarbeiterIn meinen.
* wenn alle Briefteile dem Briefautor zugeordnet werden können, braucht kein @hand Attribut zu stehen.
* gelegentlich gibt es am Ende eines Briefes handschriftliche Grüße von fremder Hand, auch diese werden als writingsessions ausgezeichnet und ggf. mit signed/salute etc. versehen.


### Header

* titleStmt 
Brieftitel, Projektteam
```
<title>Arnold Schönberg an Universal-Edition, 8. Juli 1913</title>
    <respStmt>
          <persName>
              <forename>Therese</forename>
              <surname>Muxeneder</surname>
           </persName>
           <resp>
               <term>Projektleitung</term>
               <term>Herausgeberschaft</term>
           </resp>
      </respStmt>
```

* publicationStmt
```
<publisher ref="http://d-nb.info/gnd/10000022-8">Arnold Schönberg Center</publisher>
<pubPlace>Wien</pubPlace>
<publisher ref="http://d-nb.info/gnd/10060012-8">Wissenschaftszentrum Arnold Schönberg und die Wiener Schule an der Universität für Musik und            darstellende Kunst Wien</publisher>
<availability>
    <licence target="https://creativecommons.org/licenses/by-nc-sa/4.0/">Attribution-ShareAlike 4.0 International (CC BY-NC-SA) 4.0)</licence>
</availability>

```
* seriesStmt
```

<title>The Correspondence between Arnold Schönberg and his Publishers Universal-Edition and Verlag Dreililien. A Critical Hybrid Edition</title>
    <editor>Therese Muxeneder</editor>
    <editor>Katharina Bleier</editor>
```
* msDesc

```
<msIdentifier>
   <settlement><placeName key="place.15.12">Washington, D.C.</settlement>
   <institution ref="http://d-nb.info/gnd/35626-8">The Library of Congress</institution>
   <repository>Music Division</repository>
   <collection>Arnold Schoenberg Collection</collection>
   <altIdentifier>
      <settlement key="place.9.11"><placeName>Wien</placeName></settlement>
      <institution>Arnold Schönberg Center</institution>
      <idno type="signature">ASCC 23854</idno>
   </altIdentifier>
</msIdentifier>
 ```              
<sourceDesc>
<listWit><witness><!-- [Kurztitel] + Zoterolink --></witness></listWit></sourceDesc>
* !keine Seitenangaben bei witness!

* Kategorisierung Korrespondenzstück
Brief, Telegramm, Karte, Ansichtskarte, Postkarte, Visitenkarte, Vertrag, Prospekt, Rechnungsdokument, Liste, Dokument (als allgemeinen Tag, vgl. 7447);
außerdem wird eingeteilt in Original (default ohne Auszeichnung) Kopie, Entwurf.
```
<textClass>
   <keywords>
      <term>Brief</term>
      <term>Kopie</term>
   </keywords>
</textClass>
```

### Stellenkommentar

`<seg type="comment>
    <orig>Ich bin die auserwählte Passage im Originaltext</orig>
    <note xml:id="xxx"><ref target=url"<Korrekturabzug (Probeseite)</ref> von S. 4 (T. 5–12) und du bist meine Sachanmerkung!</note>
 </seg>` _[ediarum.Base]_
`<seg type="comment">
                        <orig>Handbibliothek</orig><note xml:id="nmp5_g4w_3tb">Für Schönbergs
                            &#8222;Privatkurs über musiktheoretische Fächer beziehungsweise über
                            Kompositionslehre&#8220; vgl. Karl von Wiener an Arnold Schönberg, 10. September 1910 (<ref
                                target="http://archive.schoenberg.at/letters/letters.php?id_letters=20933&amp;action=view&amp;sortieren=id%20DESC&amp;vonBis=0-19"
                                >ASCC 20933</ref>); Sendung der nicht erhaltenen Liste Schönbergs
                            ca. 20. Februar 1911, vgl. <ref ASUE>Arnold Schönberg an Universal-Edition, Datum</ref>; Nachfrage des Erhalts 21. Februar 1911, vgl. <ref ASUE>Arnold Schönberg an Universal-Edition, Datum</ref>.</note></seg>`

* MERKE:

Wenn im Kommentar ein Dokument mit ASCC oder ASCI referenziert wird, wird erst der Name des Dokuments angegeben, und dann die Signatur IN KLAMMERN MIT LINK. also: "Programm, 25. Mai 1975 (<ref>ASCI 12345</ref>)

Wenn ein "interner Brief" oder ein Dokument im Sek Korp. referenziert wird, wird keine ASCC angegeben und das <ref> liegt auf dem Namen.

Wenn ein externes (= nicht ASC) Dokument verlinkt wird, liegt das <ref> ebenfalls auf dem Namen.

### Sonstiges

# KOMMENTAR

* Personen, Werke, Orte und Organisationen im Kommentar und im Register werden (nach aktuellem Stand) nicht ausgezeichnet, wenn sie keinen Registereintrag haben.
* Publikationen, von denen ein Exemplar im Nachlass liegt und auf dieses verwiesen werden kann, werden NICHT in der zotero-Bibliographie erfasst. Dort werden also nur solche Publikationen verzeichnet, die NICHT im Nachlass liegen. Der Titel der Publikation wird im Kommentar festgehalten.
* ACHTUNG: in der Bibliotheksdatenbank sind i.d.R. Aufsätze, nicht ganze Zeitschriften u.ä. verzeichnet, deshalb Gesamtpublikationen (e.g. Jahrbuch 1926, Specht 1911) ins Zotero unter Angabe der Nachlass-Signaturen ("Exemplar aus dem Schönberg-Nachlass BOOK F11, c.1") ggf. ohne link.

### Datumsangaben

* Kodierung direkt im Brieftext mit `<date>`, Zusatzinformationen ggf. im Kommentar. Ausnahmen ([„heute“]) werden nicht ausgezeichnet.
* Umschreibungen für Zeiträume, die nicht auf einen Tag, Monat oder ein Jahr Bezug nehmen ("Anfang 1930", "2. Quartal", "20er Jahre") werden nicht genau wiedergegeben, sondern jeweils nur die ausgeschriebene Jahreszahl
* Erschließung von Zeiträumen/Daten durch Briefe oder andere Quellen:
"Also Sie sind wieder in Wien" -->
"Plan Rückkehr nach Wien: Alexander Zemlinsky an Arnold Schönberg, 23. Juni 1903 (<ref>ASCC 18666</ref>); erster Brief aus Wien: Arnold Schönberg an Heinrich Schenker, 15. September 1903 (<ref>ASCC 6610</ref>)."

Kommentare:
1)	Die Quellenangabe ist der einzige Inhalt des Kommentars, deshalb steht sie nicht in Klammern.
2)	Die Quellenangabe ist Ergänzung zu einem ausführlicheren Kommentar, deshalb steht sie in Klammern.

Kommentare die ein Konzertprogramm enthalten (Radiosendung, Plattenaufnahme, Konzert)
Erste Zeile: Datum, Stadt, genauer Ort, Veranstalter, Titel, Plattennummer, Radiosender nach Bedarf
Zweite Zeile: Komponist, Werk
Dritte Zeile: Ausführende (Quelle der angegebenen Daten).
Vierte Zeile: Quelle [die Quelle ist ENTWEDER ein Zotero-Eintrag ODER ein Link in die ASC DB. In letzterem Fall wird ein „Kurzname“ vergeben (nach dem Motto: „Portrait von“/“Programm“/“Aufnahme“)]



### Konzerte/Veranstaltungen

* Das vollständige Programm (inkl. etwaiger außermusikalischer Beiträge wie Lyrik oder Fachvorträge) soll dann wiedergegeben werden, wenn Schönberg aufgeführt wurde und/oder das Konzertprogramm im Brief diskutiert wird. Ansonsten reicht die Angabe von Ort/Datum/Veranstalter etc.; (?) = unsichere Angabe. Schreibweise von Namen und Werken folgt in der Schreibung 1. dem Register, wenn nicht im Register dann 2. GND/VIAF (Personen) MGG (Werke), wenn dort auch nicht vorhanden dann 3. dem Programm.

Bsp:
```
<p>11. Februar 1904, Wien, Festsaal des Niederösterreichischen Gewerbevereins, Ansorge-Verein, II. Vereinskonzert</p>
<p><bibl sameAs="werke.xy>Arnold Schönberg, Sechs Lieder für eine mittlere Singstimme und Klavier op. 3</bibl>: Wie Georg von Frundsberg von sich selber sang op. 3/1 (UA), Warnung op. 3/3 (UA), Hochzeitslied op. 3/4 (UA), Geübtes Herz op. 3/5 (UA)</p>
<p>Arnold Schönberg, Vier Lieder für eine Singstimme und Klavier op. 2: Erwartung op. 2/1 (UA), Schenk mir deinen goldenen Kamm op. 2/2 (UA)</p>
<p>Walter Pieau, Bariton; Alexander Zemlinsky, Klavier; Oskar C. Posa, Klavier; Gustav Grube, Klavier (Rathgeber-Heitler 2017, S. 421-422).</p>

...
<p>Marcel Darrieux, Violine; R. Serret, Violine; Alexandre Roëlens, Viola; Marcel Frécheville, Violoncello [...]</p>

<p>Waldemar Meyer-Quartett (Waldemar Meyer, Violine; Max Heinecke, Violine; Berthold Heinze, Viola; Albrecht Löffler, Violoncello); Willibald Wagner, Viola; Max Schulz-Fürstenberg, Violoncello</p>

<p>6. März 1914, Leipzig, Alberthalle</p>
<p>Arnold Schönberg, Gurre-Lieder</p>
<p>Martha Winternitz-Dorda, Tove; Marya Freund, Waldtaube; Alfred Boruttau, Klaus-Narr; Hans Nachod, Waldemar; Albertine Zehme, Sprecherin; Winderstein-Orchester; Leipziger Männerchor; Leipziger Singakademie; Arnold Schönberg, Dirigent (Unger 1914, S. 61).</p>

<p>15. Februar 1933, Wien, Wiener Konzerthaus, Mittlerer Konzerthaussaal [Angaben zum Saal optional]</p>
<p>Arnold Schönberg, Stil und Gedanke oder neue und veraltete Musik (Neue Freie Presse 1933 [zotero]; <ref target=“http://archive.schoenberg.at/resources/pages/view.php?ref=13264&search=basicyear%3A1933%2C+basicmonth%3A02&order_by=relevance&offset=0&restypes=12&starsearch=&archive=0&per_page=48&default_sort_direction=DESC&sort=DESC&context=Root&k=&curpos=&go=previous&“>Kalendereintrag Schönbergs</ref>)</p>
<p>Hans Meier, Vortrag</p>

Radiosendung:
<p>17. Oktober 1930, 21.15 [Zeitpunkt sendungsbeginn], Wien</p>
<p>Paul Stefan, Arnold Schönberg und sein Werk</p>

<p>17. Oktober 1930, 21.30 [Zeitpunkt sendungsbeginn], Wien, [ggf. Ort/Sendesaal] Orchesterkonzert der Wiener Philharmoniker</p>
<p>Arnold Schönberg, Verklärte Nacht op. 4 (Bearbeitung für Streichorchester)</p> [...]
<p>Anna Maria Topitz, Gesang [...] [zotero: Radio Wien 1930].<p/>

Varianten:

noch nicht gesicherte Planung: "Realisiert: 25. Jänner 1920 [Konzertprogramm]"
indirekte Nennung (z.B. "das sind ja glänzende Kritiken"): "Max Marschalk bezieht sich auf 25. Jänner 1920 [Konzertprogramm]"

```
* Bei Werkangaben werden KomponistIn und Werk BEIDE im Werkelement zusammengefasst, nicht getrennt ausgezeichnet:
`<bibl sameAs="werke.5">Arnold Schönberg, Pelleas und Melisande op. 5</bibl>`

* Frage: wenn es für einen Sachverhalt (wie z. B. ein Konzert) mehrere Quellen gibt, sollen immer ALLE wiedergegeben werden oder können wir nach einer Regel priorisieren? --> i.d.R. reicht eine Quelle, bevorzugt solche die im Nachlass liegen.


Programmzettel verlinken `Programm, 25. Jänner 1905 (<ref
                                    target="http://archive.schoenberg.at/resources/pages/view.php?search=pelleas&amp;k=&amp;modal=&amp;display=thumbs&amp;order_by=relevance&amp;offset=0&amp;per_page=48&amp;archive=&amp;sort=DESC&amp;restypes=1%2C2%2C5%2C6%2C7%2C8%2C9%2C12&amp;recentdaylimit=&amp;foredit=&amp;noreload=true&amp;access=&amp;ref=4893"
                                    >ASCI 4893</ref>)`; Ankündigungen/Nachberichte in Zeitschriften in Zotero aufnehmen.


Bei Wiederholungen des Konzerts Programm nur einmal angeben mit allen Daten in der ersten Zeile ("6. Oktober 1932, 7. Oktober 1932")

wir hatten mal den Fall dass hinter den Interpreten noch das jeweils gemeinte werk angegeben werden muss (bsp.: "Otto Klemperer, Dirigent (Brahms); Arnold Schönberg, Dirigent (Schönberg)"; bspw. ID 7248) --> brauchen wir nicht, geht aus kontext hervor.

### Material

Bsp:
Arnold Schönberg, Pelleas und Melisande op. 5 [wenn nicht aus Kontext zu erschliessen], Erstdruck der Partitur, 1. Ausgabe (ASGA B 20, Quelle Ea). Erscheinungsdatum Restauflage: 4. Oktober 1910.

"Nachgewiesene Quellen:
Partiturreinschrift, autograph ([ASGA B 10, Quelle C](https://archive2.schoenberg.at/compositions/quellen_einzelansicht.php?id_quelle=571&werke_id=223&id_gatt=&id_untergatt=&herkunft=allewerke))
Partiturabschrift, möglicherweise autograph; zugleich Autographiervorlage für den Erstdruck, verschollen ([ASGA B 10, Quelle G*](https://archive2.schoenberg.at/compositions/quellen_einzelansicht.php?id_quelle=575&werke_id=223&id_gatt=&id_untergatt=&herkunft=allewerke)).
Weitere Quellen:
Partiturabschrift (nicht in GA, unsicher)
Partiturabschrift (nicht in GA, unsicher)"

`<seg type="comment">
    <orig>Partitur</orig>
    <note xml:id="nnly_qsv_3tb">Erstdruck der Partitur, 1. Ausgabe (
        <ref target="http://archive.schoenberg.at/compositions/quellen_einzelansicht.php?id_quelle=1150&amp;werke_id=404&amp;id_gatt=&amp;id_untergatt=&amp;herkunft=allewerke">
            ASGA B 20, Quelle Ea</ref>). Erscheinungsdatum Restauflage: 4. Oktober 1910 (Buchon 2015, S. ##).
    </note>
</seg>
`

* NB: Die GA-Quellenangabe in Klammern für eine Schönberg-Quelle bekommt keinen eigenen Zotero-link, sondern gehört semantisch quasi zum Name der Quelle.

`
Arnold Schönberg, Vier Stücke für gemischten Chor op. 27: Unentrinnbar op. 27/1, Reinschrift. Stichvorlage für den Originaldruck (ASGA B 18/2, Quelle C).
`
* Fotos:
`Portrait, aufgenommen von Man Ray, 1927 (<ref target=“http://archive.schoenberg.at/resources/pages/view.php?search=man+ray&k=&modal=&display=thumbs&order_by=relevance&offset=0&per_page=48&archive=0&sort=DESC&restypes=&recentdaylimit=&foredit=&noreload=true&access=&ref=2862“>ASCI 2862</ref>).`

* Im Falle von Büchern, die in Schönbergs Bibliothek zu finden sind, soll darauf auch im Kommentar hingewiesen werden: z.B. "Loewe 1926, BOOK L32." in ASCC 20229.



* Notenausgaben von Fremdwerken werden weder im Werkregister, noch im Zotero erfasst. Nur falls es sich um ein konkretes Exemplar aus der Schönberg Nachlassbibliothek handelt, geben wir die ASC ID im Kommentar an:
`Alban Berg, Symphonische Stücke aus der Oper Lulu: nach den Tragödien "Erdgeist" und "Büchse der Pandora" von Frank Wedekind, PM/lg 2.` (vgl. 20242, 2543)

* Angaben zum Erscheinungsdatum NUR wenn unmittelbar relevant.

* Plattenaufnahmen:

`<p>9. April 1932, Philadelphia, Metropolitan Opera House, RCA DM 127</p>
<p>[Programm analog]</p>
<p>[Aufführende] (<ref target="xyxyxyy">Aufnahme ASCID (?) 1763</ref>).</p>`

* Quellenangaben enthalten den Kurztitel inklusive Zoterolink, und eine Seitenangabe sofern es sich nicht um Zeitungsartikel handelt (deren Seitenangabe bereits im zotero gelistet ist)
* Zeitungsartikel, die keinen Zoteroeintrag haben (weil sie im Nachlass liegen), werden entsprechend dem Schema "Zeitungsname, Datum" benannt (es sei denn, sie werden bündelweise angesprochen: "Rezensionen aus dem Schönberg-Nachlass" (mit link zur Bib-Datenbank) o.ä.).


### Briefe

* Briefbeilagen kommen als XML in den Sekundärkorpus, sofern sie in der ASC briefdatenbank mit URN ansteuerbar sind.
* erwähnte verschollene Briefbeilagen, kriegen den Kommentar "Nicht nachweisbar" "ich erhielt beiliegenden Brief"
* erwähnte Briefquellen, die keine Beilagen sind, werden verlinkt/kommentiert "ich erhielt ein Schreiben von Herrn X (link)"
* erwähnte verschollene Briefquellen, die keine Beilagen sind, kriegen keinen Kommentar "ich erhielt ein Schreiben von Herrn X"
* Quellen, deren Existenz nicht gesichert ist, kriegen keinen Kommentar "an Fried zu schreiben kann nicht schaden"
* Quellen, die zwar Beilagen aber nicht in der ASC Briefdatenbank sind, sind keine Sekundärkorpusdokumente, haben kein XML und können nicht direkt eingebunden werden, sondern nur kommentarmässig verlinkt.
* als "Anmerkung zum Brief" wird mit "Beilage: XXX" auf Sekundärdokumente verwiesen und mit "Beilage zu XXX" umgekehrt.
* Ob nicht-Brief-Beilagen auch in dieser Form in den Metadaten erläutert werden oder nur direkt aus dem Text verlinkt, ist noch unklar.


### Externe Briefe


Bsp:
` <ref busoni digital>Arnold Schönberg an Ferruccio Busoni, 1. April 1920</ref> (<ref ASC>ASCC 1234</ref>)`
--> (ASC pflegt irgendwann Busoni Briefe in ASC DB ein, dann müssen wir nur auf die DB verweisen, bis dahin so wie hier angegeben.)


### Sprache/Formulierungen

* Genitiv im Zweifelsfall immer mit -s nicht -es (Briefs, Werks anstatt Briefes, Werkes)
* eckige Auslassungs-Klammern "[...]" werden nur bei Auslassungen INNERHALB eines Zitates gesetzt, nicht am Anfang oder am Ende eines Zitats
* Monate und Jahreszahlen werden im Kommentar immer vollständig ausgeschrieben, z. B. 
„3. April 1911“ statt 3.4.11, auch „1914–1924“ statt „1914-24“.
* Seitenzahlen: S. 241–244 [nicht 241–44].
* Kommentare enden stets mit Punkt. ACHTUNG; 18.4.2024 der letzte Punkt im Kommentar wird jetzt per script eingefügt, d.h. im XML muss er nicht mehr gesetzt werden.
* Formulierungsvorschläge: "Nicht ermittelt." (Events, wenn unsicher); "Nicht nachweisbar" (Events, Quellen/Dokumente wenn nicht existent); "Nicht identifiziert." (Personen); "unsicher" (Identität zweier Quellen); "nicht in GA"
* "Arnold Schönberg bezieht sich auf die <bibl>Harmonielehre</bibl>."
* Bei unsicheren Zuschreibungen formuliert Weber im Zemlinsky BW: "Vielleicht Edward Falk, ein Quartettgenosse Schönbergs."
* Bei Brandt die Formulierung: "Näheres nicht ermittelt." --> dann braucht man keinen Kommentar
* Werke mit Fassungen: "Verklärte Nacht op. 4, Einrichtung für Streichorchester (1917)" --> siehe ASW
* bei geplanten AS konzerten, bei denen es dann doch nicht dazu kam: "datum, ort, veranstalter. Keine Aufführung eines Schönberg-Werks."
* mehrere Quellen in der Klammer werden mit semikolon getrennt
* Autor und Bearbeiter werden mit "/" getrennt: "Johann Sebastian Bach/Arnold Schönberg, Präludium und Fuge in Es-Dur für Orgel BWV 552"
* P: Standardformat für Musikwerke: "Sinfonie Nr. 1 op. 1", opus ODER köchel/WAB/etc., keine Tonartenangabe. Zahlen werden ausgeschrieben (Vier Lieder, nicht 4 Lieder)
* P: werden ausländische Namen übersetzt: Stockholmer Konzertgesellschaft oder Konsertföreningens orkester? => siehe GND, wenn dort kein Eintrag nach Programm richten
* Namen werden grundsätzlich ausgeschrieben, bei Mehrfachnennung reicht Nachname. (das gilt nicht für Brieftitel, die stets den vollen Namen enthalten)

# SEKUNDÄRKORPUS VERTAGT

* wir müssen eine eigene Session zum Thema Sekundärkorpus machen
* manche von diesen Textarten passen ggf. in die Brieflogik, d.h. der Header kann mehr oder weniger unverändert bleiben. für andere Dokumente muss der Header (möglichst minimalistisch) angepasst werden.
* in der sourceDesc müssen wir eine Lösung finden für Dokumente, die keine ASCC ID haben.

# REGISTER

* gemäß der Praxis in den anderen BWS Bänden beginnen die bio-Texte im Personenregister mit dem Namen der Person (vgl: "Herzka, Emil --> war 1893..."); d.h. der erste Satz ist quasi unvollständig

# Vermischtes

* die seltene Abkürzung "pto." steht vermutlich für "praeterito", also "im Vergangenen". Belegt ist dieser Ausdruck zwar nur im Zusammenhang mit Jahren (" p. a." für praeterito anno), aber sehr wahrscheinlich funktioniert das für Monate analog.

# Lesefassung

* Randanstreichung wird unterstreichung