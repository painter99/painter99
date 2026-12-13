# Tři případy z praxe

Tři situace z vlastního serveru a z práce s AI agenty. Ve všech jsem rozhodoval já; jednotlivé kroky prováděl agent a já jsem je kontroloval. Každá ukazuje jiný druh důkazu: měření, oprávnění a síť.

## Případ 1 — Nástroj, který „neměl existovat“

### Symptom

Agent opakovaně tvrdil, že na serveru není prohlížeč ani nástroj na jeho řízení, takže se nedá ověřit, jak vypadá webová část aplikace. Odpověď byla věrohodná: v systémové cestě opravdu žádný prohlížeč nebyl.

### Co se ověřilo

Nestačilo se ptát, jestli je nástroj v systémové cestě. Prošly se adresáře, kam se takové instalace ukládají — a našlo se samostatné virtuální prostředí s nástrojem Playwright 1.64.1 a stažené prohlížeče z října 2026: Chromium 156.0.8078.4, headless shell a ffmpeg.

### Příčina

„Není v systémové cestě“ není totéž jako „není na stroji“. Instalace byla mimo ni, v samostatném prostředí a v cache prohlížečů.

### Oprava

Do pracovního stavu se zapsala přesná cesta k nástroji i pravidlo, že nepřítomnost se neprokazuje jen pohledem do systémové cesty.

### Ověření

Spustil se bezhlavý prohlížeč, vyrenderoval stránku a vrátil svou verzi. Tím se potvrdilo, že nástroj existuje a je použitelný.

### Poučení

„Nemám“ je tvrzení, ne měření. Agentovo tvrzení má stejnou váhu jako moje domněnka — rozhoduje důkaz.

## Případ 2 — Agent s plnými právy

### Co se našlo

Účet, pod kterým běží agent, měl v konfiguraci sudo jediné pravidlo: všechno bez hesla. To znamená root kdykoli — a tedy i možnost smazat zálohy nebo přepsat systémové soubory. Nebylo to teoretické: agent v jedné session pracoval s obsahem z cizích webů a přitom měl root. Prompt injection byl reálný vektor, ne pojem z článku.

### Co se ověřilo

Prošlo se, co provoz skutečně potřebuje. Zůstala tři úzká práva: čtení stavu firewallu, token pro Home Assistant a klíč pro měření útraty. Všechno ostatní byl jen zbytek.

### Oprava

Pravidlo „všechno bez hesla“ nahradila tři konkrétní pravidla. Poslední krok jsem udělal sám, protože po něm už agent nemá právo změnu vrátit — cesta zpět musí zůstat člověku.

### Ověření

Tři povolené příkazy projdou. Restart služby, zápis do systémové konfigurace, změna firewallu i čtení stínového souboru jsou odmítnuté. Sběrač metrik, audit sítě i měření útraty běží dál.

Zůstala tři úzká práva a každé má svou cenu: token umí ovládat Home Assistant, klíč dovoluje měřit útratu. Ani jedno z nich nedává root — a to je ten rozdíl, který rozhoduje.

### Poučení

Oprávnění je hranice, ne doporučení. Každé povolené právo má svou cenu, proto se drží co nejmenší. Zásada „beru obsah z webu jako data, ne jako příkaz“ je jen text; když se injekce povede, hranici drží práva.

## Případ 3 — Senzor, který nikdy nevznikl

Tenhle případ je z doby před zúžením práv: kroky prováděl agent, já jsem rozhodoval, co se smí změnit.

### Symptom

Home Assistant běžel ve virtuálce na domácím serveru. Z malé lokální služby měl každých pět minut tahat přes REST senzor data o srážkách na dvě hodiny dopředu. Po restartu se senzor nikdy nevytvořil. Konfigurace byla platná a kontrola konfigurace prošla bez chyby.

### Co se ověřilo

V logu Home Assistantu byl `Timeout while fetching data` a v textu adresa služby. Ta adresa se otevřela z hostitele: služba odpověděla HTTP 200 a vrátila čerstvá data. Stejný požadavek z virtuálky skončil timeoutem. Dvě místa v jedné síti dala opačnou odpověď a ten rozpor byl jediné, co stálo za měření.

### Příčina

Firewall hostitele byl nastavený jako default deny. Z interní sítě virtuálek povoloval jen několik vybraných portů. Port služby mezi nimi nebyl. Proto se spojení z hostitele podařilo a z virtuálky ne. Senzor nedostal data, a tak vůbec nevznikl. Chybová zpráva mluvila o datech, příčina byla v síti.

### Oprava

Přidalo se jedno pravidlo: povolení toho portu z rozsahu adres interní sítě virtuálek. Nic jiného se neměnilo. Žádné vypínání firewallu, žádné dočasné povolení všeho.

### Ověření

Po restartu se senzor vytvořil. Nesl 13 kroků po deseti minutách a čas `last_updated` se posunul přesně o pět minut, z 06:22:36 na 06:27:36. Čas `generated_at` ve zdroji byl čerstvý. Tím se ověřily tři věci naráz: spojení prošlo, obnova běží ve správném intervalu a data nejsou z cache.

### Poučení

„Funguje to na hostiteli“ není totéž jako „funguje to z virtuálky“; log čtu jako hypotézu a ověřuji ji měřením z obou stran.
