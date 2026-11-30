# Operating Systems Assignment

## Student Information
- **Name:** Kirollos Younan
- **Student ID:** 24102667
- **Course:** Operating Systems

## Assignment Overview
This assignment covers basic Operating Systems concepts and Linux commands, including process creation, process management, compiling C programs, linking, and loading.

## Project Structure

```text
OperatingSystemAssignment/
│
├── README.md
├── LICENSE
├── Makefile
├── answers.txt
├── file1.c
├── file2.c
├── process_commands.sh
├── process_creation.c
└── simple_program.c
```

## File Description

- **README.md:** Provides information about the assignment and its contents.
- **LICENSE:** Contains the project license.
- **Makefile:** Contains compilation commands for the C programs.
- **answers.txt:** Contains the written answers to the assignment exercises.
- **file1.c:** Defines the `hello()` function.
- **file2.c:** Calls the function defined in `file1.c`.
- **process_commands.sh:** Contains shell commands related to process management.
- **process_creation.c:** Demonstrates process creation using `fork()`.
- **simple_program.c:** A simple C program used to practice compilation and shared-library inspection.

## Exercises

### EX 1 – Process Creation
Using `fork()` to create a child process and `getpid()` to display process IDs.

### EX 2 – Background Processes
Using `sleep` and `jobs` to run and view background processes.

### EX 3 – Process Management
Using `ps aux`, `grep`, and `kill` to find and terminate processes.

### EX 4 – Stopping and Continuing Processes
Using `kill -STOP` to pause a process and `kill -CONT` to resume it.

### EX 5 – Compiling Multiple C Files
Creating and compiling multiple C files together using GCC.

### EX 6 – Shared Libraries
Compiling a C program and using `ldd` to display its shared libraries.

## Additional Topics

- **Linker:** Connects object files and resolves function references.
- **Loader:** Loads the executable program into memory so it can run.

## Tools Used
- C Programming Language
- GCC Compiler
- Linux / Ubuntu
- Linux Terminal
- Git and GitHub

---

**Submitted by:** Kirollos Younan  
**Student ID:** 24102667
