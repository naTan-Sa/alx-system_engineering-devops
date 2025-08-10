# 0x01. Shell, permissions

## About the Project

This project is part of the **ALX System Engineering & DevOps** curriculum. It covers basic Linux shell commands focused on file permissions, ownership, and user management using Bash scripts on Ubuntu 20.04 LTS. The main goal is to understand and manipulate file and directory permissions, ownership, and user/group relationships.

---

## Project Details

- **Topic:** Shell, permissions, user and group management
- **Weight:** 1
- **Duration:** Jun 13, 2024 8:00 PM - Jun 14, 2024 8:00 PM
- **Auto-review score:** 75/75 mandatory, 20/25 optional
- **Overall score:** 180% (Mandatory 100%, Optional 80%)

---

## What I Learned

- How to switch users using `su` and understand effective user identity
- How to print current user and groups (`whoami`, `groups`)
- How to change ownership of files with `chown`
- How to create empty files and modify their permissions with `chmod`
- Understanding symbolic and numeric permissions, and how to set them
- How to apply permissions to directories differently from files
- How to change group ownership with `chgrp`
- How to change owner and group recursively on files and directories
- How to handle permissions on symbolic links
- How to conditionally change ownership based on current file owner
- Practical use of `sudo` for elevated privileges in scripts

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

| Filename                  | Description                                                                            |
|---------------------------|----------------------------------------------------------------------------------------|
| `0-iam_betty`             | Switches current user to user `betty`                                                 |
| `1-who_am_i`              | Prints the effective username of the current user                                     |
| `2-groups`                | Prints all groups the current user is part of                                        |
| `3-new_owner`             | Changes the owner of file `hello` to user `betty`                                    |
| `4-empty`                 | Creates an empty file called `hello`                                                  |
| `5-execute`               | Adds execute permission to the owner of file `hello`                                 |
| `6-multiple_permissions`  | Adds execute permission to owner & group, and read permission to others on `hello`   |
| `7-everybody`             | Adds execute permission to owner, group, and others on `hello` (no commas allowed)    |
| `8-James_Bond`            | Sets `hello` permissions: owner & group none, others full permissions                 |
| `9-John_Doe`              | Sets `hello` permissions to `-rwxr-x-wx` (owner: rwx, group: r-x, others: -wx)        |
| `10-mirror_permissions`   | Sets `hello` permissions to match those of file `olleh`                              |
| `11-directories_permissions` | Adds execute permission to all subdirectories for owner, group, and others         |
| `12-directory_permissions`| Creates directory `my_dir` with permissions `751`                                   |
| `13-change_group`         | Changes group owner of file `hello` to group `school`                                |
| `100-change_owner_and_group` | Changes owner to `vincent` and group to `staff` recursively on files and directories |
| `101-symbolic_link_permissions` | Changes owner and group of symbolic link `_hello` to `vincent` and `staff`        |
| `102-if_only`             | Changes owner of `hello` to `betty` only if currently owned by `guillaume`            |
---
