# METS Beispiele

Nachfolgend finden sich einige Beispiele in alphabetischer Reihenfolge für METS-Dateien **ohne Volltexte** (falls nicht anders erwähnt), die mit Kitodo.Presentation verwendet werden können. (Stand 2023/11)

## [Bibliotheksverbund Bayern](https://www.bib-bvb.de/)
* http://digipool.bib-bvb.de/bvb/DFGViewer/dfgmets.pl?partitiona=DE-824&pid=13400522 (UB Eichstätt-Ingolstadt)
* http://digipool.bib-bvb.de/bvb/DFGViewer/dfgmets.pl?partitiona=DE-824&pid=13379257 (UB Eichstätt-Ingolstadt)
* http://digipool.bib-bvb.de/bvb/DFGViewer/dfgmets.pl?partitiona=DE-824&pid=12832855 (UB Eichstätt-Ingolstadt)
* http://digipool.bib-bvb.de/bvb/DFGViewer/dfgmets.pl?partitiona=DE-384&pid=648498 (SUSTB Augsburg)
* http://digipool.bib-bvb.de/bvb/DFGViewer/dfgmets.pl?partitiona=DE-384&pid=9443484 (SUSTB Augsburg)
* http://digipool.bib-bvb.de/bvb/DFGViewer/dfgmets.pl?partitiona=DE-29&pid=5745796 (UB Erlangen-Nürnberg)
* http://digipool.bib-bvb.de/bvb/DFGViewer/dfgmets.pl?partitiona=DE-29&pid=6211427 (UB Erlangen-Nürnberg)

**Übersicht:**  http://digital.bib-bvb.de

**Exempl. Sammlung:** http://digital.bib-bvb.de/collections/KUEI/#/documents/DTL-5559

**Anmerkung:** Einheitliche Präsentation (Digiviewer) der Digitalisate aller Mitglieder des Verbundes.
Die meisten liegen leider nur im MarcXML- oder sogar nur im PDF-Format vor.

Zu den Mitgliedern gehören:

* UB Augsburg
* UB Bayreuth
* UB Erlangen-Nürnberg
* UB Regensburg
* UB Eichstätt-Ingolstadt
* SUSTB Augsburg
* Staatsbibliothek Bamberg
* Zentralinstitut für Kunstgeschichte
* ...

Alle Digitalisate, die von der DFG gefördert wurden (korrekt?), enthalten einen Link zum DFG Viewer. Dieser befindet sich in der linken Seitenleiste über den Tabs und unter dem Logo der Institution. Durch diesen lässt sich auch der METS-Link erzeugen: Dazu kopiert man den hinteren Teil der URL der *nach* `https://dfg-viewer.de/show/?set[mets]=` kommt. Diesen muss man "zurück dekodieren", dies kann man bspw. mit dieser Seite machen: https://www.urldecoder.io/.


## [BLB Karlsruhe](https://blb-karlsruhe.de/)

* https://digital.blb-karlsruhe.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=4314364
* https://digital.blb-karlsruhe.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=5654690
* https://digital.blb-karlsruhe.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=4807107

**Sammlungen:** https://digital.blb-karlsruhe.de/

**Exempl. Sammlung:** https://digital.blb-karlsruhe.de/topic/view/5912519

**Anmerkung:** Um den METS-Link zu erhalten, muss man unter "Links" dem Link zum "IIIF-Viewer" folgen. Es öffnet sich ein Viewer. Oben recht befindet sich ein kleiner Button mit einem `i` und der Beschriftung "Informationen/Metadaten über dieses Objekt anzeigen". Wenn man diesen anklickt erscheinen mehr Informationen zu dem Werk, unter anderem auch der METS-Link unter "Links".


## [Digitale Bibliothek des Bibliotheksservice-Zentrums Baden-Württemberg (BSZ) und der Verbundzentrale des GBV](https://www.digishelf.de/)

* https://digishelf.de/sourcefile?id=846805723
* https://digishelf.de/sourcefile?id=846778912
* https://digishelf.de/sourcefile?id=54962810x4
* https://digishelf.de/sourcefile?id=1125064-1_1880
* https://digishelf.de/sourcefile?id=1159451-2_1933
* https://digishelf.de/sourcefile?id=bsz443371393
* https://digishelf.de/sourcefile?id=bsz435380834
* https://digishelf.de/sourcefile?id=bsz435423223

**Sammlungen:** https://digishelf.de/

**Anmerkung:** Die METS-Dateien befinden sich unter dem Reiter "Zitieren und Nachnutzen".


## [e-Manuscripta](https://www.e-manuscripta.ch/)

* https://www.e-manuscripta.ch/oai?verb=GetRecord&metadataPrefix=mets&identifier=990631
* https://www.e-manuscripta.ch/oai?verb=GetRecord&metadataPrefix=mets&identifier=3732978
* https://www.e-manuscripta.ch/oai?verb=GetRecord&metadataPrefix=mets&identifier=2335306
* https://www.e-manuscripta.ch/oai?verb=GetRecord&metadataPrefix=mets&identifier=3222027 (Handschrift)
* https://www.e-manuscripta.ch/oai?verb=GetRecord&metadataPrefix=mets&identifier=1673238 (Handschrift)

**Sammlungen:** https://www.e-manuscripta.ch/nav/classification/48

**Anmerkung:** Digitalisierte handschriftliche Quellen aus Schweizer Bibliotheken und Archiven.
Um die METS-Links zu bekommen gibt es zwei Wege:
Entweder über das IIIF Manifest oder den METS Resolver. Das IIIF Manifest ist unter "Links" zu finden.
Klickt man darauf, wird dieses angezeigt (in den meisten Browsern schön formatiert).
Dort kann man nach dem METS-Eintrag suchen und den Link kopieren.
Für den zweiten Weg über den METS Resolver muss man aus der URL den letzen (numerischen) Teil kopieren
(z. B.: `3732978` aus `https://www.e-manuscripta.ch/bau/content/titleinfo/3732978`)
und diesen am Ende der URL des METS Resolvers einfügen:
`https://www.e-manuscripta.ch/oai?verb=GetRecord&metadataPrefix=mets&identifier=`.


## [Georg-Eckert-Institut Braunschweig](https://www.gei.de/)

* http://gei-digital.gei.de/viewer/metsresolver?id=PPN65627140X (GEI)
* http://gei-digital.gei.de/viewer/metsresolver?id=PPN647735415 (GEI)
* http://gei-digital.gei.de/viewer/metsresolver?id=PPN816659915 (ULB Halle)

**Sammlungen:** https://gei-digital.gei.de/viewer/index/

**Anmerkung 1:** Den METS-Link findet man unter dem Reiter "Zitieren und Nachnutzen".
Falls dieser dort nicht aufgeführt wird, muss man ihn über die PPN selbst erzeugen.
Die PPN findet man über dem Reiter "Bibliografische Daten" oder wenn man dem Link "Gesamtwerk" folgt.
Hat man die PPN, fügt man sie am Ende der URL ein: `http://gei-digital.gei.de/viewer/metsresolver?id=`.

**Anmerkung 2:** Nicht alle METS lassen sich mit Kitodo.Presentation darstellen. z. B. https://gei-digital.gei.de/viewer/metsresolver?id=PPN620983388. Dies liegt daran, dass diese METS-Datei ein mehrbändiges Werk beschreibt.


## [Gottfried Wilhelm Leibniz Bibliothek (gwlb)](https://www.gwlb.de/)

* http://digitale-sammlungen.gwlb.de/content/376806117/376806117.xml (viele Grafiken)
* http://digitale-sammlungen.gwlb.de/content/57682352X/57682352X.xml (viele Grafiken)
* http://digitale-sammlungen.gwlb.de/content/597595992/597595992.xml (hauptsächlich Grafiken)
* http://digitale-sammlungen.gwlb.de/content/742567397/742567397.xml
* http://digitale-sammlungen.gwlb.de/content/742684571/742684571.xml
* http://digitale-sammlungen.gwlb.de/content/00070008/00070008.xml (Handschrift)
* http://digitale-sammlungen.gwlb.de/content/00070009/00070009.xml (Handschrift)
* http://digitale-sammlungen.gwlb.de/content/00070359/00070359.xml (Handschrift)
* http://digitale-sammlungen.gwlb.de/content/00070205/00070205.xml (Handschrift)
* http://digitale-sammlungen.gwlb.de/content/862916992/862916992.xml (Volltext vorhanden)
* http://digitale-sammlungen.gwlb.de/content/862915147/862915147.xml (Volltext vorhanden)

**Sammlungen:** https://digitale-sammlungen.gwlb.de/sammlungen (z. B.: Königliche Gartenbibliothek Herrenhausen: Drucke)

**Anmerkung:** Den METS-Link findet man, indem man den Link von "Ganzes Werk herunterladen" kopiert
und die '.pdf'-Endung durch '.xml' ersetzt,
z. B. `http://digitale-sammlungen.gwlb.de/content/00070008/00070008.pdf` -> `http://digitale-sammlungen.gwlb.de/content/00070008/00070008.xml`


## [Kreisarchiv Calw](https://www.kreisarchiv-calw.de/)
* https://digital.kreisarchiv-calw.de/kawcp/oai/?verb=GetRecord&metadataPrefix=mets&identifier=97536

**Sammlungen:** https://digital.kreisarchiv-calw.de/

**Anmerkung:** Wie bei einigen anderen Anbietern auch sind die angegebenen METS-Links nur für die Anzeige im Webbrowser gedacht.
Für den DFG-Viewer muss man das Attribut `mode=view` entfernen!
Beispiel: https://digital.kreisarchiv-calw.de/kawcp/oai/?verb=GetRecord&metadataPrefix=mets&mode=view&identifier=97536 -> https://digital.kreisarchiv-calw.de/kawcp/oai/?verb=GetRecord&metadataPrefix=mets&identifier=97536


## [Münchener Digitalisierungszentrum](https://www.digitale-sammlungen.de/) & [Bayerische Staatsbibliothek](https://www.bsb-muenchen.de/)
* ~~http://daten.digitale-sammlungen.de/~db/mets/bsb00107766_mets.xml~~
* ~~http://daten.digitale-sammlungen.de/~db/mets/bsb00130104_mets.xml~~
* ~~http://daten.digitale-sammlungen.de/~db/mets/bsb00001981_mets.xml~~
* ~~http://daten.digitale-sammlungen.de/~db/mets/bsb00053618_mets.xml~~
* ~~http://daten.digitale-sammlungen.de/~db/mets/bsb00029468_mets.xml~~

-> wie es scheint werden die METS Dateien "on the fly" generiert und nach kurzer Zeit wieder gelöscht. Die URLs sind also nicht mehr gültig und müssen neu generiert werden. Dazu mehr in der Anmerkung.

**Sammlungen:** https://www.digitale-sammlungen.de/de/sammlungen

**Anmerkung:** Allgemeine Sammlung aus diversen Quellen. Aus (vermutlich) allen Digitalisaten lassen sich METS-Dateien erzeugen.
Dazu beötigt man den "Identifikator des digitalen Objekts", welcher sich in der Übersichtsseite bei den "Vollständigen Informationen" des jew. Digitalisates befindet, oder in der Seitenansicht in der linken Seitenleiste unter "Vollständige Information".
Hat man diesen, fügt man ihn am Ende folgender URL ein: `https://daten.digitale-sammlungen.de/~zend-bsb/metsexport/?zendid=` ein. 
Daraufhin wird der DFG-Viewer mit geladenem Digitalisat geöfnet.
Durch diese URL lässt sich nun auch der METS-Link erzeugen: Dazu kopiert man den hinten Teil der URL der *nach* `https://dfg-viewer.de/show/?set[mets]=` kommt. Diesen muss man "zurück dekodieren", dies kann man bspw. mit dieser Seite machen: https://www.urldecoder.io/

**Sammlungen:** https://www.bsb-muenchen.de/sammlungen/historische-drucke/bestaende/

**Anmerkung:** Viele (alle?) Digitalisate sind nur im MarcXML Format vorhanden.


## [Landesarchiv NRW](https://www.slub-dresden.de/)
* https://www.landesarchiv-nrw.de/digitalisate/Abt_Ostwestfalen-Lippe/L108A/~000/00001/mets.xml (Abteilung Ostwestfalen-Lippe)
* http://archiv.kreis-borken.de/archivdata/AH%2002-002/mets.xml (Kreisarchiv Borken, Handschrift)
* http://archiv.kreis-borken.de/archivdata/AH%2003-128/mets.xml (Kreisarchiv Borken, Handschrift)
* https://archiv-sg.solingen.de/02.%20Best%C3%A4nde%20st%C3%A4dtischer%20Provenienz/2.6.%20Buergerrollen/BR-O/BR-O%20-%2026/mets.xml (Stadtarchiv Solingen, Handschrift)
* https://archiv-sg.solingen.de/02.%20Best%C3%A4nde%20st%C3%A4dtischer%20Provenienz/2.3.%20Rat%20und%20Aussch%C3%BCsse/V-B/V-B-001-Bd-07/mets.xml (Stadtarchiv Solingen)
* https://anwendungen.bielefeld.de/Digitalisate//104_002_21/ArchiveNRW/410_001/mets.xml (Stadtarchiv Bielefeld, Handschrift)
* https://anwendungen.bielefeld.de/Digitalisate//300_11/ArchiveNRW/001/mets.xml (Stadtarchiv Bielefeld)
* http://www.lwl.org/325dig-download/Lesesaal-Digitalisate/C_Adelsarchive/D%C3%BCl/D%C3%BCl.HH/D%C3%BCl.HH.S/D%C3%BCl.HH.S_2%2039/mets.xml (Vereinigte Westfälische Adelsarchive e. V., Handschrift)
* https://www.stadt-muenster.de/archiv-nrw/Archive-Stadt-Muenster/Stadtreg_Fach%2065%20Nr.%2027/mets.xml (Stadtarchiv Münster, Handschrift)
* https://www.stadt-muenster.de/archiv-nrw/Archive-Stadt-Muenster/Stadtreg_Fach%2065%20Nr.%2023/mets.xml (Stadtarchiv Münster, Handschrift)
* http://stadtarchiv-versmold.de/Protokolle/C%201151/mets.xml (Stadtarchiv Versmold, Handschrift)

**Sammlungen:** https://www.archive.nrw.de/archivsuche (Haken bei "Nur mit Digitalisat" setzen)

**Anmerkung:** Digitalisate lassen sich im DFG-Viewer öffnen, indem man auf das kleine unbeschriftete Bild-Symbol klickt.
Daraufhin wird der DFG-Viewer mit geladenem Digitalisat geöffnet.
Durch diese URL lässt sich nun auch der METS-Link erzeugen.
Dazu kopiert man den hinten Teil der URL der *nach* `https://dfg-viewer.de/show/?set[mets]=` kommt.
Diesen muss man "zurück dekodieren", dies kann man bspw. mit dieser Seite machen: https://www.urldecoder.io/

* Stadtarchiv Solingen: fileGrp MAX und MIX sind vorhanden, aber leer -> Fehler bei der OCR Erzeugung, weil DEFAULT zu Gunsten von MAX übergangen wird.
* Stadtarchiv Kreuztal, Historisches Archiv Krupp, Kreisarchiv des Rheinisch-Bergischen Kreises: Keine korrekten Digitalisate / Link fehlerhaft oder nicht vorhanden


## [Schleswig-Holsteinische Landesbibliothek](https://www.schleswig-holstein.de/shlb)
* https://databib.schleswig-holstein.de/SHt137_Badeort_Westerland_386969809/SHt137_Badeort_Westerland_386969809.xml

**Sammlungen:** https://digibib.schleswig-holstein.de/

**Anmerkung:** Die normale Bildanzeige funktioniert nicht im offiziellen DFG-Viewer.
Möglicherweise ist das typisch für Installationen von [effective WEBWORK](https://www.effective-webwork.de/) (siehe https://github.com/slub/dfg-viewer/issues/217).


## [SLUB Dresden](https://www.slub-dresden.de/)
* https://digital.slub-dresden.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=oai:de:slub-dresden:db:id-263566811
* https://digital.slub-dresden.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=oai:de:slub-dresden:db:id-512520879
* https://digital.slub-dresden.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=oai:de:slub-dresden:db:id-312648766

**Sammlungen:** https://digital.slub-dresden.de/kollektionen

**Exempl. Sammlung:** https://digital.slub-dresden.de/kollektionen/1158

**Anmerkung:** Viele Digitalisate haben bereits Volltexte.


## [SUB Göttingen](https://sub.uni-goettingen.de/)
* https://gdz.sub.uni-goettingen.de/mets/PPN001458469.mets.xml
* https://gdz.sub.uni-goettingen.de/mets/PPN1810742196.mets.xml

**Sammlungen:** https://gdz.sub.uni-goettingen.de/

**Exempl. Sammlung:** https://gdz.sub.uni-goettingen.de/collection/vd17-mainstream

**Anmerkung:** Den METS-Link findet man bei "Export" -> "Andere Formate".


## [SUB Hamburg](https://www.sub.uni-hamburg.de/)
* http://mets.sub.uni-hamburg.de/kitodo/PPN1741525934
* http://mets.sub.uni-hamburg.de/kitodo/PPN840224109
* http://mets.sub.uni-hamburg.de/kitodo/PPN1025393694
* http://mets.sub.uni-hamburg.de/kitodo/PPN840223439
* http://mets.sub.uni-hamburg.de/kitodo/PPN173332318X
* http://mets.sub.uni-hamburg.de/kitodo/PPN799197718

**Sammlungen:** https://digitalisate.sub.uni-hamburg.de/

**Anmerkung:** Digitalisate lassen sich im DFG-Viewer öffnen,
indem man auf 'Metadaten' dem Link hinter 'Ansicht im DFG-Viewer' folgt.
Daraufhin wird der DFG-Viewer mit geladenem Digitalisat geöffnet.
Durch diese URL lässt sich nun auch der METS-Link gewinnen.
Dazu kopiert man den hinten Teil der URL der *nach* `https://dfg-viewer.de/show/?tx_dlf[id]=` kommt.

## [TU Braunschweig](https://www.tu-braunschweig.de/ub)
* https://publikationsserver.tu-braunschweig.de/servlets/MCRFileNodeServlet/dbbs_derivate_00047681/mets.xml
* https://leopard.tu-braunschweig.de/servlets/MCRFileNodeServlet/dbbs_derivate_00047681/mets.xml
* https://leopard.tu-braunschweig.de/servlets/MCRFileNodeServlet/dbbs_derivate_00000108/mets.xml

**Exempl. Sammlung:** https://publikationsserver.tu-braunschweig.de/content/collections/childrens_books.xml

**Exempl. Sammlung:** https://leopard.tu-braunschweig.de/content/collections/botanical_and_zoological.xml

**Anmerkung:** Die TU Braunschweig hat nur wenige Sammlungen. Über den obigen Link findet man digitalisierte Kinderbücher. Teilweise sind diese nur als PDF online, aber ansonsten ist auch ein METS-Link dabei (unter "Dateien"), allerdings anscheinend nicht immer (https://nbn-resolving.org/urn:nbn:de:gbv:084-20292).
Die meisten (alle?) METS sind eventuell unbrauchbar (zB.: https://leopard.tu-braunschweig.de/servlets/MCRFileNodeServlet/dbbs_derivate_00047681/mets.xml -> Bildlinks verweisen auf einen lokalen *relativen* Pfad: http://DOMAIN/max/00000028.jpg).


## [UB Freiburg](https://www.ub.uni-freiburg.de/)
* http://dl.ub.uni-freiburg.de/diglit/gobeo1647/mets
* http://dl.ub.uni-freiburg.de/diglitData2/mets/stapff1704.xml
* http://dl.ub.uni-freiburg.de/diglitData/mets/hs1001-3.xml

**Sammlungen:** https://www.ub.uni-freiburg.de/go/dipro


## [UB Heidelberg](https://ub.uni-heidelberg.de)
* https://digi.ub.uni-heidelberg.de/diglitData/mets/lehm204.xml
* https://digi.ub.uni-heidelberg.de/diglitData/mets/rueger1928.xml
* https://digi.ub.uni-heidelberg.de/diglitData/mets/kordenbusch1773.xml

**Sammlungen:** https://www.ub.uni-heidelberg.de/helios/digi/digilit.html

**Schnittstellen (OAI u. a.):** https://www.ub.uni-heidelberg.de/helios/kataloge/datenschnittstellen.html

**Anmerkung:** Viele Digitalisate haben bereits Volltexte.


## [UB Leipzig](https://www.ub.uni-leipzig.de/)
* https://iiif.ub.uni-leipzig.de/0000000354/presentation.xml
* https://iiif.ub.uni-leipzig.de/0000028808/presentation.xml

**Sammlungen:** https://www.ub.uni-leipzig.de/forschungsbibliothek/digitale-sammlungen/

**Anmerkung:** METS URL ist ziemlich versteckt. Hat man ein Werk ausgewählt, kann man über Zugang -> Volltext den Viewer öffnen. Dort befindet sich auch ein Link zum DFG-Viewer. Durch diesen lässt sich der METS-Link erzeugen.
Dazu kopiert man den hinten Teil der URL der *nach* `https://dfg-viewer.de/show/?set[mets]=` kommt.
Diesen muss man "zurück dekodieren", beispielsweise mit dieser Seite: https://www.urldecoder.io/


## [UB Mannheim](https://www.bib.uni-mannheim.de/)
* https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaosi/59087/59087.xml
* https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaosi/59088/59088.xml

**Sammlungen:** https://digi.bib.uni-mannheim.de/

**OAI:** https://digi.bib.uni-mannheim.de/oai/?verb=Identify

**Anmerkung:** Nahezu alle Digitalisate haben bereits Volltexte (ausgenommen Handschriften).


## [UB München](https://www.ub.uni-muenchen.de/)
* https://discover.ub.uni-muenchen.de/digitalisate/BV044454203/BV044454203.xml (Handschrift)
* https://discover.ub.uni-muenchen.de/digitalisate/BV044454203/BV044454203.xml (Handschrift)

**Sammlungen:** https://discover.ub.uni-muenchen.de/collection

**Alternativ:** https://discover.ub.uni-muenchen.de/digitalisate/

**Anmerkung:** Viele Digitalisate haben bereits Volltexte. Vor allem bei den Handschriften fehlen diese.


## [UB Potsdam](https://www.ub.uni-potsdam.de/)
* https://digital.ub.uni-potsdam.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=197091
* https://digital.ub.uni-potsdam.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=197071

**Sammlungen:** https://digital.ub.uni-potsdam.de/

**Anmerkung:** Wie bei einigen anderen Anbietern auch sind die angegebenen METS-Links nur für die Anzeige im Webbrowser gedacht.
Für den DFG-Viewer muss man das Attribut `mode=view` entfernen!

## [UB Tübingen](https://ub.uni-tuebingen.de/)
* http://idb.ub.uni-tuebingen.de/opendigi/DkXI312/mets
* http://idb.ub.uni-tuebingen.de/opendigi/FoXXVIII9_qt/mets
* http://idb.ub.uni-tuebingen.de/opendigi/Bd231_qt_2/mets
* http://idb.ub.uni-tuebingen.de/opendigi/Bi211_fol-4/mets
* http://idb.ub.uni-tuebingen.de/opendigi/KeXXI21/mets
* http://idb.ub.uni-tuebingen.de/opendigi/Eg14_fol/mets

**Sammlungen:** https://opendigi.ub.uni-tuebingen.de/digitue/ (alte URL: http://idb.ub.uni-tuebingen.de/digitue/, wird weitergeleitet)

**API:** https://opendigi.ub.uni-tuebingen.de/opendigi/api/list?set=vd18

## [ULB Halle](https://bibliothek.uni-halle.de/)
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=94835
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=94836
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=94837
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=94838
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=94839
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=94840
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=9834
* https://digitale.bibliothek.uni-halle.de/oai/?verb=GetRecord&metadataPrefix=mets&identifier=9835

**Sammlungen:** https://digital.bibliothek.uni-halle.de/hd/nav/classification/656128

**OAI:** https://digitale.bibliothek.uni-halle.de/oai/?verb=Identify

**Anmerkung:** Zwei Links bekannt, der Rest durch Testen erlangt.
Weitere METS-Links sind bisher nur über die OAI-Schnittstelle zu finden.


## [ULB Münster](https://www.ulb.uni-muenster.de/)
* https://sammlungen.ulb.uni-muenster.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=1358992
* https://sammlungen.ulb.uni-muenster.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=764406
* https://sammlungen.ulb.uni-muenster.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=7765681
* https://sammlungen.ulb.uni-muenster.de/oai?verb=GetRecord&metadataPrefix=mets&identifier=2652484 (Handschrift)

**Sammlungen:** https://sammlungen.ulb.uni-muenster.de

**Exempl. Sammlung 1:** https://sammlungen.ulb.uni-muenster.de/nav/classification/932844

**Exempl. Sammlung 2:** https://sammlungen.ulb.uni-muenster.de/nav/classification/5584368 (Mittelalterliche Handschriften)

**OAI:** https://sammlungen.ulb.uni-muenster.de/oai?verb=Identify

**Anmerkung:** Die METS-URL lässt sich über das IIIF-Manifest auslesen.


## [Württembergische Landesbibliothek Stuttgart](https://www.wlb-stuttgart.de/)
* https://digital.wlb-stuttgart.de/mets/urn:nbn:de:bsz:24-digibib-kxp17775180673
* https://digital.wlb-stuttgart.de/mets/urn:nbn:de:bsz:24-digibib-bsz49243882X8
* https://digital.wlb-stuttgart.de/mets/urn:nbn:de:bsz:24-digibib-bsz4709605314
* https://digital.wlb-stuttgart.de/mets/urn:nbn:de:bsz:24-digibib-kxp17751632886
* https://digital.wlb-stuttgart.de/mets/urn:nbn:de:bsz:24-digibib-bsz4946130338 (Handschrift/Noten)

**Sammlungen:** https://digital.wlb-stuttgart.de/sammlungen

**Anmerkung:** Den METS-Link findet man, indem man den Link von "Ganzes Werk herunterladen" kopiert
und den Teilpfad '/pdf/' durch '/xml/' ersetzt,
z. B. `https://digital.wlb-stuttgart.de/pdf/urn:nbn:de:bsz:24-digibib-bsz49243882X8` -> `https://digital.wlb-stuttgart.de/mets/urn:nbn:de:bsz:24-digibib-bsz49243882X8`.
