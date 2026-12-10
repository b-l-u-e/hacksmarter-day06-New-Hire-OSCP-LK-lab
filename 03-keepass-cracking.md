# Phase 3 — KeePass Database Extraction & Cracking

## Goal

`Database.kdb` is a legacy KeePass 1.x vault — needs its master password cracked before it can
be opened.

1. `keepass2john` to convert the file into a crackable hash format. This script ships
   with John the Ripper, **but not every packaging includes it**:
   - `snap install john-the-ripper` → sandboxed, does **not** expose `keepass2john` on PATH at all.
     Had to `snap remove` it.
   - `apt install john` → installs base John, but the Ubuntu package **also doesn't ship
     `keepass2john`** (`dpkg -L john | grep -i keepass` returned nothing).
   - `john-the-ripper-jumbo` is not available as an Ubuntu package under that name.
   - **Working fix:** grab the standalone jumbo source and build it:
     ```bash
     git clone https://github.com/openwall/john -b bleeding-jumbo
     cd john/src
     sudo apt install build-essential libssl-dev zlib1g-dev
     ./configure && make -s clean && make -sj$(nproc)
     cd ../run
     ./keepass2john ../../Database.kdb > kdb.hash
     ```

## Hash produced

```
Database.kdb:$keepass$*1*600000*0*...
```

Format confirms: **KeePass 1, AES, 600,000 KDF rounds** — deliberately slow, so brute-forcing
the full rockyou.txt list is expensive per-guess (unlike a fast hash type like NTLM).

## Cracking

```bash
./john kdb.hash --wordlist=/usr/share/wordlists/rockyou.txt
```

**Result:**

```
princess         (Database.kdb)
```

Verified with:

```bash
./john --show kdb.hash
```

## Opening the vault

Despite having John's crack, KeePassXC was also installed as a GUI alternative and used to open
`Database.kdb` with master password `princess`. Inside, found credentials for:

```
fred.green : 7ERRI9Q0YEfvJYF
```
