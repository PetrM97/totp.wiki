[<Zpět](home)

Demonstrační aplikace využívá [PHP](https://php.net/), php-curl pro komunikaci s REST serverem. Dodatečně je pak využívána knihovna [clipboard.js](https://clipboardjs.com/) a [Google Chart API](https://developers.google.com/chart/infographics/docs/qr_codes) pro vykreslení QR kódů pro [Google Authenticator](https://github.com/google/google-authenticator).

## Instalace
Před instalací demo serveru je potřeba mít v lokálním adresáři kopii celého repozitáře (podle [této stránky](kompilace#stažení)). Také je potřeba mít spuštěný [REST server](server) kvůli funkčnosti ukázkové aplikace.

Pro spuštění serveru je potřeba mít nainstalován [PHP](https://php.net/) a php_curl. Instalaci si můžete vyzkoušet na stránce [Termbox](https://termbox.io/), kde lze na 3 hodiny využít zdarma virtuální linuxový terminál.

V Ubuntu lze vše nainstalovat zadáním 
```
sudo apt-get install php php-curl
```
Tím se nainstaluje nejnovější PHP a php-curl.
Občas je potřeba v konfiguračním souboru `php.ini` (řádek 878) nastavit, aby PHP používalo php_curl knihovnu.

