# Phase 1: Enumeration

## Goal

Find every open port/service before touching anything else. Full-port scan first, then targeted
version/script scan — doing both at once (`-p- -sC -sV` in one pass) is slower because version
detection and NSE scripts run per-port.

## Commands run

```bash
# Fast full-port sweep to find what's open
nmap -Pn -p- --min-rate=5000 -oA quick 10.0.26.184
```

**Result**

```c
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-10 17:35 EAT
Nmap scan report for WIN-0MTGMLVOBBO.WIN-0MTGMLVOBBO (10.0.26.184)
Host is up (0.23s latency).
Not shown: 65531 filtered tcp ports (no-response)
PORT     STATE SERVICE
135/tcp  open  msrpc
139/tcp  open  netbios-ssn
445/tcp  open  microsoft-ds
3389/tcp open  ms-wbt-server

Nmap done: 1 IP address (1 host up) scanned in 45.98 seconds

```

```bash
# Targeted version/script scan against only the open ports found above
nmap -Pn -sC -sV -p135,139,445,3389 -oA detailed 10.0.26.184
```

**Results:**

```C
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-12-10 17:41 EAT
Nmap scan report for WIN-0MTGMLVOBBO.WIN-0MTGMLVOBBO (10.0.26.184)
Host is up (0.22s latency).

PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
3389/tcp open  ms-wbt-server Microsoft Terminal Services
| rdp-ntlm-info:
|   Target_Name: WIN-0MTGMLVOBBO
|   NetBIOS_Domain_Name: WIN-0MTGMLVOBBO
|   NetBIOS_Computer_Name: WIN-0MTGMLVOBBO
|   DNS_Domain_Name: WIN-0MTGMLVOBBO
|   DNS_Computer_Name: WIN-0MTGMLVOBBO
|   Product_Version: 10.0.20348
|_  System_Time: 2026-12-10T14:41:23+00:00
| ssl-cert: Subject: commonName=WIN-0MTGMLVOBBO
| Not valid before: 2026-08-29T19:25:58
|_Not valid after:  2027-02-28T19:25:58
|_ssl-date: 2026-12-10T14:42:02+00:00; -2s from scanner time.
Service Info: OS: Windows; CPE: cpe:/o:microsoft:windows

Host script results:
| smb2-security-mode:
|   3:1:1:
|_    Message signing enabled but not required
| smb2-time:
|   date: 2026-12-10T14:41:25
|_  start_date: N/A
|_clock-skew: mean: -1s, deviation: 0s, median: -2s

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 63.91 seconds

```

- `smb2-security-mode: Message signing enabled but not required` → opens the door to SMB relay
  attacks later if needed (not used on this box, but worth noting for future reference).
- **Port 1433 (MSSQL) does not appear in either scan** This is expected
  and actually confirms the reasoning in `06-privesc-mssql.md`: the MSSQL instance is bound to
  `127.0.0.1` only and will never be visible externally, no matter how thorough the scan —> it can
  only be found via internal enumeration (`netstat -ano`) once a shell is already obtained.

### Second verification pass —> rustscan, and a different kind of port discrepancy

To double-check the port list independently (and faster), rustscan was also run:

```bash
rustscan -a 10.0.26.184 -- -A
```

**Result:**

```c
Open 10.0.26.184:139
Open 10.0.26.184:135
Open 10.0.26.184:445
Open 10.0.26.184:3389
Open 10.0.26.184:5985
Open 10.0.26.184:49669
```
