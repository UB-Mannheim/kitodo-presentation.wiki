# Installationsanleitungen

1. [Grundinstallation und Systemvoraussetzungen](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Grundinstallation-und-Systemvoraussetzungen)
2. Installation der Erweiterungen: (_eine Option wählen_)  
2a. [Installation Kitodo.Presentation](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation)  
2b. [Installation Kitodo.Presentation mit DFG Viewer als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-als-Beispielanwendung)  
2c. [Installation Kitodo.Presentation mit DFG Viewer und OCR-On-Demand als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-und-OCR-On-Demand-als-Beispielanwendung)  

# Installation Kitodo.Presentation

## Installation

Im Folgenden wird die Installation der TYPO3-Extension [Kitodo.Presentation (dlf)](https://extensions.typo3.org/extension/dlf/) gezeigt.

    cd /var/www/dfgviewer
    composer config platform.php 7.4
    #oder: sed -i s/7.2/7.4/ composer.json
    composer require kitodo/presentation
    vendor/bin/typo3 extensionmanager:extension:install dlf

Damit wird die neuste Version von Kitodo.Presentation installiert. Will man eine andere Version installieren muss man den Composeraufruf entsprechend anpassen. Hier am Beispiel für Presentation 3.3.x

    composer require kitodo/presentation:^3.3

...

### Installation solr

_solr_ wird für die Volltextsuche benötigt.

Die neueste Version wird so installiert (Stand 2022-10-08):

```
wget https://downloads.apache.org/lucene/solr/8.11.2/solr-8.11.2.tgz
tar xzf solr-8.11.2.tgz 
solr-8.11.2/bin/install_solr_service.sh solr-8.11.2.tgz 
```

Protokoll der Installation:

```
id: ‘solr’: no such user
Creating new user: solr
Adding system user `solr' (UID 113) ...
Adding new group `solr' (GID 122) ...
Adding new user `solr' (UID 113) with group `solr' ...
Creating home directory `/var/solr' ...

Extracting solr-8.11.2.tgz to /opt


Installing symlink /opt/solr -> /opt/solr-8.11.2 ...


Installing /etc/init.d/solr script ...


Installing /etc/default/solr.in.sh ...

Service solr installed.
Customize Solr startup configuration in /etc/default/solr.in.sh
● solr.service - LSB: Controls Apache Solr as a Service
     Loaded: loaded (/etc/init.d/solr; generated)
     Active: active (exited) since Sat 2022-10-08 21:13:24 CEST; 5s ago
       Docs: man:systemd-sysv-generator(8)
    Process: 146069 ExecStart=/etc/init.d/solr start (code=exited, status=0/SUCCESS)
        CPU: 8ms

Oct 08 21:13:21 ocr-02 systemd[1]: Starting LSB: Controls Apache Solr as a Service...
Oct 08 21:13:21 ocr-02 su[146071]: (to solr) root on none
Oct 08 21:13:21 ocr-02 su[146071]: pam_unix(su-l:session): session opened for user solr(uid=113) by (uid=0)
Oct 08 21:13:23 ocr-02 solr[146145]: Started Solr server on port 8983 (pid=146141). Happy searching!
Oct 08 21:13:24 ocr-02 systemd[1]: Started LSB: Controls Apache Solr as a Service.
```

Anschließend sind noch Konfigurationsdateien und ein Plugin von Kitodo.Presentation ins Verzeichnis von solr zu kopieren:

```
cp -av public/typo3conf/ext/dlf/Configuration/ApacheSolr/configsets/dlf /opt/solr/server/solr/configsets/
mkdir -p /opt/solr/contrib/ocrsearch/lib
cp -av public/typo3conf/ext/dlf/Build/Test/solr/contrib/ocrsearch/lib/solr-ocrhighlighting-0.7.1.jar /opt/solr/contrib/ocrsearch/lib/
```

Siehe auch https://idroot.us/install-apache-solr-debian-11/ und https://docs.typo3.org/p/kitodo/presentation/3.3/en-us/Configuration/Index.html.

## Konfiguration

...