# Linux Cheatsheet

## Files and Folders

| Command | Purpose |
|---|---|
| `pwd` | Show current folder |
| `ls -la` | List all files with details |
| `cd folder` | Change folder |
| `mkdir -p a/b` | Create nested folders |
| `cp source target` | Copy |
| `mv source target` | Move or rename |
| `rm file` | Delete (no undo) |
| `find . -name "*.log"` | Find files by name |
| `grep -rn "text" .` | Search inside files |

## Permissions

| Command | Purpose |
|---|---|
| `chmod u+x script.sh` | Let the owner run it |
| `chmod 600 key` | Owner can read and write only |
| `chown user:group file` | Change ownership |

Values: read = 4, write = 2, execute = 1.

## System

| Command | Purpose |
|---|---|
| `whoami`, `id` | Current user and groups |
| `uname -a` | Kernel information |
| `ps aux` | Running processes |
| `df -h` | Disk usage |
| `history` | Previous commands |
| `man command` | Manual page |
