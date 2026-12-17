# Day 03 – Linux Commands Practice

## Objective
The objective of Day 03 was to improve Linux command-line confidence by practising commands related to process management, file system operations, networking troubleshooting, and system monitoring.

I performed these exercises using Ubuntu 24.04 LTS on WSL2.

---

## 1. Process Management

Process management helps us monitor, identify, and control running processes in Linux.

| Command | Usage |
|---|---|
| `ps -ef` | Displays all running processes. |
| `ps aux` | Displays detailed process information. |
| `top` | Shows real-time process and resource usage. |
| `pgrep java` | Finds process IDs matching Java. |
| `pidof java` | Displays the PID of a running Java application. |
| `kill PID` | Sends a termination signal to a process. |
| `kill -9 PID` | Forcefully terminates a process. |
| `jobs` | Displays background and stopped jobs in the current shell. |
| `sleep 300 &` | Starts a process in the background. |
| `ps -p PID` | Checks whether a particular process is running. |

### Practical Exercise
1. Started a background process using `sleep 300 &`.
2. Checked the background job using `jobs`.
3. Identified its PID using `ps -ef | grep sleep`.
4. Terminated the process using `kill PID`.
5. Verified that the process was no longer running using `ps -p PID`.

**Learning:** Understood how to identify, monitor, and terminate Linux processes.

---

## 2. File System Commands

Linux file system commands help us navigate directories and manage files.

| Command | Usage |
|---|---|
| `pwd` | Displays the current working directory. |
| `ls` | Lists files and directories. |
| `ls -l` | Displays files in detailed format. |
| `ls -la` | Displays all files, including hidden files. |
| `cd directory` | Changes the current directory. |
| `mkdir directory` | Creates a new directory. |
| `touch file.txt` | Creates an empty file. |
| `cp source destination` | Copies files or directories. |
| `mv source destination` | Moves or renames files. |
| `rm file.txt` | Deletes a file. |
| `cat file.txt` | Displays file contents. |
| `less file.txt` | Views file contents page by page. |
| `head -n 10 file.txt` | Displays the first 10 lines. |
| `tail -n 20 file.txt` | Displays the last 20 lines. |
| `tail -f app.log` | Monitors log updates in real time. |
| `grep "ERROR" app.log` | Searches for a particular string in a file. |
| `find /path -name "*.log"` | Searches for files by name. |

### Practical Exercise

```bash
pwd
ls -la
mkdir day03-practice
cd day03-practice
touch test.txt
echo "Day 03 Linux Practice" > test.txt
cat test.txt
```

**Learning:** Practised directory navigation, directory creation, file creation, writing content, and reading file contents.

---

## 3. Networking Commands

Networking commands help troubleshoot connectivity, IP configuration, DNS resolution, and application URL accessibility.

| Command | Usage |
|---|---|
| `ip addr` | Displays network interfaces and IP addresses. |
| `ip route` | Displays the routing table. |
| `ping -c 4 google.com` | Tests connectivity by sending four ICMP packets. |
| `curl https://example.com` | Sends an HTTP request and displays the response body. |
| `curl -I https://example.com` | Fetches HTTP response headers. |
| `dig google.com` | Performs DNS lookup. |
| `ss -tuln` | Displays listening TCP and UDP ports. |
| `hostname -I` | Displays assigned IP addresses. |

### Practical Exercise

1. Used `ip addr` to check network interfaces and IP addresses.
2. Used `ip route` to inspect the default gateway.
3. Used `ping -c 4 google.com` to test network connectivity.
4. Used `curl -I https://google.com` to check the HTTP response.
5. Attempted to use `dig google.com` for DNS lookup.

**Learning:** Understood basic network troubleshooting using IP configuration, routing, connectivity checks, and HTTP response inspection.

**Note:** The `dig` command was initially unavailable. I attempted to install it using `sudo apt install dnsutils`, but package downloads returned a 404 error. DNS lookup using `dig` is therefore pending.

---

## 4. System Monitoring Commands

System monitoring commands help check memory, disk utilization, and system uptime.

| Command | Usage |
|---|---|
| `free -h` | Displays memory and swap usage in human-readable format. |
| `df -h` | Displays filesystem disk utilization. |
| `du -sh directory` | Displays total disk usage of a directory. |
| `uptime` | Displays system uptime and load averages. |
| `whoami` | Displays the current logged-in username. |
| `history` | Displays previously executed commands. |

### Practical Exercise

```bash
free -h
df -h
du -sh ~/day03-practice
uptime
```

**Learning:** Practised checking memory usage, disk utilization, directory size, and system uptime.

---

## 5. Application Support Use Cases

These commands are useful in real-world application support and production troubleshooting.

| Scenario | Command |
|---|---|
| Check whether a Java application is running | `ps -ef | grep java` |
| Find a process ID | `pgrep java` |
| Monitor application logs | `tail -f application.log` |
| Search errors in logs | `grep "ERROR" application.log` |
| Check server memory | `free -h` |
| Check disk utilization | `df -h` |
| Check listening ports | `ss -tuln` |
| Test server connectivity | `ping -c 4 hostname` |
| Check application URL response | `curl -I https://application-url` |

These commands can help during application downtime, server connectivity issues, high memory utilization, and application log analysis.

---

## 6. Key Learnings

- Learned how to inspect and manage Linux processes.
- Practised creating directories and files.
- Learned how to write and read file contents.
- Understood IP addresses and routing information.
- Tested internet connectivity using ping.
- Checked HTTP response headers using curl.
- Practised memory and disk monitoring.
- Understood how Linux commands are useful in application support and troubleshooting.

## 7. Practical Exercise Status

- [x] Process management commands
- [x] File system commands
- [x] Networking commands (ping, ip addr, ip route, curl)
- [x] System monitoring commands
- [x] Created a practice directory and text file
- [x] Started and terminated a background process
- [ ] Successfully execute DNS lookup using dig
- [ ] Upload the Day 03 cheat sheet to GitHub

---

**Conclusion:** Day 03 helped me gain practical experience with essential Linux commands. I also understood how these commands can be used in real-world application support and DevOps troubleshooting scenarios.
