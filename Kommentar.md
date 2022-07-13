### Datumsangaben

* Kodierung direkt im Brieftext mit `<date>`, Zusatzinformationen ggf. im Kommentar. Ausnahmen ([„heute“]) werden nicht ausgezeichnet.
* Erschließung von Zeiträumen/Daten durch Briefe oder andere Quellen:
"Also Sie sind wieder in Wien" -->
"Plan Rückkehr nach Wien: 23. Juni 1903 (ASCC 18666); erster Brief aus Wien: 15. September 1903 (ASCC 6610)."




### Konzerte/Veranstaltungen

* Das vollständige Programm soll dann wiedergegeben werden, wenn Schönberg aufgeführt wurde und/oder das Konzertprogramm im Brief diskutiert wird. Ansonsten reicht die Angabe von Ort/Datum/Veranstalter etc.; (?) = unsichere Angabe. Schreibweise von Namen und Werken folgt in der Schreibung 1. dem Register, wenn nicht im Register dann 2. GND/VIAF, wenn dort auch nicht vorhanden dann 3. dem Programm.

Bsp:
```
<p>11. Februar 1904, Wien, Festsaal des Niederösterreichischen Gewerbevereins, Ansorge-Verein, II. Vereinskonzert</p>
<p>Arnold Schönberg, Sechs Lieder für eine mittlere Singstimme und Klavier op. 3:
Wie Georg von Frundsberg von sich selber sang op. 3/1 (UA), Warnung op. 3/3 (UA), Hochzeitslied op. 3/4 (UA), Geübtes Herz op. 3/5 (UA)</p>
<p>Arnold Schönberg, Vier Lieder für eine Singstimme und Klavier op. 2:
Erwartung op. 2/1 (UA), Schenk mir deinen goldenen Kamm op. 2/2 (UA)</p>
<p>Walter Pieau, Bariton; Alexander Zemlinsky, Klavier; Oskar C. Posa, Klavier; Gustav Grube, Klavier (Rathgeber-Heitler 2017, S. 421-422.)</p>

...
<p>Marcel Darrieux, Violine; R. Serret, Violine; Alexandre Roëlens, Viola; Marcel Frécheville, Violoncello [...]</p>

<p>6. März 1914, Leipzig, Alberthalle</p>
<p>Arnold Schönberg, Gurre-Lieder</p>
<p>Martha Winternitz-Dorda, Tove; Marya Freund, Waldtaube; Alfred Boruttau, Klaus-Narr; Hans Nachod, Waldemar; Albertine Zehme, Sprecherin; Winderstein-Orchester; Leipziger Männerchor; Leipziger Singakademie; Arnold Schönberg, Dirigent (Unger 1914, S. 61.)</p>

<p>15. Februar 1933, Wien, Wiener Konzerthaus, Mittlerer Konzerthaussaal</p>
<p>Arnold Schönberg, Stil und Gedanke oder neue und veraltete Musik (Neue Freie Presse 1933 [zotero]; <ref target=“http://archive.schoenberg.at/resources/pages/view.php?ref=13264&search=basicyear%3A1933%2C+basicmonth%3A02&order_by=relevance&offset=0&restypes=12&starsearch=&archive=0&per_page=48&default_sort_direction=DESC&sort=DESC&context=Root&k=&curpos=&go=previous&“>Kalendereintrag Schönbergs</ref>)</p>
<p>Hans Meier, Vortrag</p>

Radiosendung: <p>18. Mai 1934, 22.45-23.15, Radiojournal (Prager Tagblatt 1934)</p>


```



Programmzettel direkt verlinken ("Konzertprogramm"); Ankündigungen/Nachberichte in Zeitschriften in Zotero aufnehmen.


Bei Wiederholungen des Konzerts Programm nur einmal angeben mit allen Daten in der ersten Zeile ("6. Oktober 1932, 7. Oktober 1932")

### Material

Bsp:
Erstdruck der Partitur, 1. Ausgabe (GA B 20, Quelle Ea). Erscheinungsdatum Restauflage: 4. Oktober 1910.

`<seg type="comment">
    <orig>Partitur</orig>
    <note xml:id="nnly_qsv_3tb">
        <ref target="http://archive.schoenberg.at/compositions/quellen_einzelansicht.php?id_quelle=1150&amp;werke_id=404&amp;id_gatt=&amp;id_untergatt=&amp;herkunft=allewerke">
            Erstdruck der Partitur, 1. Ausgabe (GA B 20, Quelle Ea)
        </ref>. Erscheinungsdatum Restauflage: 4. Oktober 1910 (Buchon 2015, S. ##).
    </note>
</seg>
`

`
Vier Stücke für gemischten Chor op. 27:
Unentrinnbar op. 27/1, Reinschrift. Stichvorlage für den Originaldruck (GA B 18/2, Quelle C) 
`

`<ref target=“http://archive.schoenberg.at/resources/pages/view.php?search=man+ray&k=&modal=&display=thumbs&order_by=relevance&offset=0&per_page=48&archive=0&sort=DESC&restypes=&recentdaylimit=&foredit=&noreload=true&access=&ref=2862“>Portrait</ref>, aufgenommen von Man Ray 1927.`

* Angaben zum Erscheinungsdatum NUR wenn unmittelbar relevant.
[P: wie wird mit Plattenaufnahmen verfahren? vgl. 17375] => in Kommentar angeben

* Im Falle von Büchern, die in Schönbergs Bibliothek zu finden sind, soll darauf auch im Kommentar hingewiesen werden? z.B. Loewe 1926 [BOOK L32] in ASCC 20229.

### Externe Briefe

Bsp:
` Arnold Schönberg an Ferruccio Busoni, 1. April 1920 (<ref @target="link">ASCC 1234</ref>)`
* bei "externen" externen Briefen kann der link auch direkt auf "X an Y, 1.1.1901" liegen

### Sprache/Formulierungen

* Der Inhalt von Aufsätzen und Kritiken etc. wird im Präsens referiert („Richard Batka bespricht das Konzert negativ ..." (Neue Freie Presse 1913)")
[P: bei der Schilderung von Vorzeitigkeit kommt man hier schnell in Schwierigkeiten, womöglich müssen wir flexibler sein...]
* Monate und Jahreszahlen werden im Kommentar immer vollständig ausgeschrieben, z. B. 
„3. April 1911“ statt 3.4.11, auch „1914–1924“ statt „1914-24“.
* Seitenzahlen: S. 241–244 [nicht 241–44].
* Kommentare enden stets mit Punkt.
* Formulierungsvorschläge: "Verschollen." (Dokumente/Quellen); "Nicht ermittelt." (Events); "Nicht identifiziert." (Personen)
* Werke mit Fassungen: "Verklärte Nacht op. 4, Einrichtung für Streichorchester (1917)"
* bei geplanten AS konzerten, bei denen es dann doch nicht dazu kam: "datum, ort, veranstalter. Keine Aufführung eines Schönberg-Werks."
* mehrere Quellen in der Klammer werden mit semikolon getrennt
* Autor und Bearbeiter werden mit "/" getrennt: "Johann Sebastian Bach/Arnold Schönberg: Präludium und Fuge in Es-Dur für Orgel BWV 552"
* P: Standardformat für Musikwerke: "Sinfonie Nr. 1 op. 1", opus ODER köchel/WAB/etc., keine Tonartenangabe. Zahlen werden ausgeschrieben (Vier Lieder, nicht 4 Lieder)
* P: werden ausländische Namen übersetzt: Stockholmer Konzertgesellschaft oder Konsertföreningens orkester? => siehe GND, wenn dort kein Eintrag nach Programm richten
* Namen werden grundsätzlich ausgeschrieben, bei Mehrfachnennung reicht Nachname.


