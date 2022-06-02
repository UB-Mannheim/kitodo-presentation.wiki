# Installationsanleitungen

1. [Grundinstallation und Systemvorraussetzungen](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Grundinstallation-und-Systemvorraussetzungen)
2. Installation der Erweiterungen: (_eine Option wählen_)  
2a. [Installation Kitodo.Presentation](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation)  
2b. [Installation Kitodo.Presentation mit DFG Viewer als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-als-Beispielanwendung)  
2c. [Installation Kitodo.Presentation mit DFG Viewer und OCR On Demand Testcode als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-und-OCR-On-Demand-Testcode-als-Beispielanwendung)  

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

## Konfiguration

...