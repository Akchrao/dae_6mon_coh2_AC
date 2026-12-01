# Unix 2

> Part of the DAE 6-Month Cybersecurity Program (Cohort 2) · Akhila Chennamaneni · Semester 3

## Overview

Unix 2 covered file management commands, multiple arguments, kernels and shells, and the shell environment. I completed each one in the macOS Terminal on November 17, 2026, including switching shells, creating an alias and customizing the prompt.

Semester 3 course. Final project submission: [`Unix_2_Submission.pdf`](Unix_2_Submission.pdf) (macOS Terminal, 2026-11-17).

| Rubric criterion | Evidence | Screenshot |
|---|---|---|
| Commands: cp, mkdir, less, mv, rm | `mkdir backup3`, `cp`, `mv`, `rm a.txt b.txt c.txt`, `less /etc/shells` | [1](screenshots/1_mkdir_cp_mv_rm_arguments.png), [2](screenshots/2_less.png) |
| Arguments | `touch a.txt b.txt c.txt`, `ls -l a.txt b.txt backup3` (multiple); `head -n 1 notes.txt` (argument to an option) | [1](screenshots/1_mkdir_cp_mv_rm_arguments.png) |
| Kernels and shells | `$SHELL` = `/bin/zsh` (default), `$0` = `-zsh` (current), switched to `bash` | [3](screenshots/3_shells_alias_prompt.png) |
| Environment | `alias ll='ls -la'`; prompt customized with `PS1='Akhila@DAE:\w$ '` | [3](screenshots/3_shells_alias_prompt.png) |

## Tools and Frameworks

- **Tools:** macOS Terminal (zsh / bash), less

## Skills Demonstrated

- Managing files and folders (mkdir, cp, mv, rm)
- Passing multiple arguments and an argument to an option
- Paging through files with less
- Checking default and current shells and switching shells
- Customizing the environment with an alias and a custom PS1 prompt

## Purpose

Builds command-line comfort I rely on for running and troubleshooting the capstone lab.
