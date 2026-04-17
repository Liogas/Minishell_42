# 🐚 Minishell

> A Unix-like shell built from scratch in C, reproducing core Bash behavior including parsing, execution, and process management.

Developed as part of the 42 curriculum, this project dives deep into system programming, focusing on how a shell interprets commands, manages processes, and interacts with the operating system.

---

## 🚀 Overview

Minishell is a simplified implementation of a Unix shell, inspired by Bash.

It parses user input, executes commands, handles processes, and manages input/output redirections. The goal is not just to execute commands, but to understand what happens behind every terminal interaction.

This project is a deep exploration of:

* process creation (`fork`, `execve`, `wait`)
* file descriptors and I/O redirection
* parsing and tokenization
* environment variable management

---

## ✨ Features

* 🧾 Command parsing & execution (builtins + external binaries)
* 🔁 Pipes (`|`) and process chaining
* 📂 Input/output redirections (`<`, `>`, `>>`, `<<`)
* 🌍 Environment variables handling (`$VAR`, `$?`)
* 🧠 Built-in commands:

  * `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`
* ⚡ Signal handling (`Ctrl+C`, `Ctrl+D`, `Ctrl+\`)
* 🧵 Process management with fork/exec/wait

---

## 🛠️ Tech Stack

* Language: C
* System calls: `fork`, `execve`, `pipe`, `dup2`, `waitpid`
* Environment: Linux / Unix
* Tools: Makefile, Valgrind (memory checking)

---

## 🧠 Challenges & Learnings

This project required tackling several low-level and complex problems:

* **Parsing complexity**: handling quotes, tokens, and command structures without external libraries
* **Process orchestration**: managing multiple processes and pipes simultaneously
* **File descriptor management**: correctly duplicating and restoring streams
* **Signal handling**: replicating Bash-like behavior for interrupts
* **Memory management**: avoiding leaks in a constantly looping program

Building a shell from scratch gave me a strong understanding of how Unix systems actually execute commands under the hood. ([fran byte | 42][1])

---

## ⚙️ Installation

```bash
git clone https://github.com/Liogas/Minishell_42.git
cd Minishell_42
make
./minishell
```

---

## 👤 My Contribution

* Designed command parsing and tokenization logic
* Implemented execution pipeline (fork, execve, pipes)
* Managed environment variables and expansions
* Handled signals and process lifecycle
* Ensured memory safety and stability

---

## 🧪 Example Usage

```bash
minishell$ echo "Hello World"
Hello World

minishell$ ls -la | grep ".c" > output.txt

minishell$ export USER=guest
minishell$ echo $USER
guest
```

---

## 🏁 Final Note

Minishell is more than a project, it is an introduction to system-level programming.

It demonstrates a solid understanding of:

* Unix internals
* process and memory management
* low-level programming in C

This project marked a major step from application-level development to understanding how software interacts directly with the operating system.

[1]: https://42-fran-byte-f94097.gitlab.io/docs/minishell/minishell-approach-en/?utm_source=chatgpt.com "minishell Conceptos Clave - fran byte | 42"
