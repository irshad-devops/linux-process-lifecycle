# Linux Process Lifecycle: Fork, Exec, Signals

These notes cover **Linux process lifecycle**, including fork, exec, signals, and zombie processes. Ideal for **DevOps, Linux fundamentals, and interview preparation**.

---

## What is a Process?

A process is a **running instance of a program**.

* Program → file on disk (e.g., `/bin/ls`)
* Process → program in execution (has PID, memory, CPU time)

---

## Process Lifecycle Diagram

```
Parent Process
     |
   fork()
     |
 ┌───────────────┐
 |               |
 |    Child Process (copy)
 |               |
 |       exec()
 |               |
 |   New Program Runs
 |               |
 |   Receives Signals
 |               |
 |      Terminates
 |               |
 |   exit status
 |               |
 └────── wait() ◄┘
     |
Parent collects status
```

---

## Key Concepts

1. **Parent Process** → typically shell (bash)
2. **fork()** → creates a new process
3. **exec()** → runs a new program inside the child process
4. **Signals** → notifications sent to a process
5. **wait()** → allows parent to read child's exit status and remove it from process table

---

## Example: Executing a Linux Command

Command: `ls`

**Flow:**

1. Shell (bash) is running → parent process
2. Bash calls `fork()` → creates child process
3. Child calls `exec()` → loads `/bin/ls`
4. `ls` runs and prints files
5. Process terminates
6. Bash gets control back

**Memory Aid:** `fork` creates, `exec` replaces, signals control, `exit` ends

---
**Q:** How does Linux execute a command?

**A:**

> When a user enters a command, the shell creates a child process using `fork()`. The child process then uses `exec()` to replace itself with the requested program. The program runs, may receive signals, and terminates. The parent shell waits and then prompts the user again.

---

## Zombie Process

A zombie process is a **child process that has finished execution**, but its parent has **not yet collected its exit status**.

* Uses no CPU or memory
* Occupies a PID entry in the process table
* Identified as `Z` or `defunct`

### How to Remove Zombies

* Parent calls `wait()` → cleans up
* If parent dies → `init` (PID 1) adopts child and cleans it
* Cannot kill a zombie directly

---

## Signals in Linux

Signals are notifications sent by the OS or another process to control a running process.

| Signal  | Meaning        | Example            |
| ------- | -------------- | ------------------ |
| SIGINT  | Interrupt      | Ctrl + C           |
| SIGTERM | Graceful Stop  | `kill <PID>`       |
| SIGKILL | Force Kill     | `kill -9 <PID>`    |
| SIGSTOP | Pause Process  | `kill -STOP <PID>` |
| SIGCONT | Resume Process | `kill -CONT <PID>` |
| SIGHUP  | Reload Config  | `kill -HUP <PID>`  |

### View all signals

```bash
kill -l
```

---

## Ctrl + C vs kill -STOP

* **Ctrl + C** → SIGINT → Process may handle or exit
* **kill -STOP PID** → SIGSTOP → Process forcibly paused; resume with `kill -CONT PID`

## Ctrl + Z vs kill -STOP

* **Ctrl + Z** → SIGTSTP → Suspends via shell; resume with `fg` or `bg`
* **kill -STOP PID** → SIGSTOP → Forcefully paused; resume with `kill -CONT`

---
