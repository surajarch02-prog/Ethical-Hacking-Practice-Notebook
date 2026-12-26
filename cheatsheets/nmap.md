# Nmap Cheatsheet

> Scan only permitted targets.

| Command | Purpose |
|---|---|
| `nmap target` | Scan the 1,000 most common TCP ports |
| `nmap -sT target` | TCP connect scan, no root needed |
| `sudo nmap -sS target` | SYN scan, needs root |
| `nmap -p 22,80,443 target` | Scan chosen ports |
| `nmap -p- target` | Scan all TCP ports |
| `nmap -sV target` | Detect service versions |
| `nmap -sC target` | Run default scripts |
| `nmap -oN result.txt target` | Save output to a file |

## Port States

| State | Meaning |
|---|---|
| open | A service is accepting connections |
| closed | Reachable, but no service is listening |
| filtered | A firewall or filter blocks the check |
