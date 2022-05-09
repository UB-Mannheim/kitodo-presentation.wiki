# Installationsanleitungen

1. Grundinstallation und Systemvorraussetzungen
2. Installation Kitodo.Presentation
3.
4. 

## Installation Kitodo.Presentation
Im Folgenden wird die Installation der TYPO3-Extension [Kitodo.Presentation (dlf)](https://extensions.typo3.org/extension/dlf/) gezeigt.

    cd /var/www/dfgviewer
    sed -i s/7.2/7.4/ composer.json
    composer require kitodo/presentation
    vendor/bin/typo3 extensionmanager:extension:install dlf

Damit wird die neuste Version von Kitodo.Presentation installiert. Will man eine andere Version installieren muss man den composoer aufruf entsprechend anpassen. Hier am Beispiel für Presentation 3.3.x

    composer require kitodo/presentation:^3.3

...