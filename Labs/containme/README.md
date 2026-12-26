# ContainMe — TryHackMe Lab Study Notes

**Language / Ngôn ngữ:** **🇬🇧 English** | [🇻🇳 Tiếng Việt](README.vi.md) | [⬅ Back to Index](../../README.md)

---

## Overview

- **Platform:** TryHackMe
- **Focus Areas:** Network Discovery, Web Directory Auditing, Input Validation Flaws, Linux File Permission Review, Internal Network Segmentation, Database Access Hardening
- **Goal:** Document the multi-host security findings observed in this authorized TryHackMe lab and the defensive lessons learned.

---

## 1. Initial Discovery & Web Enumeration

We begin with a port scan and web directory enumeration against the lab target:

```bash
nmap -sS <TARGET_IP> -oN scanning_result.txt
feroxbuster -u 'http://<TARGET_IP>' -w ~/tools/wordlists/common.txt
```

![Initial port scan results](assets/01-nmap-scan.png)

![Web directory discovery results](assets/02-feroxbuster-enum.png)

Reviewing the discovered PHP endpoints (`info.php` and `index.php`) reveals an internal virtual host name (`host1.lxd`), which is mapped locally in `/etc/hosts` for lab testing:

![PHP environment info endpoint](assets/03-info-php.png)

![Main web index endpoint](assets/04-index-php.png)

---

## 2. Input Validation Flaw on `index.php`

Testing the `path` query parameter (`http://host1.lxd/index.php?path=/home`) shows that user-supplied values are passed into system directory listing logic without proper sanitization, exposing local home directory contents (including user `mike` and custom files).

![Testing the path parameter on /home](assets/05-lfi-command-exec-home.png)

![Reviewing directory entries under mike](assets/06-enum-mike-dir.png)

Because the `path` parameter lacks strict allowlist validation, unsafe server-side execution is possible in the lab environment (specific interactive test inputs are omitted for safe public documentation).

![URL-encoded input verification](assets/07-php-reverse-shell-url-encoded.png)

![Lab web-service context confirmation](assets/08-www-data-shell.png)

---

## 3. Host Permission Audit (Host 1)

Inspecting files inside the web user context and auditing system permissions highlights an unexpected custom privileged binary (`/usr/share/man/zh_TW/crypt`) alongside `1cryptupx`:

![Inspecting custom executable behavior](assets/09-cryptshell-binary.png)

Running a standard Linux configuration audit checklist identifies the unusual privileged binary location:

![Linux host configuration audit](assets/10-linpeas-execution.png)

![Identifying non-standard privileged binary](assets/11-suid-crypt-binary.png)

Reviewing how the binary handles user arguments confirms a missing permission boundary, allowing access to administrative context on Host 1:

![Testing binary argument handling](assets/12-crypt-binary-test.png)

![Confirming administrative context on Host 1](assets/13-root-privesc-host1.png)

---

## 4. Internal Network Segmentation & Secondary Host Review

On Host 1, a private SSH key belonging to `mike` is found in the filesystem, along with an active secondary internal container/host (`172.16.20.6` / internal subnet):

![Private SSH key exposure](assets/14-mike-id-rsa-key.png)

![Internal subnet discovery](assets/15-internal-network-discovery.png)

Using the discovered key verifies lateral access to the secondary internal host as `mike`:

![SSH access to internal Host 2](assets/16-ssh-lateral-movement-host2.png)

---

## 5. Database Configuration Audit & Final Lab Objective (Host 2)

Checking running services (`ps aux`) on Host 2 shows a local MySQL database instance:

![Process list showing MySQL service](assets/17-host2-ps-aux-mysql.png)

Testing database connectivity shows password authentication is enabled, and weak/default credentials for user `mike` grant access to the `accounts` database and its `users` table:

![Initial MySQL access check](assets/18-mysql-no-password-error.png)

![Database listing after authentication](assets/19-mysql-login-databases.png)

![Inspecting tables inside accounts database](assets/20-mysql-users-table.png)

![Reviewing stored account records](assets/21-mysql-users-dump.png)

The exposed account credentials allow administrative verification on Host 2, where the final archived lab file (`mike.zip`) is inspected to complete the room:

![Administrative verification on Host 2](assets/22-pty-shell-host2-root.png)

![Reviewing /root directory on Host 2](assets/23-host2-root-directory.png)

![Locating final archive file](assets/24-mike-zip-found.png)

![Extracting archive and confirming completion](assets/25-unzip-capture-flag.png)

---

## 6. Remediation & Defensive Takeaways

1. **Remove Debug Endpoints:** Never expose `phpinfo()` / `info.php` in production—it leaks server paths, configuration, and virtual hosts.
2. **Strict Allowlist Validation:** Avoid passing user-controlled query parameters (`?path=`) to OS commands; use safe language filesystem APIs with canonical path checks.
3. **Audit Privileged Binaries:** Continuously monitor non-standard SUID binaries (`find / -perm -4000`) and enforce least privilege.
4. **Protect SSH Keys & Rotate Credentials:** Encrypt SSH private keys with strong passphrases, enforce strict network segmentation between containers, and never store plaintext passwords or reuse weak database credentials.
