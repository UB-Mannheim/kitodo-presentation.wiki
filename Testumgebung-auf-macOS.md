## Testumgebung auf macOS

Kitodo.Presentation kann nach dieser Anleitung unter macOS installiert und entwickelt werden.

### Installation und Konfiguration Webserver

```
# Installiere Webserver Apache2.
brew install httpd
cat <<eod > $HOMEBREW_PREFIX/etc/httpd/extra/typo3.conf
# Virtual Host für TYPO3

Include $HOMEBREW_PREFIX/etc/httpd/extra/httpd-vhosts.conf

# a2enmod alias authz_core deflate expires filter headers rewrite setenvif
LoadModule deflate_module lib/httpd/modules/mod_deflate.so
LoadModule expires_module lib/httpd/modules/mod_expires.so
LoadModule php_module     lib/httpd/modules/libphp.so
LoadModule rewrite_module lib/httpd/modules/mod_rewrite.so

AddType application/x-httpd-php .php

DirectoryIndex index.php index.html

<FilesMatch \.php$>
    SetHandler application/x-httpd-php
</FilesMatch>

<VirtualHost *:8080>
    DocumentRoot "$HOME/Sites/typo3"
    ServerName local.typo3
    
    <Directory "$HOME/Sites/typo3">
        Options Indexes MultiViews FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    ErrorLog "$HOMEBREW_PREFIX/var/log/httpd/typo3-error_log"
    CustomLog "$HOMEBREW_PREFIX/var/log/httpd/typo3-access_log" common
</VirtualHost>
eod
echo Include $HOMEBREW_PREFIX/etc/httpd/extra/typo3.conf >> $HOMEBREW_PREFIX/etc/httpd/httpd.conf
brew services start httpd
```

Anschließend wird noch in der Datei `/etc/hosts` die Zeile `127.0.0.1 local.typo3` ergänzt. Dafür benötigt man Administratorrechte. Jetzt sollte der Webserver laufen und unter der URL http://local.typo3:8080/ eine leere Seite anzeigen.

### Installation von TYPO3 und Kitodo.Presentation

```
cd $HOME/Sites/typo3
composer config repositories.kitodo git https://github.com/stweil/kitodo-presentation.git
composer require kitodo/presentation:dev-main
vendor/bin/typo3 extension:setup
```