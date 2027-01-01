# Hack The Box — Meow

![platform](https://img.shields.io/badge/platform-HackTheBox-9FEF00)
![OS](https://img.shields.io/badge/OS-Linux-1793D1)
![difficulty](https://img.shields.io/badge/difficulty-Very%20Easy-2ECC71)

> **Target:** 10.129.143.30 &nbsp; **OS:** Linux (Ubuntu 20.04) &nbsp; **Difficulty:** Very Easy &nbsp; **Attack path:** Telnet exposed → log in as `root` with a blank password → root shell → flag

## Summary

Meow exposes a single service: **Telnet** (Linux telnetd) on port 23. The `root` account has **no password**, so logging in over the cleartext telnet protocol drops us straight into a root shell, from which we read `/root/flag.txt`.

## 1. Reconnaissance

### Nmap

![nmap](images/t1_nmap.png)

| Port | Service | Version |
|------|---------|---------|
| 23/tcp | Telnet | Linux telnetd |

Only telnet is open — a cleartext, unencrypted remote-login protocol. Worth trying default/blank credentials.

## 2. Telnet — passwordless root login

At the `Meow login:` prompt we enter **root** and are not asked for a password. We land in a root shell and read the flag:

![telnet](images/t2_telnet.png)

```
root@Meow:~# id
uid=0(root) gid=0(root) groups=0(root)
root@Meow:~# cat /root/flag.txt
b40abdfe23665f766f9c61ecba8a4c19
```

> The canonical client is `telnet 10.129.143.30`. This minimal Kali had no `telnet` binary (and Python 3.13 removed `telnetlib`), so a tiny raw-socket client that handles telnet IAC negotiation was used — included as [`recon/telnet_login.py`](recon/telnet_login.py). The session output is identical.

## Flag

| Flag | Value |
|------|-------|
| flag | `b40abdfe23665f766f9c61ecba8a4c19` |

## Task answers

| # | Question | Answer |
|---|----------|--------|
| 1 | What does the acronym VM stand for? | Virtual Machine |
| 2 | What tool do we use to interact with the operating system via the command line? | terminal |
| 3 | What service do we identify on port 23/tcp during our scans? | telnet |
| 4 | What username is able to log into the target over telnet with a blank password? | root |

## Remediation

- **Disable Telnet entirely** and use **SSH** (key-based auth) for remote administration.
- **Never allow blank/empty passwords**; enforce a strong password policy and disable direct root login.
- **Do not expose management protocols** to untrusted networks; firewall port 23.

---

*For authorized Hack The Box lab use / educational purposes only.*
