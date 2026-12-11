# OWASP Top 10 (2021) — what to test and how to verify

For each category: **signals** to look for in the traffic, **how to verify**
non-destructively, and **evidence** to capture. A01 has its own dedicated reference.

---

## A02 — Cryptographic Failures

**Signals**
- Credentials, tokens or PII traveling without TLS, or in the URL/query string.
- Session cookies missing `Secure` / `HttpOnly` / `SameSite`.
- Obsolete TLS (old versions, weak suites), missing HSTS.
- Cacheable sensitive data (permissive `Cache-Control` on responses with PII).

**How to verify**
- Review in Proxy History what travels in the clear and over which channel.
- Inspect cookie attributes in Set-Cookie.
- Check transport headers (HSTS) and the TLS negotiation of the handshake.

**Evidence**: request/response with the exposed data (PII redacted) and the missing
attribute or header.

---

## A03 — Injection (SQLi, NoSQLi, OS, LDAP, XSS)

**Signals**
- Parameters reflected in responses or that alter queries/results.
- Database or parsing errors when sending metacharacters.

**How to verify (non-destructive)**
- Data injection: use **safe detection payloads** (e.g. trigger a controlled error, a
  boolean difference, or a short, bounded delay) instead of payloads that modify or
  extract real data. Confirm with a control test (benign payload) to rule out false
  positives.
- XSS: look for reflection or persistence of input without encoding in HTML/JS/attribute
  context. Demonstrate execution with a harmless proof (e.g. a marker that fires an
  observable event in the DOM), not with real session theft.
- Avoid `OR 1=1` against production tables, deletions, or long time-delays that affect
  the service.

**Evidence**: request with the detection payload and the response that proves the effect.

---

## A04 — Insecure Design / Business Logic

**Signals**
- Flows that assume an order (cart → payment → shipping) without validating it on the
  server.
- Business limits enforced only on the client (quantities, prices, coupons).

**How to verify**
- Reorder or repeat flow steps; skip intermediate steps.
- Manipulate values the client "only displays" (price, quantity, state).
- Test race conditions on sensitive operations (fast, bounded retry).

**Evidence**: sequence of requests that reaches the unintended state.

---

## A05 — Security Misconfiguration

**Signals**
- Missing security headers (CSP, X-Content-Type-Options, etc.).
- Extra HTTP methods enabled (TRACE, PUT, DELETE unexpected): query them with OPTIONS.
- Verbose error messages, stack traces, internal paths, debug panels or endpoints.
- Directory listing, backup or configuration files accessible.
- **CORS** misconfigured (see also broken-access-control.md).

**How to verify**
- Review response headers and the OPTIONS output.
- Request common admin/debug paths (in scope) and observe the status code.

**Evidence**: response with the insecure configuration.

---

## A06 — Vulnerable and Outdated Components

**Signals**
- Versions exposed in headers (`Server`, `X-Powered-By`), JS library paths, banners.

**How to verify**
- Enumerate observed components and versions; correlate them with known advisories (CVE)
  and their exploitability (EPSS). Do not launch the exploit; document the exposure.

**Evidence**: evidence of the version + reference to the applicable advisory.

---

## A07 — Identification and Authentication Failures

**Signals**
- User enumeration (different messages or timings between valid/invalid user).
- Missing rate limiting / lockout on login.
- Predictable session tokens, no rotation after login, no expiration.
- Weak password recovery, bypassable MFA.

**How to verify (non-destructive)**
- Compare login responses with a valid vs. a nonexistent user.
- Verify whether the session is invalidated on logout and whether it rotates after
  authentication.
- Try a **small, bounded** number of attempts to assess rate limiting, without locking
  out real accounts.

**Evidence**: pairs of requests/responses that show the difference.

---

## A08 — Software and Data Integrity Failures

**Signals**
- Deserialization of user-controlled objects.
- Updates, plugins or dependencies loaded without signature/integrity verification.

**How to verify**
- Identify where serialized data enters and whether its origin/integrity is validated.
- Document the lack of verification; avoid deserialization payloads that execute code on
  the target unless the scope explicitly authorizes it.

**Evidence**: entry point and absence of an integrity control.

---

## A09 — Security Logging and Monitoring Failures

Hard to verify from the outside; document observable signals:
- Do sensitive actions return hints that they are logged/alerted?
- Did previous tests trigger any lockout or defensive response (a monitoring signal)?

**Evidence**: observations; recommend validation with the defensive team.

---

## A10 — Server-Side Request Forgery (SSRF)

**Signals**
- Parameters containing URLs, hosts or paths the server consumes (webhooks, importers,
  previewers, image fetching).

**How to verify (non-destructive)**
- Point the parameter at a resource **you control and that is allowed** (a test callback)
  to confirm the server makes the request. Do not point at cloud metadata, internal
  networks or third parties unless explicitly authorized in the scope.

**Evidence**: request with the parameter and the proof that the server originated the
connection to the control resource.
