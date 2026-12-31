---
title: Kerberos
section: Network Services
order: 110
updated: 2026-08-28
---

# Kerberos 5 (KDC)

Kerberos provides strong mutual authentication for client/server applications using secret-key cryptography. It is the standard for enterprise network authentication and is required by Active Directory environments.

---

## Server Setup (KDC)

### Configuration

Edit `/etc/krb5.conf`:

```ini
[libdefaults]
    default_realm = SHANIOS.LOCAL
    dns_lookup_realm = false
    dns_lookup_kdc = false
    forwardable = true

[realms]
    SHANIOS.LOCAL = {
        kdc = kdc.shanios.local
        admin_server = kdc.shanios.local
    }

[domain_realm]
    .shanios.local = SHANIOS.LOCAL
    shanios.local = SHANIOS.LOCAL
```

### Initialize the Realm Database

```bash
# Create the realm database (prompts for a master password)
sudo kdb5_util create -s -r SHANIOS.LOCAL

# Start services
sudo systemctl enable --now krb5kdc
sudo systemctl enable --now kadmin
```

### Principal Administration

```bash
# Open the admin shell (runs locally as root, bypasses network auth)
sudo kadmin.local

# Inside kadmin.local:
addprinc admin/admin          # create an admin principal
addprinc youruser             # create a user principal
addprinc -randkey host/kdc.shanios.local  # create a host service principal
ktadd host/kdc.shanios.local  # export to /etc/krb5.keytab
listprincs                    # list all principals
delprinc olduser              # delete a principal
quit
```

### Remote Admin Access (kadm5.acl)

Remote `kadmin` requires an ACL file. Create `/var/lib/kerberos/krb5kdc/kadm5.acl` granting admin principals full rights (match the realm to yours):

```text
*/admin@SHANIOS.LOCAL *
```

Then restart the KDC to pick it up:

```bash
sudo systemctl restart krb5kdc
```

### Firewall

```bash
sudo firewall-cmd --add-port=88/tcp --add-port=88/udp --permanent   # KDC (authentication)
sudo firewall-cmd --add-port=749/tcp --permanent                     # kadmin (admin)
sudo firewall-cmd --add-port=464/tcp --add-port=464/udp --permanent  # kpasswd (password change)
sudo firewall-cmd --reload
```

### Persistence

Kerberos database files are stored in `/var/lib/kerberos/krb5kdc` and **not** bind-mounted on this image — there is no `/data/varlib/kerberos` entry in `fstab`, so the KDC database is rebuilt after a reboot or slot switch.

---

## Client Usage

### Obtain a Ticket

```bash
# Authenticate and obtain a Kerberos ticket
kinit youruser@SHANIOS.LOCAL

# List active tickets and their expiry
klist

# Renew a ticket before it expires
kinit -R

# Destroy all tickets (log out)
kdestroy
```

### Test Authentication

```bash
# Verify you can reach the KDC
kinit admin/admin@SHANIOS.LOCAL

# Check DNS resolves the KDC correctly
host kdc.shanios.local
```

### SSH with Kerberos (GSSAPI)

On the SSH server, enable GSSAPI authentication in `/etc/ssh/sshd_config`:

```text
GSSAPIAuthentication yes
```

```bash
sudo systemctl restart sshd
```

On the client, obtain a ticket first, then connect — no password prompt:

```bash
kinit youruser@SHANIOS.LOCAL
ssh youruser@kdc.shanios.local
```

Confirm the ticket was accepted with `klist` on either machine.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `Cannot contact any KDC for realm` | Check that `krb5kdc` is running (`systemctl status krb5kdc`) and that UDP/TCP 88 is open in the firewall |
| `Clock skew too great` | Kerberos requires clocks within 5 minutes — sync with `sudo timedatectl set-ntp true` |
| `Client not found in Kerberos database` | The principal does not exist — create it with `sudo kadmin.local` → `addprinc username` |
| `Decrypt integrity check failed` | Wrong password, or the keytab is stale — regenerate with `ktadd` in `kadmin.local` |

## See Also

- [OpenSSH](openssh)
- [Security features](../security/features.md)
