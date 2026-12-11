[Česká verze](https://github.com/painter99/painter99/blob/main/README.md)

# Pavel Mareš

Junior QA tester — looking for a first role in testing, IT support, or technical work in manufacturing. Olomouc, Czech Republic; remote or on-site.

## What I am looking for

- A junior role in QA, testing, or IT support; I am looking for a first opportunity.
- Technical work in manufacturing where quality control and measurement count.
- I bring more than fifteen years of shop-floor practice, the Junior Tester course, and my own projects with tests and CI.

## What I am working on now

- I run a Linux server at home with Home Assistant in KVM; I keep the configuration in a private git repository and deploy it via Git pull.
- I write and extend automations — reminders, summaries, phone notifications — and check them with my own controls.
- I am learning testing: I take my own projects through tests and CI, and I file reproducible bugs in other people's applications.

Server map: [docs/server-map.md](docs/server-map.md)

## What I can show

- **Tests and gates** — in [cad-workshop](https://github.com/painter99/cad-workshop) and [wsw-olomouc](https://github.com/painter99/wsw-olomouc) automated tests check dimensions and behaviour.
- **CI** — changes go through GitHub Actions; a green run is the condition for the next step.
- **Reproducible bug reports** — I file Agora bugs with steps, expected and actual behaviour; the author acknowledged them in [issue #133](https://github.com/newo-ether/Agora/issues/133#issuecomment-7126076491).
- **Git and review** — every change has its own branch and history, review is part of the process.
- **Backup and restore** — I back up the server and regularly test restoring from backup.

Two cases from practice: [case study](docs/case-study.en.md) — how I find a cause and verify a fix.

## How I work

- Small steps: one task, one branch, one commit.
- A gate: tests and a check before a change moves on.
- Review by a second model and manual approval; the agent gets only the permissions I grant.

```mermaid
flowchart TB
    A[Task] --> B[Tests]
    B --> C[Review]
    C --> D[Deploy]
```

## Selected projects

- **[agora-pro-setup](https://github.com/painter99/agora-pro-setup)** — shows I can describe a bug so the app's author can act on it.
- **[cad-workshop](https://github.com/painter99/cad-workshop)** — shows I can turn a requirement into a measurable criterion and have tests verify it.
- **[wsw-olomouc](https://github.com/painter99/wsw-olomouc)** — shows I can carry a change through tests and CI to verification on a device.

## Technologies

- **Daily** — Debian, systemd, Home Assistant, YAML and Jinja, git, GitHub Actions
- **Scripts and tests** — Python, Bash; unittest, pytest, shell gates
- **Basics** — Kotlin, Java (a course and one Android project)
- **Marginal** — Neo4j, Graphiti, MCP

An AI agent helps me write the code; I understand it because every change goes through tests and review.

## Background

Fifteen-plus years in industrial manufacturing: quality control, measurement, defect logging, and control panel operation in a powder coating plant. Trained electronics mechanic. In 2024 I completed the Junior Tester course (Engeto); my [coursework](https://github.com/painter99/engeto) is in the repository.

## Recognition

> "Thanks for offering, and for the thorough writeup in your agora-pro-setup repo... That kind of report is worth more than any test suite I could write."
> — [newo-ether](https://github.com/newo-ether), author of [Agora](https://github.com/newo-ether/Agora), [issue #133](https://github.com/newo-ether/Agora/issues/133#issuecomment-7126076491)

## Contact

[LinkedIn](https://linkedin.com/in/pavel-mares-p99)

## Keep Android Open

I support the [Keep Android Open](https://keepandroidopen.org/) initiative for an open Android platform.
