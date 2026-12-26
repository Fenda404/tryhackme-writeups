# Towel on the Sunbed — TryHackMe Write-up

**Language / Ngôn ngữ:** **🇬🇧 English** | [🇻🇳 Tiếng Việt](README.vi.md) | [⬅ Back to Index](../../README.md)

---

## Overview

- **Platform:** TryHackMe
- **Target Focus:** Web Application Logic Flaw & Race Condition
- **Key Concepts:** Port Enumeration (`Nmap`), HTTP Inspection (`Burp Suite`), Rate-Limit Behavior (`HTTP 429`), Concurrent Request Batching (Single-Packet Race Condition)

---

## 1. Reconnaissance

Start with an Nmap service and script scan against the target lab IP to discover open ports and services:

```bash
nmap -T4 -sV -sC <TARGET_IP> -oN scanning_result.txt
```

![Nmap scan showing HTTP service on port 3000](assets/01-nmap-scan-port-3000.png)

**Finding:** Port `3000` is running an HTTP web application worth inspecting further.

---

## 2. Web Enumeration

Inspect the web application on `http://<TARGET_IP>:3000` through Burp Suite.

![Login page intercepted in Burp Suite](assets/02-burp-login-page.png)

A login form is presented. Basic SQL injection checks on the login form are properly rejected, so we register a brand-new standard user account to examine authenticated functionality.

![Registering a new user account](assets/03-register-account.png)

After logging in, review the application dashboard:

![Application dashboard overview](assets/04-dashboard-claim-reward.png)

---

## 3. Identifying the Logic Flaw

The dashboard provides a **Claim Reward** button. Clicking it once grants a daily reward and displays a cooldown stating the next claim is available in 1 day.

Inspecting repeated sequential requests in Burp Suite shows the server enforces rate limiting and returns **`HTTP 429 Too Many Requests`**.

![Sequential requests returning HTTP 429 in Burp Suite](assets/05-burp-rate-limit-429.png)

We also examine the **Vault** section, which requires accumulating enough rewards/points to unlock the final objective:

![Inspecting the Vault section](assets/06-vault-access.png)

---

## 4. Testing Concurrent Requests (Race Condition)

Instead of sending requests sequentially one by one, we test whether the reward-claiming endpoint lacks proper database locking / atomic transaction handling by grouping multiple identical requests and dispatching them simultaneously (parallel / single-packet batching in Burp Suite Repeater):

![Sending grouped concurrent requests in Burp Suite](assets/07-race-condition-single-packet-attack.png)

Because the check-and-update window is not synchronized atomically on the server, multiple concurrent requests succeed before the cooldown state is committed, granting enough reward balance to unlock the Vault and retrieve the lab flag.

![Result showing unlocked Vault and lab flag](assets/08-race-condition-result-flag.png)

---

## 5. Defensive Remediation / Key Takeaways

1. **Atomic Database Transactions & Locking:** Enforce row-level locking (`SELECT ... FOR UPDATE`), unique constraints per `(user_id, claim_date)`, or atomic conditional updates (`UPDATE ... WHERE last_claimed < ...`) so parallel requests cannot both pass the cooldown check.
2. **Idempotency Keys & Distributed Locks:** For state-changing financial or reward endpoints, use a server-side mutex/Redis lock per user to serialize critical balance mutations.
3. **Rate Limiting Is Not Concurrency Control:** Standard rate limits (`HTTP 429`) alone do not stop synchronized single-packet race conditions unless the underlying state transition itself is atomic.
