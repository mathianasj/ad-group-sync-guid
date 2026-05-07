# Active Directory Data Collection Guide
## For Red Hat GroupSync Operator Configuration

This guide documents the process of collecting Active Directory information needed to configure the Red Hat GroupSync Operator using PowerShell commands.

---

## Overview

The GroupSync Operator synchronizes OpenShift groups with external identity providers like Active Directory. To configure it, you need to gather specific information about your AD environment including:

- LDAP connection details (URL, Base DN, Bind DN)
- User and group attribute mappings
- CA certificate for LDAPS (secure LDAP)

This guide shows how to collect this information using PowerShell commands on a Domain Controller or domain-joined Windows server.

---

## Prerequisites

- Access to a Windows Domain Controller or domain-joined server
- PowerShell with Active Directory module installed
- Domain Administrator credentials
- LDAPS (port 636) enabled on the domain controller

---

## Step-by-Step Data Collection

### 1. Domain Information (Base DN)

**Command:**
```powershell
Get-ADDomain | Select-Object DNSRoot,DistinguishedName,DomainMode | Format-List
```

**What to note:**
- `DistinguishedName` → This is your **Base DN** for LDAP queries
- `DNSRoot` → Domain DNS name

**Screenshot:** `04_domain_info.png`

![Domain Information - Base DN](screenshots/powershell_v5/04_domain_info.png)

**Example output:**
```
DNSRoot           : example.com
DistinguishedName : DC=example,DC=com
DomainMode        : Windows2016Domain
```

**Use in GroupSync:**
```yaml
spec:
  providers:
    - ldap:
        baseDN: "DC=example,DC=com"
```

---

### 2. Domain Controllers (LDAP URL)

**Command:**
```powershell
Get-ADDomainController | Select-Object Name,HostName,IPv4Address | Format-List
```

**What to note:**
- `HostName` → Use this for your LDAP URL
- `IPv4Address` → Can also use IP address if DNS is not available

**Screenshot:** `05_domain_controllers.png`

![Domain Controllers - LDAP URL](screenshots/powershell_v5/05_domain_controllers.png)

**Example output:**
```
Name        : EC2AMAZ-T50PN9U
HostName    : EC2AMAZ-T50PN9U.example.com
IPv4Address : 172.31.0.10
```

**Use in GroupSync:**
```yaml
spec:
  providers:
    - ldap:
        url: "ldap://EC2AMAZ-T50PN9U.example.com:389"
        # OR for secure LDAP:
        url: "ldaps://EC2AMAZ-T50PN9U.example.com:636"
```

---

### 3. User Attributes

**Command:**
```powershell
Get-ADUser Administrator -Properties * | Select-Object SamAccountName,DistinguishedName,UserPrincipalName,CN,GivenName,Surname,mail,memberOf | Format-List
```

**What to note:**
- `SamAccountName` → User ID (typically used for `id` mapping)
- `mail` → Email address
- `CN` → Common name
- `memberOf` → Group memberships (list of group DNs)

**Screenshot:** `06_user_attributes.png`

![User Attributes](screenshots/powershell_v5/06_user_attributes.png)

**Example output:**
```
SamAccountName    : Administrator
DistinguishedName : CN=Administrator,CN=Users,DC=example,DC=com
UserPrincipalName : Administrator@example.com
CN                : Administrator
GivenName         : 
Surname           : 
mail              : admin@example.com
memberOf          : {CN=Domain Admins,CN=Users,DC=example,DC=com, ...}
```

**Use in GroupSync:**
```yaml
spec:
  providers:
    - ldap:
        usersQuery:
          baseDN: "CN=Users,DC=example,DC=com"
          scope: "sub"
          derefAliases: "never"
          filter: "(objectClass=person)"
          attributes:
            id:
              - sAMAccountName
            email:
              - mail
            name:
              - cn
            preferredUsername:
              - sAMAccountName
```

---

### 4. Group Attributes

**Command:**
```powershell
Get-ADGroup "Domain Admins" -Properties * | Select-Object Name,SamAccountName,DistinguishedName,GroupCategory,GroupScope,member | Format-List
```

**What to note:**
- `SamAccountName` → Group ID
- `CN` / `Name` → Group name
- `member` → List of member DNs
- `memberOf` → Parent group memberships (for nested groups)

**Screenshot:** `07_group_attributes.png`

![Group Attributes](screenshots/powershell_v5/07_group_attributes.png)

**Example output:**
```
Name              : Domain Admins
SamAccountName    : Domain Admins
DistinguishedName : CN=Domain Admins,CN=Users,DC=example,DC=com
GroupCategory     : Security
GroupScope        : Global
member            : {CN=Administrator,CN=Users,DC=example,DC=com}
```

**Use in GroupSync:**
```yaml
spec:
  providers:
    - ldap:
        groupsQuery:
          baseDN: "CN=Users,DC=example,DC=com"
          scope: "sub"
          derefAliases: "never"
          filter: "(objectClass=group)"
          attributes:
            name:
              - cn
            members:
              - member
```

---

### 5. All Users (for filter validation)

**Command:**
```powershell
Get-ADUser -Filter * | Select-Object Name,SamAccountName,Enabled | Format-Table -AutoSize
```

**What to note:**
- List of all users in the domain
- Use to validate your LDAP filter will match expected users
- `Enabled` status helps exclude disabled accounts

**Screenshot:** `08_all_users.png`

![All Users List](screenshots/powershell_v5/08_all_users.png)

**LDAP Filter examples:**
```
# All users
(objectClass=person)

# Only enabled users
(&(objectClass=person)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))

# Users in specific OU
(&(objectClass=person)(ou=Engineers))
```

---

### 6. All Groups (for filter validation)

**Command:**
```powershell
Get-ADGroup -Filter * | Select-Object Name,GroupCategory,GroupScope | Format-Table -AutoSize
```

**What to note:**
- List of all groups in the domain
- `GroupCategory`: Security vs Distribution
- `GroupScope`: DomainLocal, Global, Universal

**Screenshot:** `09_all_groups.png`

![All Groups List](screenshots/powershell_v5/09_all_groups.png)

**LDAP Filter examples:**
```
# All groups
(objectClass=group)

# Only security groups
(&(objectClass=group)(groupType:1.2.840.113556.1.4.803:=2147483648))

# Groups with specific naming pattern
(&(objectClass=group)(cn=OCP-*))
```

---

### 7. User Group Memberships (memberOf)

**Command:**
```powershell
Get-ADUser Administrator -Properties memberOf | Select-Object -ExpandProperty memberOf
```

**What to note:**
- Shows how `memberOf` attribute is structured
- Each entry is a full DN of a group
- Used to understand group-to-user relationships

**Screenshot:** `10_user_memberof.png`

![User Group Memberships](screenshots/powershell_v5/10_user_memberof.png)

**Example output:**
```
CN=Domain Admins,CN=Users,DC=example,DC=com
CN=Enterprise Admins,CN=Users,DC=example,DC=com
CN=Schema Admins,CN=Users,DC=example,DC=com
CN=Administrators,CN=Builtin,DC=example,DC=com
```

---

### 8. Group Members (member)

**Command:**
```powershell
Get-ADGroup "Domain Admins" -Properties member | Select-Object -ExpandProperty member
```

**What to note:**
- Shows how `member` attribute is structured
- Each entry is a full DN of a user or nested group
- Used to understand user-to-group relationships

**Screenshot:** `11_group_members.png`

![Group Members](screenshots/powershell_v5/11_group_members.png)

**Example output:**
```
CN=Administrator,CN=Users,DC=example,DC=com
```

---

### 9. LDAP Ports (connection verification)

**Command:**
```powershell
Get-NetTCPConnection -LocalPort 389,636 -State Listen -ErrorAction SilentlyContinue | Select-Object LocalAddress,LocalPort,State | Format-Table -AutoSize
```

**What to note:**
- Port 389: LDAP (unencrypted or STARTTLS)
- Port 636: LDAPS (encrypted with TLS/SSL)
- Verify both ports are listening

**Screenshot:** `12_ldap_ports.png`

![LDAP Ports](screenshots/powershell_v5/12_ldap_ports.png)

**Example output:**
```
LocalAddress LocalPort State
------------ --------- -----
::                 636 Listen
::                 389 Listen
0.0.0.0            636 Listen
0.0.0.0            389 Listen
```

**Recommendation:** Use LDAPS (port 636) for production deployments to encrypt LDAP traffic.

---

### 10. CA Certificate (for LDAPS)

**Commands:**
```powershell
# Get domain controller info
$dc = Get-ADDomainController

# Get certificate from Local Machine Personal store
$cert = Get-ChildItem Cert:\LocalMachine\My | Where-Object {$_.Subject -like "*$($dc.HostName.Split('.')[0])*"} | Select-Object -First 1

# Fallback to Root CA cert if DC cert not found
if (-not $cert) { $cert = Get-ChildItem Cert:\LocalMachine\Root | Select-Object -First 1 }

# Display certificate info
$cert | Select-Object Subject,Issuer,NotBefore,NotAfter,Thumbprint | Format-List
```

**What to note:**
- Certificate Subject and Issuer
- Validity dates (NotBefore, NotAfter)
- Thumbprint for verification

**Screenshot:** `13_ldaps_cert_info.png`

![LDAPS Certificate Information](screenshots/powershell_v5/13_ldaps_cert_info.png)

---

### 11. Export Certificate to PEM Format

**Commands:**
```powershell
# Export certificate bytes
$certBytes = $cert.Export([System.Security.Cryptography.X509Certificates.X509ContentType]::Cert)
[System.IO.File]::WriteAllBytes('C:\ad-ca-cert.cer', $certBytes)

# Convert to PEM format (required for Kubernetes)
$base64 = [Convert]::ToBase64String($certBytes, [System.Base64FormattingOptions]::InsertLineBreaks)
$pem = "-----BEGIN CERTIFICATE-----`n" + $base64 + "`n-----END CERTIFICATE-----"
$pem | Out-File C:\ad-ca-cert.pem -Encoding ASCII -Force

# Display PEM content
Get-Content C:\ad-ca-cert.pem
```

**What to note:**
- The PEM file content (between BEGIN and END markers)
- This will be used to create a Kubernetes secret for the CA bundle

**Screenshot:** `14_pem_certificate.png`

![PEM Certificate Content](screenshots/powershell_v5/14_pem_certificate.png)

**Example output:**
```
-----BEGIN CERTIFICATE-----
MIIDdzCCAl+gAwIBAgIQXvZBzJGfW7lK3Fvv8MWqSzANBgkqhkiG9w0BAQsFADBE
MRUwEwYKCZImiZPyLGQBGRYFbG9jYWwxFzAVBgoJkiaJk/IsZAEZFgdleGFtcGxl
... (many more lines of base64)
-----END CERTIFICATE-----
```

**Use in GroupSync:**

Create a Kubernetes secret with the CA certificate:
```bash
kubectl create secret generic ldap-ca-cert \
  --from-file=ca.crt=ad-ca-cert.pem \
  -n group-sync-operator
```

Reference in GroupSync CR:
```yaml
spec:
  providers:
    - ldap:
        url: "ldaps://EC2AMAZ-T50PN9U.example.com:636"
        ca:
          name: ldap-ca-cert
          key: ca.crt
```

---

### 12. Verify Exported Files

**Command:**
```powershell
Get-Item C:\ad-ca-cert.* | Select-Object Name,Length,LastWriteTime | Format-Table
```

**What to note:**
- Both files should have non-zero size
- `.cer` file: Binary DER format
- `.pem` file: ASCII PEM format (use this for Kubernetes)

**Screenshot:** `16_files_verified.png`

![Exported Certificate Files](screenshots/powershell_v5/16_files_verified.png)

**Example output:**
```
Name            Length LastWriteTime
----            ------ -------------
ad-ca-cert.cer    1437 5/7/2026 5:26:21 PM
ad-ca-cert.pem    2022 5/7/2026 5:26:30 PM
```

---

## Configuration Summary

After running all commands, you'll have the following information:

**Screenshot:** `15_configuration_summary.png`

![GroupSync Configuration Summary](screenshots/powershell_v5/15_configuration_summary.png)

### LDAP Connection
```yaml
spec:
  providers:
    - name: active-directory
      ldap:
        url: "ldaps://EC2AMAZ-T50PN9U.example.com:636"
        baseDN: "DC=example,DC=com"
        bindDN: "CN=Administrator,CN=Users,DC=example,DC=com"
        bindPassword:
          name: ldap-bind-password
          key: password
        ca:
          name: ldap-ca-cert
          key: ca.crt
        insecure: false
```

### User Query
```yaml
        usersQuery:
          baseDN: "DC=example,DC=com"
          scope: "sub"
          derefAliases: "never"
          filter: "(objectClass=person)"
          attributes:
            id:
              - sAMAccountName
            email:
              - mail
            name:
              - cn
            preferredUsername:
              - sAMAccountName
```

### Group Query
```yaml
        groupsQuery:
          baseDN: "DC=example,DC=com"
          scope: "sub"
          derefAliases: "never"
          filter: "(objectClass=group)"
          attributes:
            name:
              - cn
            members:
              - member
```

---

## Complete GroupSync CR Example

**Important Filter Notes:**
- **User filter** excludes disabled accounts - only syncs enabled users
- **Group filter** only syncs groups with names starting with `OCP-` - **modify this to match your naming convention**

```yaml
apiVersion: redhatcop.redhat.io/v1alpha1
kind: GroupSync
metadata:
  name: ad-sync
  namespace: group-sync-operator
spec:
  schedule: "*/30 * * * *"  # Every 30 minutes
  providers:
    - name: active-directory
      ldap:
        # Connection details
        url: "ldaps://EC2AMAZ-T50PN9U.example.com:636"
        baseDN: "DC=example,DC=com"
        bindDN: "CN=Administrator,CN=Users,DC=example,DC=com"
        bindPassword:
          name: ldap-bind-password
          key: password
        ca:
          name: ldap-ca-cert
          key: ca.crt
        insecure: false
        
        # User query
        usersQuery:
          baseDN: "DC=example,DC=com"
          scope: "sub"
          derefAliases: "never"
          # Filter: enabled users only (excludes disabled accounts)
          # Remove the !(userAccountControl...) clause to include disabled users
          filter: "(&(objectClass=person)(!(userAccountControl:1.2.840.113556.1.4.803:=2)))"
          attributes:
            id:
              - sAMAccountName
            email:
              - mail
            name:
              - cn
            preferredUsername:
              - sAMAccountName
        
        # Group query
        groupsQuery:
          baseDN: "DC=example,DC=com"
          scope: "sub"
          derefAliases: "never"
          # Filter: ONLY groups with names starting with "OCP-"
          # Change (cn=OCP-*) to match your group naming pattern
          # Use (objectClass=group) to sync ALL groups
          filter: "(&(objectClass=group)(cn=OCP-*))"
          attributes:
            name:
              - cn
            members:
              - member
```

### Common Filter Variations

**Sync all groups:**
```yaml
filter: "(objectClass=group)"
```

**Sync groups matching a pattern:**
```yaml
filter: "(&(objectClass=group)(cn=OpenShift-*))"  # Groups starting with "OpenShift-"
filter: "(&(objectClass=group)(cn=*-OCP))"        # Groups ending with "-OCP"
filter: "(&(objectClass=group)(description=*OpenShift*))"  # Groups with "OpenShift" in description
```

**Sync all users (including disabled):**
```yaml
filter: "(objectClass=person)"
```

**Sync users in a specific OU:**
```yaml
filter: "(&(objectClass=person)(ou=Engineering))"
```

---

## Prerequisites for Deployment

### 1. Create LDAP Bind Password Secret

```bash
kubectl create secret generic ldap-bind-password \
  --from-literal=password='YourPasswordHere' \
  -n group-sync-operator
```

### 2. Create CA Certificate Secret

```bash
kubectl create secret generic ldap-ca-cert \
  --from-file=ca.crt=ad-ca-cert.pem \
  -n group-sync-operator
```

### 3. Apply GroupSync CR

```bash
kubectl apply -f groupsync-ad.yaml
```

---

## Verification

After deploying the GroupSync CR:

### 1. Check GroupSync Status
```bash
kubectl get groupsync ad-sync -n group-sync-operator -o yaml
```

### 2. View Sync Logs
```bash
kubectl logs -n group-sync-operator -l app=group-sync-operator -f
```

### 3. Verify OpenShift Groups Created
```bash
kubectl get groups
```

### 4. Test LDAP Connectivity
```bash
# From a pod with ldapsearch installed
ldapsearch -x -H ldaps://EC2AMAZ-T50PN9U.example.com:636 \
  -D "CN=Administrator,CN=Users,DC=example,DC=com" \
  -w 'YourPasswordHere' \
  -b "DC=example,DC=com" \
  "(objectClass=group)" cn
```

---

## Troubleshooting

### LDAPS Connection Issues

**Problem:** Certificate validation errors

**Solution:**
- Verify CA certificate is correct: `openssl x509 -in ad-ca-cert.pem -text -noout`
- Check certificate is properly formatted (PEM with BEGIN/END markers)
- Ensure secret is created in the correct namespace
- Verify the secret name matches the CR configuration

### No Groups Synced

**Problem:** GroupSync runs but no groups appear in OpenShift

**Solutions:**
1. Check LDAP filter matches groups:
   ```powershell
   Get-ADGroup -Filter * | Where-Object {$_.Name -like "OCP-*"}
   ```
2. Verify baseDN includes the groups location
3. Check group members attribute contains user DNs
4. Review GroupSync operator logs for errors

### Authentication Failures

**Problem:** Bind DN authentication fails

**Solutions:**
1. Verify bind DN format: `CN=Username,CN=Users,DC=example,DC=com`
2. Test credentials with ldapsearch
3. Ensure password secret is correctly created
4. Check if account is enabled and not expired

---

## Reference

- [Red Hat GroupSync Operator Documentation](https://github.com/redhat-cop/group-sync-operator)
- [Active Directory LDAP Attributes](https://docs.microsoft.com/en-us/windows/win32/adschema/attributes-all)
- [LDAP Filter Syntax](https://ldap.com/ldap-filters/)

---

## Screenshots Index

All screenshots referenced in this guide are located in `screenshots/powershell_v5/`:

| Screenshot | Description | YAML Field |
|------------|-------------|------------|
| `04_domain_info.png` | Domain Base DN | `spec.providers[].ldap.baseDN` |
| `05_domain_controllers.png` | LDAP URL hostname | `spec.providers[].ldap.url` |
| `06_user_attributes.png` | User attribute mapping | `spec.providers[].ldap.usersQuery.attributes` |
| `07_group_attributes.png` | Group attribute mapping | `spec.providers[].ldap.groupsQuery.attributes` |
| `08_all_users.png` | User filter validation | `spec.providers[].ldap.usersQuery.filter` |
| `09_all_groups.png` | Group filter validation | `spec.providers[].ldap.groupsQuery.filter` |
| `10_user_memberof.png` | User-to-group relationships | Understanding `memberOf` |
| `11_group_members.png` | Group-to-user relationships | Understanding `member` |
| `12_ldap_ports.png` | Port availability | LDAP/LDAPS connectivity |
| `13_ldaps_cert_info.png` | Certificate details | CA trust validation |
| `14_pem_certificate.png` | PEM certificate content | `spec.providers[].ldap.ca` secret |
| `15_configuration_summary.png` | Complete configuration | All YAML fields |
| `16_files_verified.png` | Exported certificate files | File verification |

---

*Document generated: 2026-05-07*
