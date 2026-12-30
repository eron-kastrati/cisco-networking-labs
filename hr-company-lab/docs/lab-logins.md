# Lab logins

These were made up for this lab and are public on purpose. Don't reuse any of them on real equipment.

| Where | User | Password |
|---|---|---|
| Console and SSH on every company device | netadmin | Lab-Admin-2026 |
| `enable` on every company device | | Lab-Enable-2026 |
| RADIUS account (routers and Layer 3 switches) | eng.support | Lab-Support-2026 |

SSH is only accepted from the IT subnet, 10.10.30.0/26. From IT-PC1:

```
ssh -l netadmin 10.255.0.5
```

## Wi-Fi

| Network | Where | Passphrase |
|---|---|---|
| HRCompany-HQ | Headquarters staff | HRCompany-Staff-26 |
| HRCompany-Guest | Headquarters guests | Welcome-Guest-26 |
| HRCompany-BR1 | Branch 1 staff | HRCompany-Staff-26 |

## Shared keys in the configs

| Used for | Key |
|---|---|
| IPsec pre-shared key | Lab-Vpn-Key-2026 |
| RADIUS | Lab-Radius-2026 |
| OSPF authentication | Hr-Ospf-26 |
| SNMP read-only community | hrcompany-ro |
