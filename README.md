# OSCP-LK — "New Hire" Box Writeup

**Target:** `10.0.26.184` (hostname `WIN-0MTGMLVOBBO`)
**OS:** Windows Server 2022 (Build 20348), standalone/workgroup machine
**Difficulty:** Easy
**Goal:** Obtain the `sysadmin` account's password

---

## Navigation

| File                                             | Phase                                                        | Status                      |
| ------------------------------------------------ | ------------------------------------------------------------ | --------------------------- |
| [01-enumeration.md](01-enumeration.md)           | Port scanning & service enum                                 | ✅ Done                     |
| [02-smb-foothold.md](02-smb-foothold.md)         | Anonymous SMB access → leaked password                       | ✅ Done                     |
| [03-keepass-cracking.md](03-keepass-cracking.md) | KeePass vault extraction & cracking                          | ✅ Done                     |
| [04-initial-access.md](04-initial-access.md)     | Shell as `fred.green` via WinRM                              | ✅ Done                     |
| [05-privesc-enum.md](05-privesc-enum.md)         | Post-exploitation enumeration (winPEAS, tasks, services)     | ✅ Done — inconclusive      |
| [06-privesc-mssql.md](06-privesc-mssql.md)       | MSSQL impersonation → shell as `sysadmin` → credential found | ✅ Done — **flag obtained** |

---

## 🏁 Flag

```
sysadmin:RRxcgEJSpZPnQAR90
```

## One-paragraph summary

Anonymous/guest SMB access exposed an HR share with onboarding documents, one of which leaked a default
password (`MegaCorp2026!`). That password worked for a low-privilege user (`tim.torner`), who had read access
to an `IT` share containing a legacy KeePass 1.x database. The database's master password was cracked offline
(`princess`), revealing credentials for `fred.green`, who has SMB and WinRM access but no useful Windows
privilege. Standard local privesc enumeration (winPEAS, scheduled tasks, services) turned up nothing usable.
The actual path was a locally-listening MSSQL instance (invisible to external nmap, found via `sqlcmd` already
installed on the box) where `fred.green` held `IMPERSONATE` rights on `sa`. Impersonating `sa` and enabling
`xp_cmdshell` revealed that SQL Server itself runs as the `sysadmin` Windows account — command execution there
was effectively a shell as the target user. From that shell, an `ssh.lnk` shortcut in `sysadmin`'s Documents
folder had the account's own password embedded in its arguments (a mistake on the shortcut author's part),
which was independently verified via a fresh SMB authentication.

## Key lesson learned

The hardest part of this box wasn't the technical exploitation — it was recognizing that **a locally-listening
service invisible to the external nmap scan** (MSSQL on 1433) was the actual way forward, after host-level
enumeration (scheduled tasks, services, file ACLs) hit a dead end. See `05-privesc-enum.md` for what was
checked and ruled out, and `06-privesc-mssql.md` for the reasoning on why "enumerate what's listening locally,
not just what nmap saw from outside" should be a reflexive step on every Windows box.
