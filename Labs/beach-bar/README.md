# Beach Bar — TryHackMe Lab Study Notes

**Language / Ngôn ngữ:** **🇬🇧 English** | [🇻🇳 Tiếng Việt](README.vi.md) | [⬅ Back to Index](../../README.md)

---

## Overview

- **Platform:** TryHackMe
- **Focus Areas:** Service Discovery, Client-Side Source Review, Unsafe YAML Deserialization (`PyYAML`), Process List Exposure
- **Goal:** Document the security misconfigurations observed in this authorized training lab and the defensive controls required to prevent them.

---

## 1. Service Enumeration

We begin by identifying exposed network services on the lab target:

```bash
nmap -T4 -sV -sC <TARGET_IP> -oN scanning_result.txt
```

![Service discovery results](assets/01-nmap-scan.png)

**Observation:** Ports `22` (SSH) and `80` (HTTP) are open.

Querying the HTTP endpoint with `curl` shows a redirect to an authentication page:

```bash
curl -i http://<TARGET_IP>
```

![HTTP redirect to login page](assets/02-curl-redirect-login.png)

---

## 2. Client-Side Inspection & Weak Credentials

Inspecting the login flow in Burp Suite and viewing the page HTML source reveals hardcoded/exposed test credentials left in client-accessible markup.

![Burp Suite HTTP inspection](assets/03-burp-intercept.png)

![Client-side HTML inspection](assets/04-html-source-credentials.png)

Authenticating with the discovered account grants access to the internal web dashboard:

![Authenticated dashboard view](assets/05-logged-in-dashboard.png)

---

## 3. Unsafe YAML Deserialization Assessment

Reviewing the application's features uncovers an **Import** endpoint that parses user-supplied YAML input on the server side.

![YAML import functionality](assets/06-yaml-import-feature.png)

**Root Cause:** When a Python application parses untrusted YAML with an unsafe loader (`yaml.load` without `SafeLoader`), custom object tags can instantiate arbitrary Python callables during deserialization. In this lab environment, verifying this unsafe deserialization behavior confirms server-side command execution risk (payload details intentionally omitted for responsible public documentation).

![Verification of unsafe YAML parsing](assets/07-pyyaml-rce-payload.png)

![Lab verification shell confirmation](assets/08-reverse-shell.png)

---

## 4. Host Configuration Review (Credential Exposure in Process List)

During post-verification host review (`ps aux`), a privileged background process is observed exposing sensitive credential material directly in its command-line arguments.

![Process list revealing exposed credentials](assets/09-root-process-password-leak.png)

Because Linux process command-line arguments (`/proc/<pid>/cmdline`) are readable by other local users by default, passing secrets on the command line enables trivial local privilege escalation via standard account switching (`su`).

![Privilege boundary verification](assets/10-root-privesc-su.png)

---

## 5. Remediation & Defensive Takeaways

1. **Never Expose Credentials in Client Code:** Remove default/test credentials from HTML comments, JavaScript bundles, and public templates before deployment.
2. **Use Safe YAML Parsing:** Always use `yaml.safe_load()` (or `yaml.load(data, Loader=yaml.SafeLoader)`) and strictly validate schemas on untrusted user uploads.
3. **Never Pass Secrets via CLI Arguments:** Provide passwords and tokens via environment files with restricted permissions (`0600`), stdin, or dedicated secret managers—and consider mounting `/proc` with `hidepid=2` on multi-user Linux hosts.
