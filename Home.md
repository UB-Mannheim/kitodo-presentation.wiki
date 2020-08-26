# Kitodo.Presentation

## Installation mit DFG Viewer als Beispielanwendung

Voraussetzung ist ein Server / PC mit Linux, Apache 2.4, MariaDB (zu klären: funktioniert alternativ auch SQLite für Testinstallationen?) und PHP 7, eine Konfiguration, die auch als [LAMP](https://de.wikipedia.org/wiki/LAMP_(Softwarepaket)) bezeichnet wird. Empfohlen werden die Linux-Distributionen Debian, Ubuntu oder vergleichbare.

Zusätzlich sind die folgenden Debian-Pakete zu installieren: php7.4-gd, php7.4-intl, php7.4-zip.

Zunächst wird TYPO3 Version 9.5 installiert. Die Installation muss mit Composer erfolgen. Achtung! Neuere Versionen von TYPO3 werden momentan nicht unterstützt.

Anschließend installiert man die TYPO3-Extension DFG Viewer. Zu klären: Installation in TYPO3 oder Installation mit Composer?

## Links

* https://github.com/slub/dfg-viewer/
* https://github.com/kitodo/kitodo-presentation
* https://get.typo3.org/version/9.5.20
* https://docs.typo3.org/m/typo3/guide-installation/master/en-us/QuickInstall/Composer/Index.html
* https://extensions.typo3.org/extension/dfgviewer/
* https://docs.typo3.org/p/slub/dfgviewer/5.1/en-us/
