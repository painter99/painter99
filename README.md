[English Version](https://github.com/painter99/painter99/blob/main/README_EN.md)

# Pavel Mareš

Mám více než 15 let zkušeností z průmyslové výroby — kontrola kvality, měření, evidence vad a obsluha řídicích panelů v práškovací lakovně. Jsem vyučený v oboru elektroniky. V roce 2024 jsem absolvoval kurz Junior Tester (Engeto). Zajímá mě technická práce ve výrobě i juniorní pozice v IT, testování nebo zákaznické podpoře.

## Čemu se teď věnuji

Doma provozuji Linux server, na něm Home Assistant ve virtuálním stroji KVM. Konfiguraci nedržím v uživatelském rozhraní, ale v soukromém git repozitáři: ten je zdroj pravdy a doplněk Git pull ji do Home Assistantu automaticky načítá, takže každá změna má historii a dá se vrátit.

Na tom stojí domácí automatizace — připomínky a oznámení, které chodí do telefonu, a rutiny, které by jinak člověk musel hlídat ručně. Provoz hlídají vlastní kontroly, které hlásí odchylky. Celý stroj zálohuji a obnovu ze zálohy pravidelně zkouším.

Server spravuji převážně z telefonu přes aplikaci Agora: úkon zadám, agent ho provede a já ověřím výsledek. Agent má jen ta práva, která mu nastavím. Náročnější úlohy předávám agentovi v OpenCode na serveru — každé zadání má předem daný rozsah a testovací bránu, každou změnu recenzuje druhý model a změny do hlavní větve schvaluji ručně.

## S čím pracuji

- **Systém a infrastruktura** — Debian, systemd, KVM/libvirt, ufw, Tailscale, restic, git, GitHub Actions
- **Domácí automatizace** — Home Assistant, YAML a Jinja šablony, ntfy
- **Data** — Neo4j, Graphiti (grafová paměť)
- **AI vrstva** — OpenCode, Agora, LiteLLM, MCP, Ollama Cloud
- **Jazyky** — Python, Bash, Kotlin, Java, YAML
- **Testování** — unittest, pytest, shellové branky, CI

## Vybrané projekty

- **[agora-pro-setup](https://github.com/painter99/agora-pro-setup)** — neoficiální konfigurační a metodická vrstva pro AI agenta Agora (F-Droid): šablony promptů, doporučení pro Active Memory, Skills a provozní dokumentace.
- **[cad-workshop](https://github.com/painter99/cad-workshop)** — headless CAD framework: modely vznikají podle textové specifikace, jejich rozměry se ověřují automatickými testy a výstupem je generovaný kótovaný výkres.
- **[wsw-olomouc](https://github.com/painter99/wsw-olomouc)** — androidový widget zobrazující aktuální teplotu z olomouckých meteostanic; vyvíjený s podporou AI agenta Agora, změny procházejí automatickými testy a CI, výsledek ověřuji na mobilu.

## Uznání v open source

> „Thanks for offering, and for the thorough writeup in your agora-pro-setup repo... That kind of report is worth more than any test suite I could write."
> — [newo-ether](https://github.com/newo-ether), autor aplikace [Agora](https://github.com/newo-ether/Agora), [issue #133](https://github.com/newo-ether/Agora/issues/133#issuecomment-7126076491)

Aplikaci Agora používám denně v reálném provozu a hlásím k ní reprodukovatelné chyby (repro kroky, očekávané vs. skutečné chování).

## Dřívější práce (archivované projekty)

- **[engeto](https://github.com/painter99/engeto)** — studijní práce z kurzu softwarového testování (2024): automatizované testy uživatelského rozhraní a závěrečný projekt zaměřený na testování REST API.
- **[ai-templates](https://github.com/painter99/ai-templates)** — kolekce strukturovaných šablon promptů pro práci s jazykovými modely; raný předstupeň některých principů, na nichž stojí Agora Skills.

Další archivované projekty najdete v [přehledu repozitářů](https://github.com/painter99?tab=repositories).

## Kontakt

[LinkedIn](https://linkedin.com/in/pavel-mares-p99)

### Krátké stanovisko

> Podporuji iniciativu [Keep Android Open](https://keepandroidopen.org/cs/). Google zavádí povinnou registraci vývojářů a aplikací i pro distribuci mimo Google Play (první země od září 2026, globálně od roku 2027). Jako uživatel Androidu považuji otevřenost platformy za zásadní. Podal jsem podnět k posouzení Úřadu pro ochranu hospodářské soutěže a Evropské komisi v souvislosti s aktem o digitálních trzích (DMA).
