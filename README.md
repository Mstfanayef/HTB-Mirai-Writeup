# Mirai — HackTheBox Write-Up

**Default IoT Credentials & Deleted File Forensics on /dev/sdb**

---

## Machine Information

| Field | Details |
|---|---|
| **Platform** | HackTheBox |
| **OS** | Linux (Raspbian — Raspberry Pi) |
| **Difficulty** | Easy |
| **CVE** | N/A — Default credentials + forensics |
| **Access** | root |

## 1. Enumeration

An Nmap scan against the target revealed two open ports: 22/tcp (SSH) and 80/tcp (HTTP).

```bash
nmap -sV -sC 10.10.10.48
```

Directory fuzzing against the web server uncovered an /admin path returning a 301 redirect.

```bash
gobuster dir -u http://10.10.10.48 -w /usr/share/wordlists/dirb/common.txt
```

Opening /admin revealed a Raspberry Pi dashboard, confirming the machine's base image. A quick search for Raspberry Pi default credentials returned pi / raspberry.

## 2. The Vulnerability

The device was left running with unchanged default IoT credentials, exposing SSH access directly to an unauthorized user.

## 3. Exploitation

Tested the default credentials against the open SSH service.

```bash
ssh pi@10.10.10.48
Password: raspberry
```

The login succeeded, granting a shell as the standard pi user.

## 4. Privilege Escalation

Checked whether the pi user had passwordless sudo rights.

```bash
sudo su
```

The command succeeded immediately, granting a root shell.

A digital forensics twist followed: root.txt did not exist normally — it had been deleted, requiring recovery. Since logical deletion does not erase data from the physical disk, the raw block device was read directly and searched for flag-like strings.

```bash
cat /dev/sdb
strings /dev/sdb | grep -i flag
```

This recovered the contents of root.txt, which was still physically present on disk despite being logically deleted from the filesystem.

## 5. Flags

| Flag | Path | Value |
|---|---|---|
| User Flag | `/home/pi/user.txt` | `(captured)` |
| Root Flag | `/root/root.txt (recovered from /dev/sdb)` | `(recovered)` |

## 6. Lessons Learned

- Relying on default credentials on IoT/Raspberry Pi devices is a serious entry point if they are never changed.
- Always change default usernames and passwords immediately on first use of any device or service.
- Logical deletion of a file does not protect it — data remains physically present on disk until overwritten.
- Tools like strings and grep against a raw block device (e.g. /dev/sdb) can be highly effective for recovering deleted data.
- Directory fuzzing is essential for discovering admin panels not linked from the main page.

---

*Write-up by [Mostafa Nayef](https://github.com/Mstfanayef)*
