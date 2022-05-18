Die Editionsrichtlinien erläutern editorische Prinzipien der historisch-kritischen Ausgabe der Korrespondenz Arnold Schönbergs mit den Verlagen Universal-Edition und Dreililien aus den Jahren 1902–1951. Innerhalb der Hybrid-Edition erfüllt die digitale Ausgabe schwerpunktmäßig die Funktion der vollständigen Verfügbarmachung der gesamten erhaltenen und bekannten Quellen sowie der mehrdimensionalen Vernetzung der edierten Korrespondenz innerhalb der Ausgabe und mit darüber hinaus weisenden kommentarrelevanten Quellen.

### Edierte Textsorten
 
Die heterogenen Quellen werden in ein primäres Korpus von Quellen direkten Austauschs (Briefe, Postkarten, Ansichtskarten, Kartenbriefe, Telegramme, Visitenkarten etc.) und ein sekundäres Korpus von anderen Quellen (Rechnungen, Verträge, Werbebroschüren, Konzertprogramme, Kritiken, Notizen, Drittbriefe etc.) gliedert. 
Die digitale Edition des primären Korpus bietet Digitalisate, diplomatische Transkriptionen und Lesefassungen handschriftlicher Briefe und Typoskripte; das sekundäre Korpus wird in Form von Digitalisaten und emendierten Versionen relevanter Texte zur leichteren Lesbarkeit zur Verfügung gestellt.

### Digitale Methodik allgemein
[Ediarum generell etc.]


Die Kodierung von Metadaten, Texten, Kommentaren und Registern basiert auf den im [ediarum.BASE.manual](https://www.ediarum.org/docs/ediarum.BASE.manual/) aufgeführten TEI-konformen Kodierungen, die für die vorliegende Korrespondenz adaptiert und erweitert wurden.

### Kodierung von Metadaten

Die im tei-Header festgeschriebenen Daten enthalten allgemeine Metadaten, die projektspezifisch für alle Dokumente weitgehend gleich lauten, sowie korrespondenz-spezifische Metadaten, die der Beschreibung der konkreten Quelle dienen.

* Das Segment „file description“ `<fileDesc>` beschreibt das elektronische File bibliografisch.

Kopfzeile des Dokuments: Absender, Empfänger und Schreibdatum
```
<titleStmt>
   <title>Arnold Schönberg an Universal-Edition, 8. Juli 1913</title> […]
<titleStmt>
```
Namen und Position/Verantwortlichkeit der Projektmitarbeiter_innen
```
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
Informationen zur Gesamtpublikation: Projektträgerorganisationen, Ort, Lizenzierung, Projekt- und Publikationstitel, Herausgeberschaft
```
<publicationStmt>
   <publisher ref="http://d-nb.info/gnd/10000022-8">Arnold Schönberg Center</publisher>
   <pubPlace key="place.9.11">Wien</pubPlace>
   <publisher ref="http://d-nb.info/gnd/10060012-8">Wissenschaftszentrum Arnold
                    Schönberg und die Wiener Schule an der Universität für Musik und darstellende
                    Kunst Wien</publisher>
    <availability>
       <licence target="https://creativecommons.org/licenses/by-nc-sa/4.0/"
                        >Attribution-ShareAlike 4.0 International (CC BY-NC-SA) 4.0)</licence>
    </availability>
</publicationStmt>
<seriesStmt>
    <title>The Correspondence between Arnold Schönberg and his Publishers Universal-Edition and Verlag Dreililien. A Critical Hybrid Edition</title>
       <editor>Therese Muxeneder</editor>
       <editor>Katharina Bleier</editor>
</seriesStmt>
```
„source description“ `<sourceDesc>` dokumentiert die Überlieferung des Texts.
Bestandshaltende Institution der edierten Quelle und Signatur laut Briefdatenbank des Arnold Schönberg Center (ASCC); die ASCC-Signatur wird als Identifikator in die digitale Edition übernommen:
```
<sourceDesc>
   <msDesc>
      <msIdentifier>
        <placeName key="place.15.12"><settlement>Washington, D.C.</settlement></placeName>
        <institution ref="http://d-nb.info/gnd/35626-8">The Library of Congress</institution>
        <repository>Music Division</repository>
        <collection>Arnold Schoenberg Collection</collection>
      <altIdentifier>
        <placeName key="place.9.11"><settlement>Wien</settlement></placeName>
        <institution ref="http://d-nb.info/gnd/10000022-8">Arnold Schönberg Center</institution>
        <idno type="signature">ASCC 23854</idno>
        </altIdentifier>
      </msIdentifier>
   </msDesc> [...]

```
Drucknachweis durch Kurztitel und Referenzierung auf die [Zotero-Projektbibliographie](https://www.zotero.org/groups/4528359/schoenberg-ue/items/JTE8H4E2/library):
```
<sourceDesc> [...]
   <listWit>
     <witness>
       <rs type="bibl" key="zotero-4528359-JTE8H4E2">Schönberg 2008</rs>
     </witness>
   </listWit>
</sourceDesc>
```

            









### Hervorhebungen

* Fett: `<hi rendition="#b">` _[ediarum.Base]_
* Unterstrichen: `<hi rendition="#u">` _[ediarum.Base]_
  * `<hi rendition="#u">Bläser-Partituren-Stimmen</hi>`_[ediarum.Base]_
  * `<hi rendition="#uu">` _[ediarum.Base]_
  * gepunktete Unterstreichung: `<hi rendition="#ud">` 
* Einkreisungen: `rendition="#circle` 
* "Einkastelungen": `rendition="#rectangle`
* kursiv: `<hi rendition="#i">` _[ediarum.Base]_
* gesperrt: `<hi rendition="#g">` _[ediarum.Base]_
* hochgestellt: `<hi rendition="#sup>` _[ediarum.Base]_
* Anstreichung am Rand ohne spezifischen Ort: `<hi rendition="#mMM>` _[ediarum.Base]_
* Anstreichung links am Rand: `<p rendition="#ll">` --> "line left"
* Anstreichung rechts am Rand: `<p rendition="#rl">` --> "line right"
* Doppelte Anstreichung links am Rand: `<p rendition="#lll">` --> "line line left"
* Doppelte Anstreichung rechts am Rand: `<p rendition="#llr">` --> "line line right"

* Kombination mehrere Werte z.B.: `<hi rendition="#sup #u">`

### Streichungen

* Tilgung durch Streichung: `<del rendition="#s">` _[ediarum.Base]_
* Tilgung durch Überschreibung: `<del rendition="#ow">` _[ediarum.Base]_
* Tilgung durch Radieren: `<del rendition="#erased">` _[ediarum.Base]_

```
<subst>
  <del rendition="#s">das</del> 
  <add place="superlinear">etwas</add>
</subst>
```
_[ediarum.Base]_
