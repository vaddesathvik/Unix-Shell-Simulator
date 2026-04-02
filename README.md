# Custom Command-Line Shell in C

This project implements a simple command-line shell in C, supporting basic command execution, parallel execution, sequential execution, and output redirection.

---

## Features

- Execute single commands, e.g., `ls`, `pwd`, `echo hello`
- Parallel execution using `&&` (e.g., `cmd1 && cmd2`)
- Sequential execution using `##` (e.g., `cmd1 ## cmd2`)
- Output redirection using `>` (e.g., `ls > output.txt`)
- Handles `exit` command to quit the shell
- Ignores `Ctrl+C` and `Ctrl+Z` signals to prevent accidental termination

---

## File Overview

- **main.c** — main shell loop, input parsing, and command dispatch
- **shell.h** — header file with function declarations

*Note:* Core parsing functions include:
- `parseInput()` — splits input by delimiters (`&&`, `##`, `>`)
- `executeCommand()` — executes a single command
- `executeParallelCommands()` — executes multiple commands in parallel
- `executeSequentialCommands()` — executes multiple commands sequentially
- `executeCommandRedirection()` — handles output redirection

---
