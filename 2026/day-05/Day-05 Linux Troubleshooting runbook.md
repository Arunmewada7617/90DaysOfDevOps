# Day 05 – Linux Troubleshooting Runbook

## 1. Target Service

**Service:** cron  
**Environment:** Ubuntu 24.04.5 LTS on WSL2  
**Kernel:** 6.18.58.1-microsoft-standard-WSL2  
**Cron PID:** 161

**Objective:** Capture system health, inspect resource usage, verify network connectivity, and review cron service logs before taking corrective action.

## 2. Environment Basics

| Command | Observation |
|---|---|
| `uname -a` | Linux kernel 6.18.58.1, WSL2, x86_64 architecture. |
| `lsb_release -a` | Ubuntu 24.04.5 LTS, codename noble. |

## 3. Filesystem Sanity

Commands:
```bash
mkdir -p /tmp/runbook-demo
cp /etc/hosts /tmp/runbook-demo/hosts-copy && ls -l /tmp/runbook-demo
```

**Observation:** Temporary directory was created and `/etc/hosts` was copied successfully. The copied file size was 407 bytes.

## 4. CPU and Memory Snapshot

Commands:
```bash
top
free -h
```

**Observed results:**
- CPU idle: 100% at the captured moment.
- Load average: 0.00, 0.00, 0.00.
- Total RAM: 3.5 GiB.
- Used RAM: 431 MiB.
- Available RAM: 3.1 GiB.
- Swap used: 0 B.

**Finding:** No immediate CPU or memory pressure was visible in this snapshot.

## 5. Disk and I/O Snapshot

Commands:
```bash
df -h
sudo du -sh /var/log
vmstat
```

**Observed results:**
- Root filesystem `/`: 1% used, approximately 955 GB available.
- `/var/log`: 66 MB.
- `/dev/sdb`: 100% used on the separate Linux headers mount.
- `vmstat`: No swap activity, no blocked processes, and 0% I/O wait.

**Finding:** Main root filesystem is healthy. The full separate headers mount should be investigated if it affects operations; no cleanup was attempted.

## 6. Network Snapshot

Commands:
```bash
ss -tulpn
ping -c 4 google.com
curl -i https://google.com
```

**Observed results:**
- DNS listeners were visible on port 53.
- Ping: 4 packets received, 0% packet loss.
- Average ping response: approximately 11.78 ms.
- HTTP response: 301 redirect to https://www.google.com/.

**Finding:** DNS resolution, network connectivity, and HTTP response were successful.

## 7. Process and Service Logs

Commands:
```bash
ps -ef
sudo journalctl -u cron -n 50 --no-pager
sudo journalctl -u cron --since "1 hour ago" --no-pager
```

**Observed results:**
- Cron process was running with PID 161.
- Cron service started successfully.
- Hourly task executed using `/etc/cron.hourly`.
- Root cron session opened and closed.
- `EXTRA_OPTS` unset environment variable warning was observed.

**Finding:** Cron was running and scheduled activity was visible in the logs. No explicit task failure was found in the inspected entries.

## 8. Quick Findings

1. CPU and memory utilization appeared healthy.
2. Main root filesystem had sufficient free space.
3. A separate Linux headers mount showed 100% usage and was flagged for investigation if relevant.
4. Network connectivity was successful.
5. Cron was running and hourly execution was visible.
6. An `EXTRA_OPTS` configuration warning was recorded for further investigation if necessary.

## 9. If This Worsens – Next Steps

1. **Investigate before restarting:** Check `systemctl status cron` and `sudo journalctl -u cron -n 100 --no-pager` to identify service failures.
2. **Investigate resource and configuration issues:** Monitor CPU, memory, disk, and cron configuration. Check `crontab -l` and `sudo crontab -l` for scheduled jobs.
3. **Take corrective action:** If cron is confirmed unhealthy, follow the approved restart procedure using `sudo systemctl restart cron`, then verify status and logs. If the issue persists, collect additional diagnostic evidence, such as `strace`, where permitted, and escalate with logs.

## 10. Key Learning

A DevOps Engineer should collect system health information, inspect service logs, identify possible resource issues, and understand the evidence before restarting a service.

**Day 05 Practical Troubleshooting Drill: Completed**
