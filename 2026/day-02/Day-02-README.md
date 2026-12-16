# Day 02 – Linux Process Management, systemd & Logs

## 1. What is a Process in Linux?

A process is a program that is currently running in the operating system.

For example:
- Opening a browser creates a process.
- Running a Java application creates a process.
- Running a Linux command creates a process.

Every process has a unique **PID (Process ID)**.

### Important Process Terms

| Term | Meaning |
|---|---|
| PID | Process ID – unique ID of a process |
| PPID | Parent Process ID – ID of the process that created it |
| Process | A running instance of a program |
| Background Process | A process running without blocking the terminal |
| Foreground Process | A process running in the current terminal session |

---

## 2. Process Management Commands

### 2.1 View Running Processes

```bash
ps -ef
```

Displays all running processes.

### 2.2 Search for a Specific Process

```bash
ps -ef | grep sleep
```

Searches for processes containing the word `sleep`.

### 2.3 View Specific Process Details

```bash
ps -p <PID> -o pid,ppid,stat,cmd
```

Displays:
- PID – Process ID
- PPID – Parent Process ID
- STAT – Process state
- CMD – Command used to start the process

### 2.4 Start a Background Process

```bash
sleep 300 &
```

- `sleep 300` runs a command that waits for 300 seconds.
- `&` runs it in the background.
- The terminal remains available for other commands.

### 2.5 Terminate a Process

```bash
kill <PID>
```

Sends a termination signal to the process.

### 2.6 Verify Process Termination

```bash
ps -p <PID>
```

If the process has stopped, it will no longer appear in the output.

### 2.7 Live Process Monitoring

```bash
top
```

Displays live process information, including CPU and memory usage.

Press `q` to exit.

---

## 3. Linux Process States

Linux processes can exist in different states.

| State | Meaning |
|---|---|
| R | Running or ready to run |
| S | Interruptible sleep |
| D | Uninterruptible sleep, generally waiting for I/O |
| T | Stopped or traced |
| Z | Zombie process – process has ended but its parent has not collected its exit status |

### View Process States

```bash
ps -eo pid,ppid,stat,cmd
```

The `STAT` column displays the current state of each process.

**Remember:** A process can move between different states during its lifetime.

---

## 4. What is systemd?

`systemd` is the system and service manager used by Ubuntu.

It is responsible for:
- Managing system services.
- Starting services during system boot.
- Stopping and restarting services.
- Monitoring service status.
- Managing system startup activities.

### Important Concept

When Linux starts, the system initialization process starts and manages other system services.

On our Ubuntu WSL2 setup, systemd was running as PID 1.

To check system status:

```bash
systemctl status
```

---

## 5. What is a Service in Linux?

A service is a background program that performs a specific task.

Examples:
- Cron – schedules recurring tasks.
- SSH – provides secure remote access.
- Docker – manages containers.

Services generally run in the background without requiring continuous user interaction.

---

## 6. systemctl Commands

`systemctl` is used to manage systemd services.

| Command | Purpose |
|---|---|
| `systemctl status` | Displays overall system status |
| `systemctl status cron` | Checks cron service status |
| `sudo systemctl start cron` | Starts cron service |
| `sudo systemctl stop cron` | Stops cron service |
| `sudo systemctl restart cron` | Restarts cron service |
| `sudo systemctl enable cron` | Enables cron to start automatically during boot |
| `sudo systemctl disable cron` | Disables automatic startup during boot |

### Practical Example: Restart Cron Service

**Step 1: Check service status**

```bash
systemctl status cron
```

**Step 2: Restart the service**

```bash
sudo systemctl restart cron
```

**Step 3: Verify the service**

```bash
systemctl status cron
```

Expected status:

```text
Active: active (running)
```

We successfully restarted the cron service and verified that it was running.

---

## 7. What is journalctl?

`journalctl` is a Linux command used to view system logs collected by the systemd journal.

Logs help us:
- Identify application errors.
- Troubleshoot service issues.
- Check service startup and shutdown activities.
- Understand what happened in the system.

### Important journalctl Commands

**1. View all available journal logs**

```bash
sudo journalctl
```

**2. View logs of a specific service**

```bash
sudo journalctl -u cron
```

**3. View the latest 20 log entries**

```bash
sudo journalctl -u cron -n 20
```

**4. Monitor logs continuously**

```bash
sudo journalctl -u cron -f
```

The `-f` option follows new log entries as they arrive.

Press `Ctrl + C` to stop live monitoring.

---

## 8. Difference Between systemctl and journalctl

| systemctl | journalctl |
|---|---|
| Manages systemd services | Displays system logs |
| Checks service status | Checks service activity and errors |
| Starts and stops services | Helps troubleshoot services |
| Restarts services | Shows service-related log entries |

**Easy way to remember:**

- `systemctl` = Manage the service.
- `journalctl` = Investigate the service logs.

---

## 9. Important Commands – Quick Revision

| Command | Usage |
|---|---|
| `ps -ef` | View running processes |
| `ps -ef \| grep sleep` | Search for a process |
| `top` | Monitor processes live |
| `sleep 300 &` | Start a background process |
| `kill <PID>` | Send termination signal |
| `ps -p <PID>` | Check a particular process |
| `ps -eo pid,ppid,stat,cmd` | View process states |
| `systemctl status` | Check system status |
| `systemctl status cron` | Check cron service |
| `sudo systemctl restart cron` | Restart cron |
| `sudo journalctl -u cron -n 20` | View latest 20 cron logs |
| `sudo journalctl -u cron -f` | Monitor cron logs live |

---

## 10. Practical Tasks Completed

- [x] Started a background process using `sleep 300 &`.
- [x] Identified the process using `ps`.
- [x] Checked PID, PPID and process state.
- [x] Terminated the process using `kill`.
- [x] Verified that the process had stopped.
- [x] Checked overall systemd status.
- [x] Checked the cron service status.
- [x] Restarted the cron service.
- [x] Verified the cron service after restarting.
- [x] Viewed the latest cron service logs.
- [x] Monitored live logs using `journalctl -f`.
- [x] Exited live log monitoring using `Ctrl + C`.

---

## 11. Key Learnings

1. A process is a running instance of a program.
2. Every process has a unique PID.
3. PPID identifies the parent process.
4. `ps` helps us inspect processes.
5. `top` helps us monitor processes in real time.
6. `kill` sends signals to processes.
7. Linux processes have different states.
8. systemd manages system services.
9. systemctl is used to manage services.
10. journalctl is used to investigate system and service logs.

---

## 12. Revision Questions

Try answering these questions without looking at the notes:

1. What is a process in Linux?
2. What is the difference between PID and PPID?
3. What is the purpose of `ps -ef`?
4. What does `&` do in a Linux command?
5. What is the difference between foreground and background processes?
6. What are R, S, D, T and Z process states?
7. What is systemd?
8. What is the difference between a process and a service?
9. What is the purpose of `systemctl restart`?
10. What is the difference between systemctl and journalctl?
11. What does `journalctl -u cron -n 20` do?
12. Why do we use `journalctl -f`?

**Day 02 Focus:** Linux Process Management + systemd Service Management + Log Monitoring.
