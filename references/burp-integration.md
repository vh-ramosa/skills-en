# Burp integration (Montoya API)

This reference connects the methodology to concrete actions of the **Montoya API**
(`burp.api.montoya.MontoyaApi`), so the agent **invokes functions** instead of merely
reasoning over the traffic. Recommended pattern: the extension exposes a bounded set of
*tools* (function calling) to the model; each tool validates scope, method and rate
**before** touching the network. The guardrails live in the extension, not in the prompt.

## Key Montoya objects

- `api.scope()` — `isInScope(String url)`: scope filter.
- `api.proxy().history()` — `List<ProxyHttpRequestResponse>`: observed traffic.
- `api.siteMap().requestResponses(...)` — site map.
- `api.http().sendRequest(HttpRequest)` — sends a request and returns `HttpRequestResponse`.
- `api.repeater().sendToRepeater(HttpRequest, name)` — sends to Repeater (human review).
- `api.intruder().sendToIntruder(HttpRequest)` — sends to Intruder.
- `api.organizer().sendToOrganizer(HttpRequestResponse)` — stores evidence.
- `api.logging()` — log/errors.
- Immutable request construction/editing with `HttpRequest`:
  `HttpRequest.httpRequestFromUrl(url)`, `.withMethod(..)`, `.withPath(..)`,
  `.withAddedHeader(..)` / `.withUpdatedHeader(..)` / `.withRemovedHeader(..)`,
  `.withBody(..)`, `.withParameter(HttpParameter.urlParameter(..))`.

## Tool interface the extension exposes

Define these functions for the model. Each returns structured data and applies its own
controls. Suggested contract (name → what it does / what it validates):

| Tool | Montoya action | Enforced validation |
|------|----------------|---------------------|
| `get_scope()` | reads the scope config | — |
| `is_in_scope(url)` | `api.scope().isInScope(url)` | — |
| `list_proxy_history(host?, path?, method?, limit)` | filters `proxy().history()` | trims to scope; returns summaries, not huge bodies |
| `get_site_map(prefix)` | `siteMap().requestResponses(prefix)` | trims to scope |
| `get_exchange(id)` | retrieves full req/resp of an item | redacts PII in the return |
| `send_request(spec)` | `http().sendRequest(req)` | **1)** `isInScope`; **2)** if the method mutates state → requires `confirm_token` from the operator; **3)** rate limit |
| `send_to_repeater(spec, name)` | `repeater().sendToRepeater` | only queues for human review; no network |
| `send_to_intruder(spec, positions, max_requests)` | `intruder().sendToIntruder` | request cap; scope |
| `swap_identity(spec, context)` | rebuilds `spec` with another context's cookies/JWT | contexts (A/B/admin/anon) are registered once at the start |
| `save_evidence(exchange, note)` | `organizer().sendToOrganizer` | redacts PII |
| `record_finding(finding)` | persists a finding (reporting.md format) | — |

### Request `spec` (JSON the model produces)

```json
{
  "base_from": "<id of a proxy-history exchange, optional>",
  "method": "GET",
  "url": "https://target/api/orders/1002",
  "headers": {"Authorization": "..."},
  "body": null,
  "identity": "A"
}
```

The extension takes `base_from` (if provided) as a template, applies the changes and,
using `identity`, injects the credentials of the corresponding context. This way the
model never handles the tokens in the clear: it only names the context.

## Guardrails the extension must enforce (not the prompt)

1. **Scope**: `send_request`/`send_to_intruder` abort if the URL is not in scope.
2. **State change**: if the method is POST/PUT/PATCH/DELETE (or a GET flagged as
   mutating), `send_request` requires a `confirm_token` that only the operator generates
   in the extension UI. Without it, the request does not go out.
3. **Rate limit / cap**: a global requests-per-minute counter and `max_requests` in
   Intruder; when exceeded, the tool rejects and warns.
4. **PII redaction**: `get_exchange`/`save_evidence` trim and mask personal data before
   returning it to the model.
5. **No persistence**: there is no tool to upload files, create users or run commands on
   the target.

## Phase → tools mapping

- **Passive recon / Mapping** → `list_proxy_history`, `get_site_map`, `get_exchange`.
  The agent classifies endpoints and flags those carrying identifiers or operating by
  role.
- **Access model** → register contexts A/B/admin/anon (once). From here `swap_identity`
  enables all the comparative A01 tests.
- **A01 tests (Broken Access Control)**:
  - IDOR → `get_exchange` of A, then `send_request` with B's id and `identity: "A"`.
  - Horizontal → `swap_identity` between A and B.
  - Vertical / forced browsing → `send_request` to admin endpoints with `identity: "A"`
    and `identity: "anon"`.
  - JWT/metadata → the model proposes the `spec` with the altered claim; the signature is
    re-evaluated by the server (which is exactly what is being tested).
- **A02–A10 tests** → the same tools; for Intruder (bounded fuzzing) use
  `send_to_intruder` with a low `max_requests`. Ambiguous candidate findings →
  `send_to_repeater` so a human confirms.
- **Reporting** → `save_evidence` + `record_finding` for each verified finding.

## Suggested control loop

```
1. The operator defines scope, contexts and confirms authorization.
2. plan = model.analyze(list_proxy_history + get_site_map)
3. for each test in the plan:
     a. spec = model.propose_test()
     b. if spec mutates state → request confirm_token from the operator
     c. resp = send_request(spec)          # scope + rate limit enforced
     d. verdict = model.evaluate(resp)      # false positive? reproducible?
     e. if confirmed → save_evidence + record_finding
4. export findings to SysReptor (via MCP).
```

The model decides **what** to test and **how to interpret** the response; the extension
decides **whether the request may leave**. That separation is what lets the agent run
semi-autonomously without losing control.
