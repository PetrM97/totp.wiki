# Demo

Demonstrační aplikace využívá [PHP](https://php.net/) a php-curl modulu pro komunikaci s REST serverem. Dodatečně je pak využívána knihovna [clipboard.js](https://clipboardjs.com/) a [Google Chart API](https://developers.google.com/chart/infographics/docs/qr_codes) pro vykreslení QR kódů pro [Google Authenticator](https://github.com/google/google-authenticator). Také doporučuji použít [Apache](https://www.apache.org/) místo integrovaného PHP serveru.

### Instalace
Před instalací demo serveru je potřeba mít v lokálním adresáři kopii celého repozitáře (podle [této stránky](kompilace#stažení)). Také je potřeba mít spuštěný [REST server](server) kvůli funkčnosti ukázkové aplikace.

Pro spuštění serveru je potřeba mít nainstalován [PHP](https://php.net/) a php-curl. Instalaci si můžete vyzkoušet na stránce [Termbox](https://termbox.io/), kde lze na 3 hodiny využít zdarma virtuální linuxový terminál s jedním veřejným HTTP portem. 

V Ubuntu lze vše nainstalovat zadáním 
```
sudo apt-get install php php-curl apache2 libapache2-mod-php
```
Tím se nainstaluje nejnovější PHP, php-curl i Apache.
Ve Windows je potřeba konfigurační soubor `php.ini` (řádek 878) nastavit tak, aby PHP používalo `php_curl.dll` knihovnu.

Poté případně upravte `/etc/apache2/ports.conf` a `/etc/apache2/sites-available/000-default.conf` a restartujte Apache pomocí příkazu `apache2ctl restart`. Pokud používáte Termbox, jako port zadejte číslo portu uvedené v proměnné $PORT (pravděpodobně 2000) v obou konfiguračních souborech.

Ujistěte se také, že ve složce `demo` lze číst, vytvářet i spouštět soubory a případně upravte pomocí `chmod`.

Poté stačí v prohlížeči otevřít danou adresu (u Termbox uvedená dole), kde by se měl zobrazit přihlašovací dialog.

