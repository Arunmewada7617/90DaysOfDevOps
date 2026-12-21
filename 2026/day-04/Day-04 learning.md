# Day 04 – Linux Practice: Processes and Services

## 1. Today's Learning Objectives

Today I learned how to:

- Check running processes in Linux.
- Inspect systemd services.
- Read service logs using journalctl.
- Understand service status and process information.
- Perform basic troubleshooting when a service or scheduled task is not working.

---

## 2. Linux Processes

### What is a Process?

A process is a program that is currently running in the Linux operating system.

Whenever we execute a command or start an application, Linux creates a process and assigns it a unique Process ID (PID).

### Important Process Commands

**Command 1:**

```bash
ps -ef
```

Purpose:

- Displays currently running processes.
- Shows process owner, PID, parent PID and command.

Important columns:

| Column | Meaning                          |
| ------ | -------------------------------- |
| UID    | User who owns the process        |
| PID    | Process ID                       |
| PPID   | Parent Process ID                |
| C      | CPU utilization information      |
| STIME  | Process start time               |
| TTY    | Terminal associated with process |
| TIME   | CPU time consumed                |
| CMD    | Command that started the process |

**Command 2:**

```bash
ps -ef | head -n 15
```

Purpose:

- Displays only the first 15 lines of process information.
- Useful when the process list is very large.

**Command 3:**

```bash
pgrep -a cron
```

Purpose:

- Searches for processes by name.
- `-a` displays the process ID along with its command.

Practical observation:

```text
161 /usr/sbin/cron -f -P
```

This confirmed that the cron process was running with PID 161.

### Important Learning

A process and a service are related, but they are not the same thing.

- Process: A running program.
- Service: A background system component managed by a service manager such as systemd.

---

## 3. Linux Services – systemd

### What is systemd?

systemd is a system and service manager used by many Linux distributions.

It manages services, starts them during boot, monitors their status and helps control their execution.

### Important Service Commands

**Command 1:**

```bash
systemctl status cron
```

Purpose:

- Checks the current status of the cron service.
- Displays whether the service is running.
- Shows the Main PID and recent service logs.

Important output fields:

| Field    | Meaning                                                  |
| -------- | -------------------------------------------------------- |
| Loaded   | Whether the service configuration is loaded              |
| enabled  | Whether the service is configured to start automatically |
| Active   | Current service state                                    |
| Main PID | Main process ID of the service                           |
| Tasks    | Number of tasks associated with the service              |
| Memory   | Memory consumed by the service                           |

Practical observation:

```text
Loaded: loaded
Active: active (running)
Main PID: 161 (cron)
```

This confirmed that the cron service was running.

**Command 2:**

```bash
systemctl list-units --type=service --state=running
```

Purpose:

- Lists services currently running under systemd.
- Helps identify which system services are active.

My system displayed 11 running services, including:

- cron.service
- dbus.service
- rsyslog.service
- systemd-journald.service
- systemd-resolved.service
- systemd-timesyncd.service

### Important Learning

`enabled` and `active` are different:

- enabled: Configured to start automatically during system boot.
- active: Currently running.

A service can be enabled but not currently running.

---

## 4. Linux Logs – journalctl

### What is journalctl?

journalctl is a Linux command used to view and investigate logs collected by systemd-journald.

Logs help us understand what happened with a service, when it happened and whether errors occurred.

### Important Log Commands

**Command 1:**

```bash
sudo journalctl -u cron -n 20 --no-pager
```

Purpose:

- Displays the latest 20 log entries of the cron service.
- `sudo`: Runs with administrator privileges.
- `journalctl`: Reads system journal logs.
- `-u cron`: Filters logs for the cron service.
- `-n 20`: Displays the latest 20 entries.
- `--no-pager`: Displays output directly in the terminal.

**Command 2:**

```bash
sudo journalctl -u cron --since "1 hour ago" --no-pager
```

Purpose:

- Displays cron service logs from the last one hour.
- Useful for investigating recent service activity.

### Practical Log Observation

I found this entry:

```text
(root) CMD (cd / && run-parts --report /etc/cron.hourly)
```

Meaning:

- Cron executed a scheduled command.
- The task ran under the root user.
- `run-parts` executes scripts from a specified directory.
- `/etc/cron.hourly` contains scripts intended for hourly execution.

I also observed:

```text
pam_unix(cron:session): session opened for user root
pam_unix(cron:session): session closed for user root
```

This indicates that cron opened and closed a session while executing the scheduled task.

### Important Learning

A service being active does not guarantee that every task handled by that service is working correctly.

We must inspect logs to understand actual execution.

---

## 5. Mini Troubleshooting – Practical Approach

### Scenario 1: Cron service is not running

Suppose the service shows:

```text
Active: inactive (dead)
```

Investigation steps:

**Step 1: Check service status**

```bash
systemctl status cron
```

**Step 2: Check recent logs**

```bash
sudo journalctl -u cron -n 50 --no-pager
```

**Step 3: Identify the reason**

Investigate errors, configuration problems and service-related messages.

**Step 4: Start the service if appropriate**

```bash
sudo systemctl start cron
```

**Step 5: Verify the service**

```bash
systemctl status cron
```

Important: In production, investigate the logs and understand the reason before restarting a service.

### Scenario 2: Cron service is running but the scheduled task is not executing

First check the service:

```bash
systemctl status cron
```

Then inspect logs:

```bash
sudo journalctl -u cron -n 50 --no-pager
```

Check scheduled jobs:

```bash
crontab -l
sudo crontab -l
```

These commands display scheduled jobs for the current user and root user, respectively.

Investigate:

- Whether the scheduled task is configured.
- Whether cron is triggering the command.
- Whether the command appears in the logs.
- Whether permissions or command paths are incorrect.

---

## 6. Important Commands – Quick Revision

| Command                                                   | Purpose                            |
| --------------------------------------------------------- | ---------------------------------- |
| `ps -ef`                                                  | Display running processes          |
| `ps -ef \| head -n 15`                                    | Display first 15 process entries   |
| `pgrep -a cron`                                           | Find cron process and command      |
| `systemctl status cron`                                   | Check cron service status          |
| `systemctl list-units --type=service --state=running`     | List running services              |
| `sudo journalctl -u cron -n 20 --no-pager`                | View latest 20 cron logs           |
| `sudo journalctl -u cron --since "1 hour ago" --no-pager` | View recent cron logs              |
| `crontab -l`                                              | List current user's scheduled jobs |
| `sudo crontab -l`                                         | List root user's scheduled jobs    |
| `sudo systemctl start cron`                               | Start cron service                 |

---

## 7. Why This Knowledge Matters in DevOps

As a DevOps Engineer, we frequently work with applications and services running on Linux servers.

For example, when an application or background task stops working, we need to:

1. Identify whether its process is running.
2. Check whether the associated service is active.
3. Inspect logs to identify errors.
4. Investigate the root cause.
5. Apply the appropriate fix.
6. Verify that the service or task is working again.

These Linux fundamentals are essential for server monitoring, application troubleshooting and production operations.

---

## 8. Key Takeaways

- A process is a running program.
- PID uniquely identifies a process.
- systemd manages Linux services.
- `systemctl status` provides service information.
- `enabled` does not mean the service is currently running.
- `journalctl` helps investigate service logs.
- A running service does not guarantee that every scheduled task is successful.
- Logs should be checked before making changes to a production service.

## 9. Day 04 Completion Checklist

- [x] Practiced process commands.
- [x] Inspected cron service.
- [x] Listed running system services.
- [x] Viewed latest cron logs.
- [x] Filtered logs by time.
- [x] Practiced basic troubleshooting scenarios.
- [ ] Save this file as `linux-practice.md`.
- [ ] Commit and push to GitHub fork.
- [ ] Share a short LinkedIn learning update.

**Day 04 Topic: Linux Practice – Processes and Services**
