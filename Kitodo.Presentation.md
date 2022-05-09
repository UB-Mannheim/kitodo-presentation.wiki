

## Installation Kitodo.Presentation
Im Folgenden wird die Installation der TYPO3-Extension [Kitodo.Presentation (dlf)](https://extensions.typo3.org/extension/dlf/) gezeigt.

    cd /var/www/dfgviewer
    sed -i s/7.2/7.4/ composer.json
    composer require kitodo/presentation
    vendor/bin/typo3 extensionmanager:extension:install dlf

Damit wird die neuste Version von Kitodo.Presentation installiert. Will man eine andere Version installieren muss man den composoer aufruf entsprechend anpassen. Hier am Beispiel für Presentation 3.3.x

    composer require kitodo/presentation:^3.3

...

## Installation Kitodo.Presentation mit DFG Viewer als Beispielanwendung

Im Folgenden wird die Installation der TYPO3-Extension [DFG-Viewer](https://extensions.typo3.org/extension/dfgviewer/) gezeigt. Während der Installation werden drei Seiten erstellt: Die Stammseite, der Konfigurations-Ordner und die Hauptseite des Viewers.

    cd /var/www/dfgviewer
    sed -i s/7.2/7.4/ composer.json
    composer require slub/dfgviewer
    vendor/bin/typo3 extensionmanager:extension:install dlf
    vendor/bin/typo3 extensionmanager:extension:install dfgviewer

Nach einem reload sollte nun unter _Backend -> Web -> Page_ der Seitenbaum "_DFG Viewer_" mit der Seite "_Viewer_" vorhanden sein.

#### DFG Viewer config
Es müssen zwei Typo3 Konfigurationseinstellungen gesetzt werden. Diese kann man entweder über das Backend machen oder direkt in typo3conf/LocalConfiguration.php:

Weg 1: Backend
Unter _Backend -> Admin Tools -> Settings -> Configure Installation-Wide Options_ werden alle Kofigurationen augelistet. Ganz oben lassen sich diese filtern.

1. _pageNotFoundOnCHashError_: Den Haken entfernen
2. _requireCacheHashPresenceParameters_: "tx_dlf[id], set[mets]" eintragen
3. Änderungen durch den Button "Write configuration" schreiben

Weg 2: direkt
Im Installationsverzeichnis (zb. '/var/www/dfgviewer/public/typo3conf') in die LocalConfigurartion.php folgende Werte in die Struktur einfügen:

    'FE' => [
      'cacheHash' => [
        'requireCacheHashPresenceParameters' => [
            'tx_dlf[id]',
            'set[mets]',
        ],
      ],
      'pageNotFoundOnCHashError' => false,
    ],

Wobei darauf geachtet werden muss, dass bereits vorhandene Schlüssel abgeändert werden müssen.

#### ID Fix

Als nächstes müssen die ID Konstanten des DFG-Viewers angepasst werden:
1. Zunächst muss man die _Uid_ der Seite herausfinden. Diese findet man unter: _Backend_ -> _Web_ -> _Template_ -> _DFG Viewer_ -> Right-Click on _Viewer_ -> _Info_
2. Die _Uid_ muss man sich nun kopieren bzw. merken.
3. Nun muss man in die Einstellungen für den DFG-Viewer. Diese findet man unter: _DFG Viewer_ -> _Constant Editor_ (im Drop-Down-Menü (links/mittig) auswählbar) -> _Category: PLUGIN.TX_DFGVIEWER_
4. Unter der Einstellung _config.kitodoPageView_ muss nun in dem vorgesehenen Feld die _Uid_ eingetragen werden.


Weitere Information und Beispiele kann man [hier](https://extensions.typo3.org/extension/dfgviewer/) anschauen.

### Test
Der Aufruf folgender Seite
http://localhost/index.php?id=2&tx_dlf%5Bpage%5D=1&tx_dlf%5Bdouble%5D=0&tx_dlf%5Bid%5D=https%3A%2F%2Fdigital.slub-dresden.de%2Foai%2F%3Fverb%3DGetRecord%26metadataPrefix%3Dmets%26identifier%3Doai%3Ade%3Aslub-dresden%3Adb%3Aid-263566811&tx_dlf%5Bpagegrid%5D=1&cHash=3deb716062d5ea61c9640e5c5c5711dd
sollte die Übersicht eines Digitalisates der SLUB Dresden öffnen. (Gegebenenfalls muss die id im Link angepasst werden und auf die Uid des Viewers gesetzt werden.)


## Installation Kitodo.Presentation mit DFG Viewer und OCR-On-Demand Testcode als Beispielanwendung

Im Folgenden wird die Installation der TYPO3-Extension [DFG-Viewer](https://extensions.typo3.org/extension/dfgviewer/) mit OCR-On-Demand Funktionalität gezeigt. Während der Installation werden drei Seiten erstellt: Die Stammseite, der Konfigurations-Ordner und die Hauptseite des Viewers.

    cd /var/www/dfgviewer
    sed -i s/7.2/7.4/ composer.json
    composer require slub/dfgviewer
    vendor/bin/typo3 extensionmanager:extension:install dlf
    vendor/bin/typo3 extensionmanager:extension:install dfgviewer

Nach einem Reload sollte nun unter _Backend -> Web -> Page_ der Seitenbaum "_DFG Viewer_" mit der Seite "_Viewer_" vorhanden sein. 

### Austausch mit OCR-On-Demand Testcode

    cd /var/www/dfgviewer/public/typo3conf/ext
	rm -R dfgviewer
	rm -R dlf
	git clone https://github.com/csidirop/kitodo-presentation
	git clone https://github.com/csidirop/dfg-viewer
	mv dfg-viewer/ dfgviewer
	mv kitodo-presentation/ dlf
	cd dfgviewer 
	git checkout ocr-test-04-26
	cd ../dlf
	git checkout ocr-test-3.3.x-04-26
	
### DFG Viewer config
Es müssen zwei Typo3 Konfigurationseinstellungen gesetzt werden. Diese können entweder über das Backend erfolgen oder direkt in typo3conf/LocalConfiguration.php:  

Weg 1: Backend  
Unter _Backend -> Admin Tools -> Settings -> Configure Installation-Wide Options_ werden alle Konfigurationen aufgelistet. Ganz oben lassen sich diese filtern.

1. _pageNotFoundOnCHashError_: Den Haken entfernen
2. _requireCacheHashPresenceParameters_: "tx_dlf[id], set[mets]" eintragen
3. Änderungen durch den Button "Write cofiguration" schreiben  

Weg 2: direkt
Im Installationsverzeichnis muss man (z. B. `/var/www/dfgviewer/public/typo3conf`) in die `LocalConfigurartion.php` folgende Werte in die Struktur einfügen:

    'FE' => [
      'cacheHash' => [
        'requireCacheHashPresenceParameters' => [
            'tx_dlf[id]',
            'set[mets]',
        ],
      ],
      'pageNotFoundOnCHashError' => false,
    ],

Wobei darauf geachtet werden muss, dass bereits vorhandene Schlüssel abgeändert werden.

### ID Fix
Als nächstes müssen die ID Konstanten des DFG-Viewers angepasst werden: 
1. Zunächst muss man die _UID_ der Seite herausfinden. Diese findet man unter: _Backend_ -> _Web_ -> _Template_ -> _DFG Viewer_ -> Right-Click on _Viewer_ -> _Info_
2. Die _UID_ muss man sich nun kopieren bzw. merken.
3. Nun muss man in die Einstellungen für den DFG-Viewer. Diese findet man unter: _DFG Viewer_ -> _Constant Editor_ (im Drop-Down-Menü (links/mittig) auswählbar) -> _Category: PLUGIN.TX_DFGVIEWER_
4. Unter der Einstellung _config.kitodoPageView_ muss nun in dem vorgesehenen Feld die _UID_ eingetragen werden.

### Eingabefeld hinzufügen
Im Backend unter _Web -> Page -> DFG-Viewer_ auf den Button "+ Content" klicken und ein HTML Objekt hinzufügen. Anschließend muss folgender Code eintragen werden:

    <div class="abstract">
	<form method="get" action="index.php">
	  <div>
		<label for="mets">Fügen Sie hier den Link zu Ihrer <acronym title="(engl.) metadata encoding and transmission standard; (dt.) Metadatenkodierungs- und -übertragungsstandard">METS</acronym>-Datei bzw. <acronym title="(engl.) open archives initiative; (dt.) Initiative für freien Datenaustausch">OAI</acronym>-Schnittstelle ein:</label><br />
		<input type="hidden" name = "id" value = "2">
		<input type="text" class="url" name="tx_dlf[id]" value="" /><br />
		<input type="hidden" name="no_cache" value="1" />
		<input type="submit" class="submit" value="Demonstrator aufrufen!" />
	  </div>
	</form>
	</div>

Wobei ggfs. die ID anhand der UID angepasst werden muss.
	
### TSConfig anpassen
Im Backend _Web -> Page -> DFG-Viewer -> Viewer -> Eigenschaften bearbeiten -> Resources_ 
1. Die TypoScript Configuration um die Extension dfgviewer aus dem rechten Feld ergänzen
2. Die Page TSConfig um die Zeile `TCEMAIN.permissions.groupid = UID` ergänzen, wobei UID die ID aus dem vorherigen Schritt ist.

#### Extension settings anpassen
Im Backend unter _Admin Tools -> Settings -> Extension Configuration -> dlf_ lassen sich Einstellungen zu Kitodo.Presentation bearbeiten. Unter dem Tab _Fulltextocr_ müssen nun alle Einstellungen überprüft und ggfs. angepasst werden. 

Beispielsweise:
  - fulltextocr.fulltextFolder = fulltextFolder
  - fulltextocr.fulltextTempFolder = \_temp_/fulltextTempFolder
  - fulltextocr.fulltextImagesFolder = \_temp_/imagesTempFolder
  - fulltextocr.ocrDummy = true / Haken setzen
  - fulltextocr.ocrEngine = tesseract
  - fulltextocr.ocrLanguages = frak2021_1.069
  - fulltextocr.ocrOptions = alto
  - fulltextocr.ocrDelay = 10
  - fulltextocr.ocrLock = true / Haken setzen

Falls die Arbeitsverzeichnisse noch nicht vorhanden sind, müssen diese in `/var/www/dfgviewer/public/fileadmin` angelegt werden und mit den entsprechenden Lese- und Schreibrechten für den `www-data`-User versehen werden.

### Kurzinstallation Tesseract v5
    sudo apt install tesseract
Unter Ubunutu 20.04 wird aktuell noch die veraltete Version 4 gelistet. Um die neuste Version zu installieren, muss folgendes [Repo](https://ubuntuhandbook.org/index.php/2021/12/install-tesseract-ocr-5-ubuntu/) hinzugefügt werden: `sudo add-apt-repository ppa:alex-p/tesseract-ocr5` .
Um gute OCR Ergebnisse mit historischen Drucken zu erreichen, empfiehlt es sich ein dafür spezialisiertes Modell zu installieren. Aktuelle Modelle findet man bei der [Universität Mannheim](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/frak2021/tessdata_fast/). Diese legt man unter `/usr/share/tesseract-ocr/5/tessdata/` ab.

    cd /usr/share/tesseract-ocr/5/tessdata/
    wget https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/frak2021/tessdata_fast/frak2021_1.069.traineddata
     
Mit `tesseract --list-langs` kann geprüft werden, welche Modelle vorhanden sind.

## Test 
### Allgemein
Der Aufruf folgender Seite 
http://localhost/index.php?id=2&tx_dlf%5Bpage%5D=1&tx_dlf%5Bdouble%5D=0&tx_dlf%5Bid%5D=https%3A%2F%2Fdigital.slub-dresden.de%2Foai%2F%3Fverb%3DGetRecord%26metadataPrefix%3Dmets%26identifier%3Doai%3Ade%3Aslub-dresden%3Adb%3Aid-263566811&tx_dlf%5Bpagegrid%5D=1&cHash=3deb716062d5ea61c9640e5c5c5711dd 
sollte die Übersicht eines Digitalisates der SLUB Dresden öffnen. (Ggfs. muss die ID im Link angepasst werden und auf die UID des Viewers gesetzt werden.)

Weitere Information und Beispiele findet man [hier](https://extensions.typo3.org/extension/dfgviewer/).

### Eingabefeld
Die Stammseite http://localhost/index.php?id=1 aufrufen und im Eingabefeld den Link zu einer Mets Datei eingeben. 
  - Volltext vorhanden: https://digi.bib.uni-mannheim.de/fileadmin/digi/1652998276/1652998276.xml
  - Volltext nicht vorhanden*: https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaosi/59087/59087.xml

(* Volltext ist im falschen Format und wird deshalb nicht erkannt.)

### OCR-On-Demand
Um die Volltexterzeugung zu testen, benötigt man ein Dokument ohne vorhandenen Volltext. Wird so ein Dokument im DFG-Viewer dargestellt, werden zwei zusätzliche Buttons angezeigt, mit denen man OCR für die aktuelle Seite oder das ganze Buch erstellen kann. Nach einem Reload der Seite sollte der Volltext vorhanden sein. Sollte er nicht angezeigt werden, kann man nachsehen,  ob er im Verzeichnis `/var/www/dfgviewer/public/fileadmin/fulltextFolder/logXXXXX/`angelegt wurde.


## Links

* https://github.com/slub/dfg-viewer/
* https://github.com/kitodo/kitodo-presentation
* https://wiki.typo3.org/MySQL_configuration
* https://get.typo3.org/version/9.5.20
* https://docs.typo3.org/m/typo3/guide-installation/master/en-us/QuickInstall/Composer/Index.html
* https://extensions.typo3.org/extension/dfgviewer/
* https://extensions.typo3.org/extension/dlf/
* https://docs.typo3.org/p/slub/dfgviewer/5.1/en-us/
