# Phase 5 — Privilege Escalation Enumeration (Standard Checks)

## Goal

Run the standard Windows local-privesc checklist as `fred.green` before assuming a more exotic path is needed.

after landing the `fred.green` shell through this cmd `evil-winrm-py -u 'fred.green' -p '7ERRI9Q0YEfvJYF' -i 10.0.26.184`

This command shows if 1433 shows up listening

```powershell
netstat -ano

# Results
Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       888
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:1433           0.0.0.0:0              LISTENING       3556
  TCP    0.0.0.0:3389           0.0.0.0:0              LISTENING       428

```

This command checks if sqlcmd is already available

```powershell
Get-Command sqlcmd -ErrorAction SilentlyContinue

# Results
CommandType     Name                                               Version    Source
-----------     ----                                               -------    ------
Application     SQLCMD.EXE                                         17.0.10... C:\Program Files\Microsoft SQL Server\C...

```

See `06-privesc-mssql.md` for the confirmed path from here to the flag.
