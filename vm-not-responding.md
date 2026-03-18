# 🖥️ Runbook: VM / Instance Not Responding

**Severity:** P1 — High  
**Platforms:** AWS (EC2), Azure (Virtual Machines), Oracle Cloud (Compute Instances), Linux  
**Last Updated:** 2025  

---

## 📋 Symptoms

You may have this issue if you observe any of the following:

- Cannot SSH (Linux) or RDP (Windows) into the virtual machine
- `ping` to the instance IP returns no response or times out
- Cloud console shows instance as `Running` but it is unreachable
- Monitoring alerts fire for "instance unreachable" or "failed health check"
- Application hosted on the VM has gone offline
- Instance status checks failing in AWS EC2 / Azure / OCI console

---

## 🔍 Diagnostic Steps

Work through these checks **in order** — each one narrows down the cause.

### 1. Check Instance Status in the Cloud Console

**AWS:**
```bash
aws ec2 describe-instance-status --instance-ids i-XXXXXXXXXXXXXXXXX
```
> Look for: `SystemStatus` and `InstanceStatus` — both should show `ok`.  
> If `SystemStatus` is failing, it's a hypervisor/hardware issue (AWS side).  
> If `InstanceStatus` is failing, it's an OS-level issue.

**Azure:**
```bash
az vm get-instance-view --name <vm-name> --resource-group <rg-name> \
  --query "instanceView.statuses"
```

**OCI:**
```bash
oci compute instance get --instance-id <ocid> --query 'data."lifecycle-state"'
```

---

### 2. Verify Network Connectivity

```bash
# Basic ping test
ping -c 4 <instance-public-ip>

# Check if the SSH port is reachable
nc -zv <instance-public-ip> 22

# Traceroute to identify where packets are dropping
traceroute <instance-public-ip>

# DNS resolution check (if using a hostname)
nslookup <hostname>
dig <hostname>
```

---

### 3. Check Security Groups / Firewall Rules

**AWS — confirm inbound SSH rule exists:**
```bash
aws ec2 describe-security-groups --group-ids sg-XXXXXXXXX \
  --query 'SecurityGroups[*].IpPermissions'
```
> Port 22 (SSH) or 3389 (RDP) must be open from your IP or `0.0.0.0/0` for testing.

**Azure — check NSG rules:**
```bash
az network nsg rule list --nsg-name <nsg-name> --resource-group <rg-name> -o table
```

**Linux firewall on the instance (if you have console access):**
```bash
sudo ufw status
sudo iptables -L -n
```

---

### 4. Check CPU and Memory (via Cloud Console Metrics)

- AWS: EC2 → Monitoring tab → Check `CPUUtilization` (if >95%, instance may be frozen)
- Azure: VM → Metrics → `Percentage CPU`
- OCI: Compute → Instance → Metrics

```bash
# If you have any access to the instance:
top
uptime
free -h
```

---

### 5. Review System Logs (Console Output)

**AWS — get instance console output:**
```bash
aws ec2 get-console-output --instance-id i-XXXXXXXXXXXXXXXXX --output text
```

**Azure — boot diagnostics:**  
`Azure Portal → VM → Boot diagnostics → Serial log`

**OCI — console connection:**  
`OCI Console → Instance → Console Connection → Launch Cloud Shell Connection`

> Look for: kernel panics, OOM (Out of Memory) killer messages, filesystem errors, failed services.

---

### 6. Check SSH Service Status (if partial access exists)

```bash
# Check if SSH daemon is running
sudo systemctl status sshd

# Review SSH logs for clues
sudo tail -100 /var/log/auth.log        # Ubuntu/Debian
sudo tail -100 /var/log/secure          # RHEL/CentOS

# Check if the SSH port is listening
sudo ss -tlnp | grep :22
sudo netstat -tlnp | grep :22
```

---

## 🛠️ Common Fixes

### Fix 1 — Instance is Stopped or Crashed → Restart It

**AWS:**
```bash
aws ec2 start-instances --instance-ids i-XXXXXXXXXXXXXXXXX
# OR reboot:
aws ec2 reboot-instances --instance-ids i-XXXXXXXXXXXXXXXXX
```

**Azure:**
```bash
az vm start --name <vm-name> --resource-group <rg-name>
# OR reboot:
az vm restart --name <vm-name> --resource-group <rg-name>
```

> ⚠️ **Warning:** Check for unsaved data or running transactions before forcing a reboot.

---

### Fix 2 — Security Group / NSG Blocking SSH

Add a temporary inbound rule to allow SSH:

**AWS:**
```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-XXXXXXXXX \
  --protocol tcp \
  --port 22 \
  --cidr <your-ip>/32
```

**Azure:**
```bash
az network nsg rule create \
  --resource-group <rg-name> \
  --nsg-name <nsg-name> \
  --name Allow-SSH \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --destination-port-range 22
```

---

### Fix 3 — SSH Key Issues

```bash
# Verify your key file permissions (must be 400 or 600)
chmod 400 ~/.ssh/your-key.pem

# Test connection with verbose output to debug
ssh -vvv -i ~/.ssh/your-key.pem ec2-user@<instance-ip>

# Common username by OS:
# Amazon Linux:  ec2-user
# Ubuntu:        ubuntu
# RHEL/CentOS:   ec2-user or centos
# Debian:        admin
```

---

### Fix 4 — CPU/Memory Exhaustion (Instance Frozen)

If console metrics show CPU or RAM pegged at 100%:

1. Use cloud provider console to connect via **Serial Console** or **Session Manager (AWS)** / **Bastion (Azure)**
2. Once in:
```bash
# Kill the top CPU consumer
ps aux --sort=-%cpu | head -10
sudo kill -9 <PID>

# Or reboot as a last resort
sudo reboot
```

---

### Fix 5 — Corrupt Filesystem / Kernel Panic

If console output shows filesystem errors:

1. Stop the instance (do not terminate)
2. Detach the root volume
3. Attach it to a recovery instance as a secondary disk
4. Run filesystem check:
```bash
sudo fsck -y /dev/xvdf1     # AWS
sudo fsck -y /dev/sdc1      # Azure
```
5. Reattach the volume to the original instance as root
6. Start the instance

---

## 🔄 Escalation Path

If all steps above have been completed and the instance is still unreachable:

1. **Document** the instance ID, region, all diagnostic output, and steps already taken
2. **Check Cloud Status Page** for provider-side outages:
   - AWS: https://health.aws.amazon.com/health/status
   - Azure: https://azure.status.microsoft
   - OCI: https://ocistatus.oraclecloud.com
3. **Escalate** to your cloud platform team or raise a support ticket with your provider, including all collected logs

---

## 🛡️ Prevention

| Action | Implementation |
|--------|---------------|
| Enable VM health checks | AWS: Auto Recovery; Azure: VM Availability Sets |
| Set CPU/Memory alerts | CloudWatch / Azure Monitor alarms at 80% threshold |
| Use Instance Scheduler | Stop non-production VMs outside business hours |
| Maintain SSH key backups | Store key pairs in a secure secrets manager (AWS Secrets Manager, Azure Key Vault) |
| Regular snapshots | Automate EBS/Azure Disk snapshots daily |
| Enable Session Manager | AWS SSM Session Manager as a no-SSH-port fallback |

---

*← Back to [README](../README.md)*
