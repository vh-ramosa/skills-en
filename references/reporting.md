# Finding template (for export to SysReptor)

Every finding must be **reproducible** and **self-contained**. A reviewer should be able
to re-run the steps and reach the same result. Redact PII in all evidence.

## Fields

- **Title**: clear and specific. E.g.: "Read IDOR in `/api/orders/{id}` allows viewing
  other users' orders".
- **OWASP category**: e.g. `A01:2021 Broken Access Control`.
- **Severity / CVSS**: v3.1 vector + score. Justify the vector (AV, AC, PR, UI, S, C, I,
  A). Add **EPSS** when it applies to a known CVE.
- **Affected asset**: host, endpoint, parameter.
- **Description**: which control fails and why, in plain language.
- **Preconditions**: role/state required (e.g. "low-privilege authenticated user").
- **Reproduction steps**: numbered, with the exact HTTP request(s) (method, path,
  relevant headers, body) and what was changed relative to the legitimate traffic.
- **Evidence**: minimal request/response fragment that proves the impact (without dumping
  full personal data).
- **Impact**: what an attacker can achieve (reading/altering others' data, escalation to
  admin, etc.).
- **Remediation**: a concrete, verifiable control.
- **References**: OWASP WSTG, cheat sheets, CVE/advisory if applicable.

## Fillable skeleton

```
Title:
OWASP category:
Severity (CVSS v3.1):  [score] — [vector]
EPSS (if applicable):
Affected asset:        [host] [endpoint] [parameter]

Description:
Preconditions:

Reproduction steps:
  1.
  2.
  3.

Test request:
  [method] [path]
  [relevant headers]
  [body]
  → Change relative to legitimate traffic: [which variable was modified]

Evidence (response, PII redacted):
  [minimal fragment]

Impact:
Remediation:
References:
```

## Note for the agent

- A finding without reproducible steps or without evidence is marked **"to be
  confirmed"**, not confirmed.
- Group repeated findings of the same pattern (e.g. several endpoints with the same IDOR)
  into a single one with the list of instances, to avoid inflating the report.
- Record the tests that **did not** find a problem (coverage); useful for the scope and
  for the defensive team.
