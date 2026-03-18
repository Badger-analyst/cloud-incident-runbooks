# 🌐 Runbook: Website Slow or Down

**Severity:** P1 (completely down) / P2 (severely degraded)  
**Platforms:** AWS (EC2, ALB, CloudFront, Route 53), Azure (App Service, Front Door), OCI, Nginx, Apache  
**Last Updated:** 2025  

---

## 📋 Symptoms

- Website returns `502 Bad Gateway`, `503 Service Unavailable`, or `504 Gateway Timeout`
- Page load times exceed 10–30 seconds (normally < 2 seconds)
- Users report blank pages, spinning loaders, or partial content
- Monitoring alert: HTTP error rate spike, response time threshold breached
- Health check endpoint (`/health` or `/ping`) is failing
- Load balancer marking targets as `unhealthy`

---

## 🔍 Diagnostic Steps

### 1. Confirm the Scope — Is It Totally Down or Just Slow?

```bash
# Quick HTTP check — what status code are we getting?
curl -o /dev/null -s -w "HTTP Status: %{http_code}\nTotal Time: %{time_total}s\n" \
  https://your-website.com

# Test from multiple locations using an external tool
# https://downforeveryoneorjustme.com
# https://www.isitdownrightnow.com

# Check if it's a DNS issue
nslookup your-website.com
dig your-website.com +short
```

---

### 2. Check the Load Balancer

**AWS ALB — Check Target Health:**
```bash
aws elbv2 describe-target-health \
  --target-group-arn arn:aws:elasticloadbalancing:<region>:<account>:targetgroup/<name>/<id>
```
> Look for targets in `unhealthy` state.

**Azure Application Gateway / Front Door:**
```bash
az network application-gateway show-backend-health \
  --name <gateway-name> \
  --resource-group <rg-name>
```

---

### 3. Check Web Server Status on the VM

```bash
# SSH into the web server instance
ssh -i your-key.pem ec2-user@<instance-ip>

# Check if the web server process is running
sudo systemctl status nginx
sudo systemctl status apache2   # or httpd for RHEL

# Check if it's listening on the correct port
sudo ss -tlnp | grep ':80\|:443\|:8080'

# Tail live logs to see real-time errors
sudo tail -f /var/log/nginx/error.log
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/apache2/error.log
```

---

### 4. Check Application / Backend Server

```bash
# Is the app process running?
ps aux | grep -E 'node|python|java|php|gunicorn|uwsgi'

# Check application port is listening
sudo ss -tlnp | grep ':<app-port>'

# Test the app directly (bypass load balancer)
curl -v http://localhost:<app-port>/health

# Review application logs
sudo tail -f /var/log/myapp/app.log
sudo journalctl -u myapp -f --since "1 hour ago"
```

---

### 5. Check Server Resources

```bash
# CPU usage — is anything maxing out a core?
top -bn1 | head -20
mpstat 1 5

# Memory — is the server swapping heavily?
free -h
vmstat 1 5

# Disk I/O — is something hammering the disk?
iostat -x 1 5
iotop

# Network connections — connection flood or TIME_WAIT buildup?
ss -s
netstat -an | awk '/^tcp/ {print $6}' | sort | uniq -c | sort -rn
```

---

### 6. Check Database Connectivity

> Slow database queries are one of the most common causes of a slow website.

```bash
# Test DB connectivity from the app server
mysql -h <db-host> -u <user> -p -e "SELECT 1;"
psql -h <db-host> -U <user> -c "SELECT 1;"

# Check active queries on MySQL (look for long-running queries)
mysql -e "SHOW PROCESSLIST;"
mysql -e "SHOW FULL PROCESSLIST;" | grep -v Sleep

# PostgreSQL active queries
psql -c "SELECT pid, now() - query_start AS duration, query, state 
         FROM pg_stat_activity 
         WHERE state != 'idle' 
         ORDER BY duration DESC LIMIT 10;"
```

---

### 7. Check DNS and SSL Certificate

```bash
# Check DNS propagation
dig your-website.com @8.8.8.8
dig your-website.com @1.1.1.1

# Check SSL certificate expiry (expired cert = browser shows error page)
echo | openssl s_client -connect your-website.com:443 -servername your-website.com 2>/dev/null \
  | openssl x509 -noout -dates

# Quick SSL check
curl -vI https://your-website.com 2>&1 | grep -E 'expire|SSL|certificate'
```

---

## 🛠️ Common Fixes

### Fix 1 — Restart the Web Server or Application

```bash
# Nginx
sudo systemctl restart nginx
sudo nginx -t && sudo systemctl reload nginx   # Graceful reload (no downtime)

# Apache
sudo systemctl restart apache2
sudo apachectl configtest && sudo systemctl reload apache2

# Application service
sudo systemctl restart myapp

# Verify it came back up
sudo systemctl status nginx
curl -I http://localhost
```

---

### Fix 2 — Scale Up / Add Capacity (Traffic Spike)

**AWS — Manual scaling:**
```bash
# Increase desired count in Auto Scaling Group
aws autoscaling set-desired-capacity \
  --auto-scaling-group-name <asg-name> \
  --desired-capacity 4

# Or increase instance type (stop → resize → start)
aws ec2 stop-instances --instance-ids i-XXXXXXXXX
aws ec2 modify-instance-attribute \
  --instance-id i-XXXXXXXXX \
  --instance-type '{"Value": "t3.large"}'
aws ec2 start-instances --instance-ids i-XXXXXXXXX
```

---

### Fix 3 — Clear Application or Web Server Cache

```bash
# Nginx cache
sudo find /var/cache/nginx -type f -delete
sudo systemctl reload nginx

# Varnish cache
varnishadm "ban req.url ~ /"

# Redis cache flush (use carefully in production)
redis-cli FLUSHDB       # Flushes current database only
```

---

### Fix 4 — Fix High Database Load

```bash
# Kill a runaway query in MySQL
mysql -e "KILL QUERY <process-id>;"

# Kill in PostgreSQL
psql -c "SELECT pg_terminate_backend(<pid>);"

# Add a temporary index if a slow query is causing the load
# (analyse the query with EXPLAIN first)
mysql -e "EXPLAIN SELECT * FROM orders WHERE status = 'pending';"
```

---

### Fix 5 — Renew an Expired SSL Certificate

```bash
# Using Certbot (Let's Encrypt)
sudo certbot renew --nginx
sudo certbot renew --apache

# Force renewal even if not near expiry
sudo certbot renew --force-renewal

# Verify
sudo certbot certificates
```

---

### Fix 6 — Fix DNS Record

**AWS Route 53:**
```bash
# List current records
aws route53 list-resource-record-sets --hosted-zone-id <ZONE_ID>

# Create a change batch JSON and apply:
aws route53 change-resource-record-sets \
  --hosted-zone-id <ZONE_ID> \
  --change-batch file://dns-change.json
```

---

## 🔄 Escalation Path

1. If the site cannot be recovered within 15 minutes, activate your **incident communication plan** — notify stakeholders via your status page (e.g., Statuspage.io)
2. Check the cloud provider status page for a regional outage before continuing to troubleshoot internally
3. Escalate to the database team if DB queries are the bottleneck
4. Escalate to the network/security team if a DDoS attack is suspected (`netstat` showing massive connection volumes)

---

## 🛡️ Prevention

| Action | Implementation |
|--------|---------------|
| Health check endpoints | Implement `/health` returning `200 OK` on all apps |
| Load balancer health checks | Configure ALB/Azure to check every 30s, 2 failure threshold |
| Auto Scaling | Set scale-out at 60% CPU, scale-in at 30% CPU |
| SSL certificate alerts | Alert 30 days before expiry (AWS ACM auto-renews; Let's Encrypt needs monitoring) |
| Database slow query log | Enable in MySQL/Postgres; alert on queries > 2 seconds |
| CDN for static assets | CloudFront / Azure CDN / Fastly reduces origin load by 60–80% |
| Uptime monitoring | External monitors: UptimeRobot, Pingdom, AWS Synthetics |

---

*← Back to [README](../README.md)*
