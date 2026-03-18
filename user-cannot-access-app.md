# 🔐 Runbook: User Cannot Access Application

**Severity:** P2–P3 (isolated user) / P1 (all users locked out)  
**Platforms:** AWS (IAM, Cognito), Azure (Entra ID / Azure AD), Oracle Cloud (IDCS), SSO, MFA  
**Last Updated:** 2025  

---

## 📋 Symptoms

- User reports: *"I can't log in"*, *"Access denied"*, *"My account is locked"*
- Browser shows `401 Unauthorized` or `403 Forbidden`
- SSO / federated login redirects to an error page
- MFA prompt appears but codes are rejected
- User can log in but sees *"You don't have permission to view this page"*
- Entire group or department suddenly loses access (suggests a policy/role change)

---

## 🔍 Diagnostic Steps

Start by asking the user three key questions:
1. What **exact error message** do they see? (screenshot is best)
2. Is this happening on **all browsers / devices**, or just one?
3. Did this **work before**, or is it a new account?

---

### 1. Check If the Issue Is Isolated or Widespread

```bash
# Is this affecting one user, a group, or everyone?
# - One user   → likely an account, role, or MFA issue
# - One group  → likely a policy or group membership change
# - Everyone   → likely a service/identity provider outage or config change

# Check your SSO / identity provider status page:
# Azure AD / Entra ID: https://status.azure.com
# Okta:                https://status.okta.com
# AWS IAM:             https://health.aws.amazon.com
```

---

### 2. Check the User's Account Status

**Azure Active Directory / Entra ID:**
```bash
# Check if the user account is enabled
az ad user show --id user@yourdomain.com --query "{UPN:userPrincipalName, AccountEnabled:accountEnabled}"

# List all groups the user belongs to
az ad user get-member-groups --id user@yourdomain.com -o table

# Check sign-in logs for the user (requires Azure AD P1/P2)
# Azure Portal → Azure Active Directory → Sign-in logs → Filter by user
```

**AWS IAM:**
```bash
# Check if the user exists and is active
aws iam get-user --user-name <username>

# List the user's groups
aws iam list-groups-for-user --user-name <username>

# List the user's attached policies
aws iam list-attached-user-policies --user-name <username>
aws iam list-user-policies --user-name <username>   # Inline policies

# Check if their access keys are active (for API/CLI access issues)
aws iam list-access-keys --user-name <username>
```

**OCI Identity:**
```bash
# Get user details
oci iam user get --user-id <user-ocid>

# List user's group memberships
oci iam user-group-membership list --user-id <user-ocid>
```

---

### 3. Check for Account Lockouts

**Azure AD — Locked accounts:**
```bash
# Check if account is blocked for sign-in
az ad user show --id user@yourdomain.com \
  --query "{AccountEnabled:accountEnabled, State:userState}"

# Unlock via portal: Azure AD → Users → Select user → Reset password / Unblock sign-in
```

**Active Directory (on-premises / hybrid):**
```bash
# On a Domain Controller:
# Check lockout status
net user <username> /domain | findstr "Account active"

# PowerShell: check lockout details
Get-ADUser -Identity <username> -Properties LockedOut, BadLogonCount, LastBadPasswordAttempt

# Unlock the account
Unlock-ADAccount -Identity <username>
```

---

### 4. Check Role and Permission Assignments

**AWS — Test what permissions a user actually has:**
```bash
# Simulate an action to check if it would be allowed
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::<account-id>:user/<username> \
  --action-names s3:GetObject \
  --resource-arns arn:aws:s3:::my-bucket/*
```

**Azure — Check effective permissions:**
```bash
# List role assignments for a user
az role assignment list --assignee user@yourdomain.com -o table

# Check if a specific role is assigned
az role assignment list \
  --assignee user@yourdomain.com \
  --role "Contributor" \
  --scope /subscriptions/<subscription-id>
```

---

### 5. Check MFA / Conditional Access Issues

**Symptoms of MFA problems:**
- User receives no code on their device
- Code is rejected even though it looks correct
- MFA push notification doesn't arrive

**Diagnostic steps:**
```bash
# Azure AD — Check if MFA is enforced for the user
# Azure Portal → Azure AD → Users → Multi-Factor Authentication

# Check Conditional Access policies that might be blocking access
# Azure Portal → Azure AD → Security → Conditional Access → Policies
# → Review which policies apply to the user and what conditions they enforce
```

**Common MFA fixes:**
```bash
# Time drift causes TOTP codes to be rejected
# Fix: Sync the user's device clock (NTP)
sudo ntpdate pool.ntp.org       # Linux
w32tm /resync                   # Windows

# AWS MFA — deactivate and re-enable for a user
aws iam deactivate-mfa-device --user-name <username> --serial-number <mfa-arn>
# Then guide user to re-enrol via AWS Console → My Security Credentials
```

---

### 6. Review Application-Level Access Controls

> After confirming the identity/IAM layer is fine, check the application itself.

```bash
# Check application logs for authorisation errors
sudo tail -f /var/log/myapp/app.log | grep -E '401|403|denied|unauthorized'

# Check if the user's role/group is correctly mapped in the application's config
cat /etc/myapp/roles.conf
cat /opt/myapp/config/permissions.yml

# For web applications, test directly with curl (using a valid token)
curl -H "Authorization: Bearer <user-token>" \
  https://app.yourdomain.com/api/resource
```

---

## 🛠️ Common Fixes

### Fix 1 — Unlock a Locked Account

**Azure AD:**
```bash
# Via CLI
az ad user update --id user@yourdomain.com --account-enabled true
```

**AWS — Re-enable console access:**
```bash
# Delete and recreate console login profile
aws iam delete-login-profile --user-name <username>
aws iam create-login-profile \
  --user-name <username> \
  --password 'Temp@Password123!' \
  --password-reset-required
```

---

### Fix 2 — Fix Missing Group Membership or Role Assignment

**Azure AD — Add user to a group:**
```bash
# Get the group object ID
az ad group show --group "App-Readers" --query id -o tsv

# Add the user to the group
az ad group member add \
  --group "App-Readers" \
  --member-id $(az ad user show --id user@yourdomain.com --query id -o tsv)
```

**AWS — Attach a policy to a user:**
```bash
aws iam attach-user-policy \
  --user-name <username> \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
```

**Azure — Assign a role:**
```bash
az role assignment create \
  --assignee user@yourdomain.com \
  --role "Reader" \
  --scope /subscriptions/<subscription-id>/resourceGroups/<rg-name>
```

---

### Fix 3 — Reset Password and Force Re-Login

**Azure AD:**
```bash
az ad user update \
  --id user@yourdomain.com \
  --password 'NewTemp@Password1!' \
  --force-change-password-next-sign-in true
```

**AWS:**
```bash
aws iam update-login-profile \
  --user-name <username> \
  --password 'NewTemp@Password1!' \
  --password-reset-required
```

---

### Fix 4 — Re-enrol MFA

```bash
# Azure AD — Reset MFA for a specific user
# Azure Portal → Azure AD → Users → Select user → Authentication methods → Require re-register MFA

# AWS — Remove and re-enable MFA device
aws iam deactivate-mfa-device \
  --user-name <username> \
  --serial-number <mfa-device-arn>
# Instruct user to re-scan the QR code via console
```

---

### Fix 5 — Fix SSO / SAML Configuration Issues

```bash
# Test the SAML assertion being sent by the IdP
# Use browser developer tools → Network tab → capture the SAML response
# Decode it at: https://www.samltool.com/decode.php

# Common causes of SSO failure:
# 1. Mismatched Entity ID between IdP and SP
# 2. Expired SAML signing certificate
# 3. Clock skew > 5 minutes between IdP and SP servers
# 4. NameID format mismatch

# Check IdP certificate expiry
echo | openssl s_client -connect your-idp.com:443 2>/dev/null \
  | openssl x509 -noout -dates
```

---

## 🔄 Escalation Path

| Scenario | Escalate To |
|----------|-------------|
| All users locked out of SSO | Identity/Security team immediately — potential security incident |
| SAML/OIDC config changes needed | Platform or IAM admin |
| Conditional Access policy conflict | Azure AD admin |
| Suspected account compromise | Security team — do NOT re-enable account until investigated |
| Application-side permissions | Application owner/development team |

---

## 🛡️ Prevention

| Action | Implementation |
|--------|---------------|
| Self-service password reset | Enable SSPR in Azure AD; reduce helpdesk tickets by 60% |
| MFA backup codes | Enforce users to save backup codes during MFA enrolment |
| Audit log alerts | Alert on bulk role removals or group membership changes |
| Access reviews | Quarterly reviews of group memberships using Azure AD Access Reviews |
| Least privilege policy | Grant minimum permissions needed; review monthly |
| Service account monitoring | Alert on service account login from new IP addresses |
| Conditional Access baseline | Block legacy auth, require MFA for all admin roles |

### Useful Audit Commands to Run Regularly:

```bash
# AWS: Find users with no MFA enabled (security risk)
aws iam generate-credential-report
aws iam get-credential-report --output text --query Content | base64 -d | \
  awk -F',' 'NR>1 && $8=="false" {print $1, "- No MFA!"}'

# Azure: Find users with no MFA registered
az ad user list --query "[?!onPremisesSyncEnabled].userPrincipalName" -o tsv
```

---

*← Back to [README](../README.md)*
