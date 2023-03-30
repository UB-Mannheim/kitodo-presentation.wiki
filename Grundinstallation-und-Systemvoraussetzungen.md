# Installationsanleitungen

1. [Grundinstallation und Systemvoraussetzungen](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Grundinstallation-und-Systemvoraussetzungen)
2. Installation der Erweiterungen: (_eine Option wählen_)  
2a. [Installation Kitodo.Presentation](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation)  
2b. [Installation Kitodo.Presentation mit DFG Viewer als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-als-Beispielanwendung)  
2c. [Installation Kitodo.Presentation mit DFG Viewer und OCR On Demand als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-und-OCR-On-Demand-als-Beispielanwendung)  

# Grundinstallation und Systemvoraussetzungen

Voraussetzung ist ein Server / PC mit **Linux**, **Apache 2.4**, **MariaDB** und **PHP 7**, eine Konfiguration, die auch als [LAMP](https://de.wikipedia.org/wiki/LAMP_(Softwarepaket)) bezeichnet wird. Empfohlen werden aktuelle Linux-Distributionen von Debian, Ubuntu oder vergleichbare. [WSL](https://de.wikipedia.org/wiki/Windows-Subsystem_f%C3%BCr_Linux) unter Windows ist ebenfalls möglich.

Superuser Rechte vorausgesetzt (`sudo` oder `sudo su`).

## Installation Apache 2.4 & MariaDB
    apt update
    apt install apache2 mariadb-server
Apache Service: `service apache2 status|start|stop|restart|reload`   
DB Service: `service mysql status|start|stop|restart`   

## Installation PHP
Zusätzlich sind die folgenden Pakete zu installieren:

    apt install libapache2-mod-php php-curl php-gd php-intl php-mysql php-xml php-zip

Und folgende Apache2-Module zu aktivieren:

    a2enmod expires headers rewrite

Anschließend muss noch die Lokalisierung definiert werden:

    apt install locales
    sed -i '/en_US.UTF-8/s/^# //g' /etc/locale.gen
    locale-gen

# Installation TYPO3

## Datenbank und Datenbankbenutzer einrichten
Als nächstes wird die Datenbank erstellt und ein Nutzer für Typo3 angelegt:

    # Erstelle eine neue datenbank "dfgviewer" mit dem user "TYPO3":
    mysqladmin create dfgviewer
    mysql --execute="GRANT ALL ON dfgviewer.* TO typo3@localhost IDENTIFIED BY 'password';"

## Installation TYPO3 release 10
Nun wird TYPO3 Version 10.4.x installiert. Die Installation muss (!) mit Composer erfolgen.

    # Installiere TYPO3 r10 im 'dfgviewer' Verzeichnis:
    cd /var/www
    apt install composer
    composer create-project typo3/cms-base-distribution:^10 dfgviewer
    touch dfgviewer/public/FIRST_INSTALL
    chown -R www-data: dfgviewer
    cd /var/www/html
    ln -s ../dfgviewer/public/* .
    ln -s ../dfgviewer/public/.htaccess

Nun müssen noch einige PHP-Einstellungen vorgenommen werden: (einige Befehle sind möglicherweise nicht auf allen Distributionen vorhanden, so dass die mods manuell kopiert/verschoben werden müssen)

    # Aktiviere php7.4 (php8.1 von Debian bookworm funktioniert nicht!).
    # Normalerweise nicht notwendig, da es automatisch aktiviert wird.
    a2enmod php7.4

    # Füge eine apache2 Konfiguration hinzu:
    nano /etc/apache2/sites-available/dfgviewer.conf
    # write into the config file:
      <Directory /var/www/>
          AllowOverride All
      </Directory>

    # Aktiviere die config:
    a2ensite dfgviewer

    # Starte den apache2 Service neu:
    service apache2 restart

## TYPO3 setup

Nun ruft man http://localhost/ (oder http://localhost/typo3/install.php) mir dem Browser auf. Das [TYPO3 Install Tool](https://docs.typo3.org/m/typo3/guide-installation/9.5/en-us/QuickInstall/TheInstallTool/Index.html) sollte angezeigt werden. Lesen und beheben Sie alle Probleme, die in der Umgebungsübersicht angezeigt werden.
Einige Probleme können z. B. sein:
#### Problem _Low PHP script execution time_ and _PHP max_input_vars very low_ (_max_execution_time_ & _max_input_vars_):
Ist auf diese Weise zu beheben:

    #create new modification file:
    nano /etc/php/7.4/mods-available/typo3.ini

Ergänzen: (bzw. die auf der Seite angezeigten Werte [wiki](https://docs.typo3.org/m/typo3/tutorial-getting-started/main/en-us/SystemRequirements/Index.html))

    ;Settings for Typo3:
    max_execution_time=240
    max_input_vars=1500

Datei speichern (`Ctrl+S`), mod aktivieren apache2 service neu starten:

    phpenmod typo3
    service apache2 restart

#### Problem _PHP xdebug.max_nesting_level is low_:
Um das Problem zu beheben, bearbeiten Sie die xdebug-Konfiguration im apache2 conf-Verzeichnis:

    nano /etc/php/7.4/apache2/conf.d/20-xdebug.ini

Und fügen Sie folgende Zeile hinzu:

    xdebug.max_nesting_level = 500

Datei speichern  (`Ctrl+S`) und apache2 service neu starten:

    service apache2 restart

Laden Sie die Seite neu und befolgen Sie die folgenden Anweisungen. Übrigens: Der DB-Benutzer war zuvor auf _typo3@localhost_ mit PW _password_ !
Wenn Sie das Installationsprogramm eine Seite zu Testzwecken erstellen lassen, müssen Sie dessen Seitenkonfiguration zurücksetzen:
_Backend -> Site Management -> Sites -> [Created Site] -> Delete Site Configuration_
Sonst wird die Seite nicht richtig geladen!

## TYPO3 image processing setup (_optional_)

    apt install ghostscript graphicsmagick graphicsmagick-imagemagick-compat

## Hilfe für Fehlersuche

* https://www.typo3lexikon.de/typo3-tutorials/fehlermeldungen/oops-an-error-occurred.html

