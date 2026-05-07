# Active Directory Data Collection for Red Hat GroupSync Operator

This repository contains comprehensive documentation for collecting Active Directory information needed to configure the Red Hat GroupSync Operator for OpenShift.

## 📋 Overview

The Red Hat GroupSync Operator synchronizes OpenShift groups with external identity providers like Active Directory. This guide documents the complete process of gathering the required AD information using PowerShell commands with screenshot documentation of each step.

## 📚 Documentation

### [AD_DATA_COLLECTION_GUIDE.md](AD_DATA_COLLECTION_GUIDE.md)

Complete step-by-step guide including:
- **PowerShell commands** for gathering AD information
- **Screenshots** showing expected output for each step
- **LDAP attribute mappings** for users and groups
- **Certificate export** instructions for LDAPS
- **Complete GroupSync CR example** with all configuration fields
- **Troubleshooting guide** for common issues
- **Verification steps** after deployment

## 🎯 What Information is Collected

1. **Domain Information** - Base DN for LDAP queries
2. **Domain Controllers** - LDAP URL hostname and IP
3. **User Attributes** - sAMAccountName, mail, cn, memberOf mappings
4. **Group Attributes** - cn, member attribute mappings
5. **All Users/Groups** - For LDAP filter validation
6. **Membership Relationships** - memberOf and member attributes
7. **LDAP Ports** - Verification of 389 (LDAP) and 636 (LDAPS)
8. **CA Certificate** - Exported in PEM format for LDAPS trust

## 🚀 Quick Start

### Prerequisites
- Windows Domain Controller or domain-joined server
- PowerShell with Active Directory module
- Domain Administrator credentials
- LDAPS enabled on domain controller (for secure connections)

### Using the Guide

1. Open PowerShell on your Windows server
2. Follow [AD_DATA_COLLECTION_GUIDE.md](AD_DATA_COLLECTION_GUIDE.md)
3. Execute each PowerShell command documented
4. Note the output values needed for GroupSync configuration
5. Export the CA certificate for LDAPS
6. Use the complete GroupSync CR example to deploy

### Example Output

The guide includes screenshots for all 16 steps:
- Domain Base DN: `DC=example,DC=com`
- LDAP URL: `ldaps://dc-hostname.example.com:636`
- CA Certificate: Exported to `C:\ad-ca-cert.pem`
- Complete configuration summary with all YAML fields

## 📸 Screenshots

All screenshots are located in `screenshots/powershell_v5/` and referenced throughout the guide:

| Step | Screenshot | Information |
|------|------------|-------------|
| 1-3 | Setup | PowerShell environment |
| 4 | Domain info | Base DN |
| 5 | Domain controllers | LDAP URL |
| 6 | User attributes | User mappings |
| 7 | Group attributes | Group mappings |
| 8-9 | All users/groups | Filter validation |
| 10-11 | Memberships | Relationship structure |
| 12 | LDAP ports | Connectivity |
| 13-14 | Certificates | CA cert in PEM format |
| 15 | Configuration summary | Complete reference |
| 16 | File verification | Export validation |

## 🔧 Deployment

After collecting the information, deploy to OpenShift:

### 1. Create Secrets

```bash
# LDAP bind credentials
kubectl create secret generic ldap-bind-password \
  --from-literal=password='YourPasswordHere' \
  -n group-sync-operator

# CA certificate for LDAPS
kubectl create secret generic ldap-ca-cert \
  --from-file=ca.crt=ad-ca-cert.pem \
  -n group-sync-operator
```

### 2. Apply GroupSync CR

See [AD_DATA_COLLECTION_GUIDE.md](AD_DATA_COLLECTION_GUIDE.md) for the complete GroupSync CR example with all configuration fields populated.

### 3. Verify

```bash
# Check sync status
kubectl get groupsync -n group-sync-operator

# View OpenShift groups
kubectl get groups

# Check logs
kubectl logs -n group-sync-operator -l app=group-sync-operator
```

## 📖 Reference

- [Red Hat GroupSync Operator](https://github.com/redhat-cop/group-sync-operator)
- [Active Directory LDAP Attributes](https://docs.microsoft.com/en-us/windows/win32/adschema/attributes-all)
- [LDAP Filter Syntax](https://ldap.com/ldap-filters/)

## 🤝 Contributing

This documentation was created to help teams integrate Active Directory with OpenShift GroupSync Operator. Feel free to submit issues or improvements.

## 📄 License

Documentation is provided as-is for reference purposes.

---

*Last updated: 2026-05-07*
