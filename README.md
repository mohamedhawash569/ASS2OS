# Assignment 2 – Basic Forks and C Style Development

A Linux-based C project for CSE233 Operating Systems, demonstrating process creation, process management, linking multiple C files, and examining dynamic shared libraries.

## Project Contents

| File | Description |
|---|---|
| `process_creation.c` | Demonstrates process creation using `fork()` |
| `file1.c` | Defines the `hello()` function |
| `file2.c` | Calls `hello()` from another source file |
| `simple_program.c` | A simple program used to inspect shared libraries |
| `answers.txt` | Explanations of the assignment exercises |
| `Makefile` | Compilation and execution commands |
| `LICENSE` | MIT open-source license |

## Requirements

- Linux
- GCC
- Make

Install the required tools on Ubuntu:

```bash
sudo apt update
sudo apt install gcc make
```

## Compile

Compile all programs:

```bash
make
```

## Run the Examples

### Process Creation

```bash
make run-fork
```

### Linker

```bash
make run-linker
```

### Loader

```bash
make run-loader
```

### Inspect Shared Libraries

```bash
make libraries
```

## Process Management Exercises

Start a background process:

```bash
sleep 300 &
```

List jobs:

```bash
jobs
```

Find a process:

```bash
ps aux | grep sleep
```

Pause a process:

```bash
kill -STOP PID
```

Resume a process:

```bash
kill -CONT PID
```

Terminate a process:

```bash
kill PID
```

Replace `PID` with the actual process ID.

## Clean

Remove compiled executables:

```bash
make clean
```

## License

This project is licensed under the MIT License.

## Course

CSE233 – Operating Systems 
Assignment 2 – Basic Forks and C Style Development
