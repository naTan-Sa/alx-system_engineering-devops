# 0x00. Shell, basics

## About the Project

This project is part of the **ALX System Engineering & DevOps** curriculum. It covers the basics of shell scripting using Bash on Ubuntu 20.04 LTS. The main goal is to understand fundamental shell concepts and practice common commands and scripting techniques.

---

## Project Details

- **Topic:** Shell, Bash scripting
- **Weight:** 1
- **Duration:** Jun 11, 2024 8:00 PM - Jun 12, 2024 8:00 PM
- **Auto-review score:** 75/75 mandatory, 20/25 optional
- **Overall score:** 180% (Mandatory 100%, Optional 80%)

---

## What I Learned

- What a shell is and how it differs from a terminal
- How to use shell prompts and command history
- Basic navigation commands: `cd`, `pwd`, `ls`
- Understanding hidden files (`.` prefix) and special directories (`.`, `..`, `/`, `~`)
- File manipulation commands: `cp`, `mv`, `rm`, `mkdir`
- Working with links: symbolic vs hard links
- Reading man pages and using `help` and `man`
- Bash keyboard shortcuts
- Writing simple scripts with the correct format (`#!/bin/bash`)
- File permission basics (making scripts executable)
- Using wildcards and options with commands

---

## Requirements

- Use only `vi`, `vim`, or `emacs` as editors
- Scripts must run on Ubuntu 20.04 LTS
- Each script must be exactly two lines:
  - First line: `#!/bin/bash`
  - Second line: actual command(s)
- Scripts must be executable (`chmod u+x`)
- No use of backticks, `&&`, `||`, or `;` operators
- Write a README.md at project root and inside project folder explaining scripts

---

## Files & Scripts Overview

| Filename                | Description                                                        |
|-------------------------|--------------------------------------------------------------------|
| `0-current_working_directory` | Prints the absolute path of the current working directory         |
| `1-listit`              | Lists files in the current directory                               |
| `2-bring_me_home`       | Changes directory to the user’s home                               |
| `3-listfiles`           | Lists files in long format                                         |
| `4-listmorefiles`       | Lists all files including hidden ones in long format              |
| `5-listfilesdigitonly`  | Lists files showing user and group IDs numerically                 |
| `6-firstdirectory`      | Creates `/tmp/my_first_directory`                                  |
| `7-movethatfile`        | Moves file `betty` to `/tmp/my_first_directory`                    |
| `8-firstdelete`         | Deletes the file `betty`                                           |
| `9-firstdirdeletion`    | Deletes `/tmp/my_first_directory` directory                        |
| `10-back`               | Changes directory to previous one                                 |
| `11-lists`              | Lists all files in current, parent, and `/boot` directories       |
| `12-file_type`          | Prints the type of `/tmp/iamafile`                                |
| `13-symbolic_link`      | Creates symbolic link to `/bin/ls` called `__ls__`                 |
| `14-copy_html`          | Copies `.html` files to parent directory if new or missing        |
| `100-lets_move`         | Moves all uppercase files to `/tmp/u`                             |
| `101-clean_emacs`       | Deletes all files ending with `~`                                 |
| `102-tree`              | Creates nested directories `welcome/to/school`                    |

---
