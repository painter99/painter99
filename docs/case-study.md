# Dva případy z praxe

Dva problémy z vlastního serveru a z vlastního kódu. Oba nejdřív vypadaly jako něco jiného. V obou jsem měřil dřív, než jsem cokoli změnil.

## Případ 1 — Senzor, který nikdy nevznikl

### Symptom

Home Assistant běžel ve virtuálce na domácím serveru. Z malé lokální služby měl každých pět minut tahat přes REST senzor data o srážkách na dvě hodiny dopředu. Po restartu se senzor nikdy nevytvořil. Konfigurace byla platná a kontrola konfigurace prošla bez chyby.

### Co jsem změřil

V logu Home Assistantu byl `Timeout while fetching data` a v textu adresa služby. Tu adresu jsem otevřel z hostitele: služba odpověděla HTTP 200 a vrátila čerstvá data. Stejný požadavek z virtuálky skončil timeoutem. Dvě místa v jedné síti dala opačnou odpověď a ten rozpor byl jediné, co stálo za měření.

Přestal jsem hádat a prošel cestu po vrstvách. Ověřil jsem, že služba běží a odpovídá, že adresa je stejná a že se liší jen místo, odkud se ptám. Z věty „nefunguje senzor“ se stala věta „nefunguje spojení z virtuálky na jeden port“.

### Příčina

Firewall hostitele byl nastavený jako default deny. Z interní sítě virtuálek povoloval jen několik vybraných portů. Port služby mezi nimi nebyl. Proto se spojení z hostitele podařilo a z virtuálky ne. Senzor nedostal data, a tak vůbec nevznikl. Chybová zpráva mluvila o datech, příčina byla v síti.

### Oprava

Přidal jsem jedno pravidlo: povolení toho portu z rozsahu adres interní sítě virtuálek. Nic jiného jsem neměnil. Žádné vypínání firewallu, žádné dočasné povolení všeho.

### Ověření

Po restartu se senzor vytvořil. Nesl 13 kroků po deseti minutách a čas `last_updated` se posunul přesně o pět minut, z 06:22:36 na 06:27:36. Čas `generated_at` ve zdroji byl čerstvý. Tím jsem ověřil tři věci naráz: spojení prošlo, obnova běží ve správném intervalu a data nejsou z cache.

### Poučení

„Funguje to na hostiteli“ není totéž jako „funguje to z virtuálky“; log čtu jako hypotézu a ověřuji ji měřením z obou stran.

## Případ 2 — Graf, který se nekreslil

### Symptom

Karta počasí měla kreslit sloupcový graf srážek na příští dvě hodiny. Data chodila, řádek s hodnotami existoval, ale místo grafu byla jen věta „v příštích 2 h nic“.

### Co jsem změřil

Nejdřív jsem zkontroloval vstup: data v entitě byla, aktuální a ve správném tvaru. Pak jsem se podíval na výstup, který člověk vidí, a ten chyběl. Otevřel jsem kód karty a hledal místo, kde se rozhoduje mezi grafem a textem. Našel jsem podmínku, která při nulovém součtu vrátila text místo SVG.

Potom jsem zkontroloval, jak často je součet nulový. Kroky srážek jsou skoro pořád nulové, takže podmínka platila téměř vždy. Graf se tedy nekreslil nikdy, ne jen občas.

### Příčina

V kódu byla zkratka. Kdo ji psal, chtěl ušetřit místo pro suchý stav, ale rozhodoval se podle součtu hodnot, ne podle toho, jestli má smysl kreslit. Nulový součet není výjimka, je to normální stav. Zkratka proto sebrala i běžný případ.

### Oprava

Zkratku jsem zrušil. Suchý stav teď znamená rovnou nulovou čáru v grafu a krátkou větu v hlavičce. SVG se kreslí vždycky, jen s jinými daty.

### Ověření

Kartu jsem vykreslil bezhlavým prohlížečem nad živými daty. V suchém stavu se kreslil jeden sloupec s osou 07:40 / 08:40 / 09:40. Druhý běh jsem pustil se srážkami a zkontroloval, že se sloupce změnily podle dat. Ověřoval jsem výstup, ne vstup.

### Poučení

Testovat data nestačí; testovat je potřeba výstup, který člověk skutečně vidí.
