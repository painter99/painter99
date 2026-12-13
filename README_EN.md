[Česká verze](https://github.com/painter99/painter99/blob/main/README.md)

# Pavel Mareš

I run a Linux server at home with Home Assistant and I watch what the agents do on it: changes go through tests and review, and I decide what gets deployed. I am looking for a junior role in QA, IT support, or technical quality control in manufacturing.

## What I enjoy

- The server runs Debian, Home Assistant runs in a KVM virtual machine, and the configuration lives in git, so the state can be repeated from history.
- Home Assistant handles my reminders, a daily overview, and phone notifications.
- When something breaks, I measure before I touch the configuration; I treat a log as a hypothesis and verify it from both sides.
- On my own projects I insist on tests and CI; in other people's applications I file reproducible bugs.

## What came out of it

- Server map: [docs/server-map.md](docs/server-map.md).
- Three cases from practice: [docs/case-study.en.md](docs/case-study.en.md).
- [agora-pro-setup](https://github.com/painter99/agora-pro-setup) — setup and rules for an AI agent: prompt templates, Skills, and documentation.
- [cad-workshop](https://github.com/painter99/cad-workshop) — a 3D model, a drawing, and dimension tests.
- [wsw-olomouc](https://github.com/painter99/wsw-olomouc) — tests and CI for changes deployed to a device.

## What I can show

- Tests and CI in cad-workshop and wsw-olomouc check dimensions and behaviour.
- Reproducible bug reports for Agora: steps, expected and actual behaviour. The author acknowledged them in [issue #133](https://github.com/newo-ether/Agora/issues/133#issuecomment-7126076491): "That kind of report is worth more than any test suite I could write."
- In the Agora open-source project I have [13 issues filed as of 13 Dec 2026](https://github.com/newo-ether/Agora/issues?q=is%3Aissue+author%3Apainter99), 5 of them bugs.
- Backup and restore test: I back up the server and I have tested restoring it, not just that a backup exists.

## How I work

- Small steps: one task, one branch, one commit.
- A gate: tests and review before a change moves on; I decide what gets deployed.
- The agent gets only the permissions I grant; anything that cannot be undone is done by a human.
- The agent writes the code; my job is the brief and verifying the result.
- I read what the agent does — its steps, not just its summary: whether it touches access and secrets, bypasses approved procedures, or leaves out something important.
- "Done" without evidence is not done — I want a log, a timestamp, or a state.

## What I use

Debian, systemd, Home Assistant, YAML and Jinja, git — daily, in production.

## Background

Fifteen-plus years in manufacturing: quality control, measurement, defect logging, and control panel operation in a powder coating plant. Trained electronics mechanic, 2024 Junior Tester course (Engeto); [coursework](https://github.com/painter99/engeto).

## Contact

[LinkedIn](https://linkedin.com/in/pavel-mares-p99)

## Keep Android Open

I support the [Keep Android Open](https://keepandroidopen.org/) initiative for an open Android platform.
