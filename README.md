# Ethical Hacking Practice Notebook

![License](https://img.shields.io/badge/license-Apache%202.0-blue)
![Focus](https://img.shields.io/badge/focus-ethical%20hacking-success)
![Status](https://img.shields.io/badge/status-learning%20in%20progress-yellow)

A structured journal for learning ethical hacking: concise cheatsheets, reusable lab reports and daily notes, for **authorized practice only**.

> [!WARNING]
> Use this material only on systems you own or have written permission to test. Read [Ethics and Scope](docs/ethics-and-scope.md) first.

## Contents

| Section | What is inside |
|---|---|
| [Ethics and Scope](docs/ethics-and-scope.md) | Rules to follow before any test |
| [Lab Setup](docs/lab-setup.md) | Android, Termux and Kali NetHunter environment |
| [Learning Roadmap](docs/learning-roadmap.md) | Topics and progress checklist |
| Cheatsheets | [Linux](cheatsheets/linux.md), [Networking](cheatsheets/networking.md), [Nmap](cheatsheets/nmap.md), [Web testing](cheatsheets/web-testing.md) |
| [Labs](labs/README.md) | One report for each practical exercise |
| [Notes](notes/README.md) | Daily learning journal |
| Templates | [Lab report](templates/lab-report.md), [Daily note](templates/daily-note.md) |

## Workflow

1. **Scope:** confirm the target is yours, a lab, or explicitly permitted.
2. **Practice:** run the exercise and note each command.
3. **Record:** copy a template into `labs/` or `notes/`.
4. **Clean:** remove IP addresses, tokens, passwords and personal data.
5. **Commit:** one topic per commit with a clear message.

## Repository Structure

```text
.
├── cheatsheets/   Quick command references
├── docs/          Ethics, setup and roadmap
├── labs/          Practical lab reports
├── notes/         Daily learning notes
└── templates/     Reusable report formats
```

## License

Released under the [Apache License 2.0](LICENSE).
