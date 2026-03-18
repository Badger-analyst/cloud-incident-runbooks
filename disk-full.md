# 💾 Runbook: Disk Full / Storage Exhaustion

**Severity:** P1–P2 (applications crash when disk is 100% full)  
**Platforms:** AWS (EC2 + EBS), Azure (VM + Managed Disks), Oracle Cloud (OCI Block Volume), Linux  
**Last Updated:** 2025  

---

## 📋 Symptoms

- Application logs: `No space left on device`
- Database writes failing; services refusing to start
- Web server returning `500 Internal Server Error`
- Deployments failing with write errors
- Monitoring alert: disk utilisation > 85–90%
- `df -h` shows a partition at or near **100%**

---

## 🔍 Diagnostic Steps

### 1. Check Overall Disk Usage

```bash
# Human-readable summary of all mounted filesystems
df -h

# Example of a critical output to look for:
# Filesystem      Size  Used Avail Use% Mounted on
# /dev/xvda1       20G   20G     0  100% /
```

> ⚠️ If `Use%` shows **100%** on `/` (root), the system is critically impaired.

---

### 2. Find What's Consuming the Space

```bash
# Top-level: which directories are largest?
du -sh /* 2>/dev/null | sort -rh | head -20

# Drill into a specific directory (e.g., /var which often holds logs)
du -sh /var/* 2>/dev/null | sort -rh | head -20

# Find the single largest files anywhere on the system
find / -type f -printf '%s %p\n' 2>/dev/null | sort -rn | head -20

# Check log directory specifically (common culprit)
du -sh /var/log/*  | sort -rh | head -10
```

---

### 3. Check for Open-but-Deleted Files (Linux Gotcha)

> A process may hold a file open after it's been deleted. The space is **not freed** until the process releases it.

```bash
# List open deleted files and their sizes
sudo lsof +L1 | grep deleted | awk '{print $7, $9}' | sort -rn | head -20
```

If you see large deleted files still held open, restart the relevant process to free the space.

---

### 4. Check Inode Exhaustion (Space Shows Free but Writes Still Fail)

```bash
# Sometimes disk space is fine but inodes are exhausted
df -i

# Look for a filesystem with Use% at 100% in the inode column
# Filesystem      Inodes  IUsed   IFree IUse% Mounted on
# /dev/xvda1      1310720 1310720     0  100% /
```

---

### 5. Check Cloud Volume Metrics

**AWS CloudWatch:**
```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EBS \
  --metric-name VolumeReadOps \
  --dimensions Name=VolumeId,Value=vol-XXXXXXXXXXXXXXXXX \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Average
```

**Azure:**
```bash
az monitor metrics list \
  --resource <disk-resource-id> \
  --metric "Disk Read Bytes" \
  --interval PT1H
```

---

## 🛠️ Common Fixes

### Fix 1 — Clear Log Files (Most Common Cause)

```bash
# SAFE: Truncate (empty) a log file without deleting it (keeps file handles intact)
sudo truncate -s 0 /var/log/syslog
sudo truncate -s 0 /var/log/auth.log

# Rotate and compress logs immediately
sudo logrotate -f /etc/logrotate.conf

# Remove old compressed log archives (adjust path as needed)
sudo find /var/log -name "*.gz" -mtime +7 -delete

# Clear systemd journal logs older than 3 days
sudo journalctl --vacuum-time=3d

# Check how much journal space is used
sudo journalctl --disk-usage
```

---

### Fix 2 — Remove Temporary Files and Package Caches

```bash
# Ubuntu / Debian
sudo apt-get clean
sudo apt-get autoremove -y
sudo rm -rf /tmp/*

# RHEL / CentOS
sudo yum clean all
sudo rm -rf /var/cache/yum/*
sudo rm -rf /tmp/*

# Docker cleanup (reclaim stopped containers, unused images, build cache)
docker system prune -af
docker volume prune -f
```

---

### Fix 3 — Identify and Remove Old Application Artifacts

```bash
# Find files older than 30 days in common build/artifact directories
find /opt/app/releases -mtime +30 -type f -delete
find /var/backups -mtime +14 -type f -delete

# List and remove old core dump files
find / -name "core" -type f 2>/dev/null
sudo find / -name "core" -type f -delete 2>/dev/null
```

---

### Fix 4 — Expand the Cloud Volume (Permanent Fix)

#### AWS — Resize EBS Volume:

```bash
# Step 1: Resize the volume in AWS
aws ec2 modify-volume \
  --volume-id vol-XXXXXXXXXXXXXXXXX \
  --size 50    # New size in GB

# Step 2: Extend the partition (Linux)
sudo growpart /dev/xvda 1

# Step 3: Resize the filesystem
sudo resize2fs /dev/xvda1       # ext4
sudo xfs_growfs /               # xfs (Amazon Linux 2)
```

#### Azure — Resize Managed Disk:

```bash
# Stop the VM first (required for OS disk resize)
az vm deallocate --name <vm-name> --resource-group <rg-name>

# Resize the disk
az disk update --name <disk-name> --resource-group <rg-name> --size-gb 64

# Start the VM
az vm start --name <vm-name> --resource-group <rg-name>

# Then inside the VM, extend the partition and filesystem:
sudo growpart /dev/sda 1
sudo resize2fs /dev/sda1
```

---

### Fix 5 — Fix Inode Exhaustion

> Inode exhaustion is caused by millions of tiny files (e.g., PHP session files, mail queues, cache files).

```bash
# Find the directory with the most files
find / -xdev -type f | cut -d "/" -f 2 | sort | uniq -c | sort -rn | head -10

# Common culprit: PHP session files
ls /var/lib/php/sessions/ | wc -l
sudo find /var/lib/php/sessions/ -type f -mtime +1 -delete
```

---

## 🔄 Escalation Path

1. If disk is 100% and you cannot free space quickly, **restart the affected service** in read-only mode to stop further writes
2. If an EBS/Azure disk resize isn't possible immediately, **attach a secondary volume** and move the large files:
```bash
# Mount the new volume
sudo mkfs.ext4 /dev/xvdb
sudo mkdir /mnt/overflow
sudo mount /dev/xvdb /mnt/overflow

# Move logs to the new volume
sudo mv /var/log/myapp /mnt/overflow/
sudo ln -s /mnt/overflow/myapp /var/log/myapp
```
3. Escalate to infrastructure team if the root cause is a runaway process generating files

---

## 🛡️ Prevention

| Action | Implementation |
|--------|---------------|
| Disk usage alerts | CloudWatch/Azure Monitor: alert at 75%, critical at 90% |
| Log rotation | Configure `/etc/logrotate.d/` with `daily`, `compress`, `maxsize 100M` |
| Docker cleanup cron | `0 2 * * * docker system prune -af` in crontab |
| Volume auto-expansion | AWS: CloudWatch Alarm → Lambda → `modify-volume` |
| Separate log partition | Mount `/var/log` on its own volume so log growth can't fill root |
| Regular audits | Weekly `df -h` in monitoring dashboard |

### Recommended logrotate Config:

```bash
# /etc/logrotate.d/myapp
/var/log/myapp/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    maxsize 100M
    copytruncate
}
```

---

*← Back to [README](../README.md)*
