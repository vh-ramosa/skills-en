# A01:2021 — Broken Access Control (detailed methodology)

Category #1 of the 2021 Top 10. Access control decides whether an authenticated user may
do what they are asking. It fails when that decision is missing, is made on the client,
or is bypassable. **Every authorization check must happen on the server, per request,
denying by default.**

## Prerequisite: two (or more) session contexts

Most tests compare what the app does under **different identities**. Prepare:

- **User A** (low privilege / normal customer).
- **User B** (another user at the same level, for horizontal access).
- **Admin / elevated role** (for vertical access).
- **No session** (anonymous).

In Burp, keep each context's tokens/cookies identified so you can substitute them within a
single request.

---

## 1. IDOR — Insecure Direct Object References

The app exposes an object identifier (numeric id, UUID, slug, file name) and authorizes
by "holding the id" instead of by "being the owner".

**Procedure**
1. Capture a request from A that accesses one of A's objects: `GET /api/orders/1001`.
2. Replay the **same** request, changing only the identifier to one of B's (`1002`),
   keeping A's session.
3. If A obtains B's object → read IDOR.
4. Repeat for write operations (PUT/PATCH/DELETE) **only if the scope allows it and
   minimally**; often it is enough that the server returns 200 / logs the attempt to
   demonstrate the missing control — avoid modifying B's real data.

**Variants to test**
- IDs in path, query, body (JSON/form), headers and cookies.
- "Unguessable" UUID/slug: if leaked in other responses, they are still IDOR.
- Encoded IDs (base64, hash) — decode, change, re-encode.
- Arrays/batches: `ids=[1001,1002]` mixing own and others'.

---

## 2. Horizontal privilege escalation

Accessing resources or actions of **another user of the same role**.

**Procedure**
- Take an action by A over A's account/profile and substitute the identifier or session
  token with B's to see whether A acts as B.
- Review parameters that set identity: `user_id`, `account`, `customer`, `email`, headers
  such as `X-User-Id`.

---

## 3. Vertical privilege escalation

A low-privilege user reaches higher-role (admin) functions.

**Procedure**
- **Forced browsing to privileged functions**: with A's session, request observed or
  inferred admin endpoints (`/admin`, `/api/admin/users`, `/settings/roles`). If they
  respond without checking the role → escalation.
- **Missing function-level access control**: the UI hides the admin button but the API
  does not validate the role. Take the privileged request (captured with the admin
  account) and replay it with A's session.
- **Role manipulation in the request**: fields such as `role=user`→`role=admin`,
  `isAdmin=false`→`true`, flags in JSON, cookies or hidden fields.

---

## 4. Metadata and token manipulation

Access control that trusts client-manipulable data.

- **JWT**: review `alg` (attempt `none`, RS256→HS256 confusion), unverified signature,
  authorization claims (`role`, `scope`, `admin`) that are modifiable, ignored
  expiration, manipulable `kid`/`jku`. Verify whether the server **re-validates** the
  signature and claims on every request.
- **Cookies and hidden fields**: change values that determine permissions.
- **State parameters**: `?debug=true`, `?preview=`, `?impersonate=` that relax controls.

---

## 5. Access-control bypass

- **HTTP method**: if `GET /admin` is blocked, try `POST`, `HEAD`, or verbs like
  `PUT`/`PATCH`/`DELETE`; or override headers (`X-HTTP-Method-Override`).
- **Path differences**: uppercase, `/`/double slash, `%2e`, `.json`, path traversal
  (`..`), equivalent paths that bypass string-based rules.
- **Trust headers**: `X-Forwarded-For`, `X-Original-URL`, `X-Rewrite-URL`, `Referer` used
  to decide access.
- **Flow order/state**: skip the step that enforces the check (go straight to the
  post-authorization resource).

---

## 6. CORS and cross-origin access

Although it is also misconfiguration (A05), it impacts access control:
- `Access-Control-Allow-Origin` reflecting any origin + `Allow-Credentials: true`.
- `null` or wildcards accepted.

**Verify** by sending a controlled `Origin` and observing whether the response reflects it
with credentials allowed.

---

## 7. Static-resource access / forced browsing

- Other users' files at predictable paths (`/uploads/<id>/doc.pdf`).
- Backups, exports, logs (`.bak`, `/export`, `/report?id=`).
- API endpoints not referenced in the UI but present (OpenAPI documentation, frontend JS
  that reveals paths).

---

## A01 verification checklist

- [ ] Every authenticated request re-tested with a different identity (horizontal).
- [ ] Admin endpoints/functions tested with a low role and anonymous (vertical).
- [ ] All object identifiers tested with values of another owner (IDOR).
- [ ] Tokens/JWT: signature and claims re-validated by the server.
- [ ] Role/permission fields manipulated in path, body, headers and cookies.
- [ ] Bypass via method, path and trust headers.
- [ ] CORS with a controlled origin.
- [ ] Static resources and hidden endpoints via forced browsing.
- [ ] Each finding reproduced and free of false positives (e.g. a 200 that is an "access
      denied" page).

## Remediation principle (for the report)

Recommend centralized server-side access control, deny-by-default, per-resource ownership
verification (not just authentication), and non-guessable identifiers as defense in depth
— never as the sole control.
