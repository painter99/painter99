[English Version](https://github.com/painter99/painter99/blob/main/README_EN.md)

# Pavel Mareš

Junior QA tester — hledám práci v testování, IT podpoře nebo v technické práci ve výrobě. Olomouc, remote i on-site.

## Co hledám

- Juniorní pozici v QA, testování nebo IT podpoře; hledám první zkušenost.
- Technickou práci ve výrobě, kde se uplatní kontrola kvality a měření.
- Nabízím více než patnáct let praxe z výroby, kurz Junior Tester a vlastní projekty s testy a CI.

## Čím se teď zabývám

- Doma provozuji Linux server s Home Assistantem v KVM; konfiguraci držím v soukromém gitu a nasazuji přes Git pull.
- Píšu a rozšiřuji automatizace — připomínky, přehledy, notifikace do telefonu — a hlídám je vlastními kontrolami.
- Učím se testování: svoje projekty ženu přes testy a CI, u cizích aplikací hlásím reprodukovatelné chyby.

Mapa serveru: [docs/server-map.md](docs/server-map.md)

## Co umím doložit

- **Testy a brány** — v [cad-workshop](https://github.com/painter99/cad-workshop) a [wsw-olomouc](https://github.com/painter99/wsw-olomouc) hlídají rozměry a chování automatické testy.
- **CI** — změny procházejí GitHub Actions; zelený běh je podmínka dalšího kroku.
- **Reprodukovatelné bug reporty** — k Agoře hlásím chyby s kroky a očekávaným i skutečným chováním; autor je ocenil v [issue #133](https://github.com/newo-ether/Agora/issues/133#issuecomment-7126076491).
- **Git a review** — každá změna má vlastní větev a historii, review je součástí postupu.
- **Zálohy a obnova** — server zálohuji a obnovu ze zálohy pravidelně zkouším.

Dva případy z praxe: [case study](docs/case-study.md) — jak hledám příčinu a jak ověřuji opravu.

## Jak pracuji

- Malé kroky: jedno zadání, jedna větev, jeden commit.
- Brána: testy a kontrola, než změna postoupí dál.
- Review druhým modelem a ruční schválení; agent má jen práva, která mu dám.

```mermaid
flowchart TB
    A[Zadání] --> B[Testy]
    B --> C[Review]
    C --> D[Nasazení]
```

## Vybrané projekty

- **[agora-pro-setup](https://github.com/painter99/agora-pro-setup)** — dokazuje, že umím popsat chybu tak, aby s ní autor aplikace mohl pracovat.
- **[cad-workshop](https://github.com/painter99/cad-workshop)** — dokazuje, že umím převést požadavek na měřitelné kritérium a nechat ho ověřit testy.
- **[wsw-olomouc](https://github.com/painter99/wsw-olomouc)** — dokazuje, že umím dotáhnout změnu přes testy a CI až k ověření na zařízení.

## Technologie

- **Denně** — Debian, systemd, Home Assistant, YAML a Jinja, git, GitHub Actions
- **Skripty a testy** — Python, Bash; unittest, pytest, shellové branky
- **Základy** — Kotlin, Java (kurz a jeden Android projekt)
- **Okrajově** — Neo4j, Graphiti, MCP

Kód mi pomáhá psát AI agent; rozumím mu proto, že každá změna projde testy a review.

## Zázemí

Více než patnáct let v průmyslové výrobě: kontrola kvality, měření, evidence vad a obsluha řídicích panelů v práškovací lakovně. Vyučený elektronik. V roce 2024 jsem absolvoval kurz Junior Tester (Engeto); [práce z kurzu](https://github.com/painter99/engeto) jsou v repozitáři.

## Uznání

> „Thanks for offering, and for the thorough writeup in your agora-pro-setup repo... That kind of report is worth more than any test suite I could write.“
> — [newo-ether](https://github.com/newo-ether), autor aplikace [Agora](https://github.com/newo-ether/Agora), [issue #133](https://github.com/newo-ether/Agora/issues/133#issuecomment-7126076491)

## Kontakt

[LinkedIn](https://linkedin.com/in/pavel-mares-p99)

## Keep Android Open

Podporuji iniciativu [Keep Android Open](https://keepandroidopen.org/cs/) za otevřenost platformy Android.
