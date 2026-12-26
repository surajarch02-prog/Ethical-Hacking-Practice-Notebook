# Lab Setup

A lab that can be run from an Android phone.

| Layer | Tool |
|---|---|
| Device | Android phone |
| Terminal | [Termux](https://termux.dev) |
| Security distribution | [Kali NetHunter Rootless](https://www.kali.org/docs/nethunter/nethunter-rootless/) |

## Termux Basics

```bash
pkg update && pkg upgrade
pkg install git nmap curl
git clone https://github.com/surajarch02-prog/Ethical-Hacking-Practice-Notebook.git
```

## Limits Without Root

- Raw-packet scans such as `nmap -sS` do not work. Use `nmap -sT`.
- Monitor mode and packet injection are not available.
- Android restricts access to some network information.

Use a computer with a virtual machine for exercises that need these.
