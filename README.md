# Linux Command Cheatsheet

My personal reference of Linux terminal commands, built while learning
cybersecurity through the OverTheWire Bandit wargame.

## Why this exists
I'm learning Linux and security from scratch. Every time I learn a
command, I add it here with a short example so I never forget it.

## Navigation
| Command | What it does | Example |
|---|---|---|
| `pwd` | Show which folder I'm in | `pwd` |
| `ls` | List files | `ls -la` (shows hidden files too) |
| `cd` | Change folder | `cd Documents` |
| `cd ..` | Go up one folder | `cd ..` |

## Reading files
| Command | What it does | Example |
|---|---|---|
| `cat` | Show a file's content | `cat notes.txt` |
| `file` | Show a file's type | `file mystery` |
| `find` | Search for files | `find . -size 33c` |

## Useful tricks
- `cat ./-` reads a file literally named `-`
- `cat "my file"` reads a filename that has spaces
- `ls -a` reveals hidden files (names starting with `.`)

## What I learned
- Linux treats everything as a file.
- "Hidden" is not "secure" — hidden files are easy to find.
- The terminal splits words at spaces, so quotes keep a name in one piece.

## Source
Practice from [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
