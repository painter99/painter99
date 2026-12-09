[Česká verze](https://github.com/painter99/painter99/blob/main/README.md)

# Pavel Mareš

I have over 15 years of experience in industrial manufacturing — quality control, measurement, defect logging, and control panel operation in a powder coating plant. I am a trained electronics mechanic (vocational apprenticeship). In 2024 I completed a Junior Tester course (Engeto). I am interested in technical work in manufacturing as well as a junior role in IT, testing, or customer support.

## What I am doing now

I run a Linux server at home with Home Assistant in a KVM virtual machine. I keep its configuration out of the UI, in a private git repository: the repository is the source of truth and a Git pull add-on loads it into Home Assistant automatically, so every change has a history and can be rolled back.

Home automation runs on top of that — reminders and notifications that reach my phone, and routines that would otherwise need watching by hand. My own checks watch the machine and report deviations. I back up the whole machine and regularly test restoring from backup.

I manage the server mostly from my phone through the Agora app: I describe the task, an agent carries it out, and I verify the result. The agent has only the permissions I grant it. Heavier work goes to an agent in OpenCode on the server — every task has a scope fixed in advance and a test gate, every change is reviewed by a second model, and changes to the main branch are approved by hand.

## What I work with

- **System and infrastructure** — Debian, systemd, KVM/libvirt, ufw, Tailscale, restic, git, GitHub Actions
- **Home automation** — Home Assistant, YAML and Jinja templates, ntfy
- **Data** — Neo4j, Graphiti (graph memory)
- **AI layer** — OpenCode, Agora, LiteLLM, MCP, Ollama Cloud
- **Languages** — Python, Bash, Kotlin, Java, YAML
- **Testing** — unittest, pytest, shell gates, CI

## Selected projects

- **[agora-pro-setup](https://github.com/painter99/agora-pro-setup)** — an unofficial governance and configuration layer for the Agora AI agent (F-Droid): prompt templates, Active Memory guidance, Skills, and operational documentation.
- **[cad-workshop](https://github.com/painter99/cad-workshop)** — a headless CAD framework: models are built from a text specification, their dimensions are verified by automated tests, and the output is a generated dimensioned drawing.
- **[wsw-olomouc](https://github.com/painter99/wsw-olomouc)** — an Android widget showing the current temperature from Olomouc weather stations; developed with the Agora AI agent, changes go through automated tests and CI, and I verify the result on a real phone.

## Open-source recognition

> "Thanks for offering, and for the thorough writeup in your agora-pro-setup repo... That kind of report is worth more than any test suite I could write."
> — [newo-ether](https://github.com/newo-ether), author of [Agora](https://github.com/newo-ether/Agora), [issue #133](https://github.com/newo-ether/Agora/issues/133#issuecomment-7126076491)

I use Agora daily in real-world workflows and file reproducible bug reports (repro steps, expected vs. actual behavior).

## Earlier work (archived projects)

- **[engeto](https://github.com/painter99/engeto)** — coursework from a software-testing course (2024): automated UI tests and a final project focused on REST API testing.
- **[ai-templates](https://github.com/painter99/ai-templates)** — a collection of structured prompt templates for working with language models; an early precursor to some principles behind Agora Skills.

More archived projects are listed in the [repository overview](https://github.com/painter99?tab=repositories).

## Contact

[LinkedIn](https://linkedin.com/in/pavel-mares-p99)

### A small statement

> I support [Keep Android Open](https://keepandroidopen.org/) — Google is introducing mandatory developer and app registration for distribution outside Google Play (first countries from 9/2026, globally from 2027). As an Android user, I consider platform openness essential. I have submitted a concern to the Czech competition authority and the European Commission (DMA).
