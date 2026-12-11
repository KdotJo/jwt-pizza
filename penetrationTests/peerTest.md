# JWT Pizza — Penetration Test Report

**Peer 1:** Kalo
**Peer 2:** Benjamin Anderson

> Authorized CS 329 exercise. All attacks were run only against the attacker's own
> deployment or against a consenting assigned peer's deployment on an agreed date.

Severity scale: **0** Unsuccessful · **1** Low · **2** Config / non-critical data ·
**3** High (admin escalation, major perf, significant data) · **4** Critical (app down / unusable).

---

## 1. Self Attacks

### Peer 1 (me) — 5 attack records

#### Attack 1 — JWT admin forgery / privilege escalation
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** OWASP A02:2021 Cryptographic Failures (with A07 Identification & Authentication Failures)
- **Severity:** 0 — Unsuccessful
- **Description of result:** Signed a forged admin JWT (`HS256`) using the service's static signing secret and sent it to admin-only `GET /api/user?...` and to `GET /api/user/me`. Both returned `401 {"message":"unauthorized"}`. `setAuthUser` gates every request on `DB.isLoggedIn(token)`, which checks the token's **signature** against the `auth` session table before `jwt.verify` runs. A forged token's signature is never stored there, so it is rejected — the DB session check mitigates pure token forgery. Residual weaknesses were still noted: the signing secret is short/static and hardcoded in `config.js` (gitignored, **not** committed to the repo); the verify call did not pin the algorithm; and issued tokens had no expiry.
- **Images:** ![self-1](images/self-1.png) — terminal transcript of the PoC run
- **Corrections made:** Defense-in-depth even though the attack failed — pinned `algorithms: ['HS256']` on `jwt.verify`, added `expiresIn: '7d'` on `jwt.sign`, and moved `jwtSecret` to `process.env.JWT_SECRET` with a dev-only fallback and a note to rotate the deployed secret to a long random value.

#### Attack 2 — Order price manipulation (business logic)
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** OWASP A04:2021 Insecure Design (broken business-logic / server-side price trust)
- **Severity:** 3 — High (data & financial integrity)
- **Description of result:** As an ordinary diner, sent `POST /api/order` with a legitimate menu item (`menuId 5`, "Charred Leopard", menu price `0.0099`) but a client-supplied `price` of `0.00001`. The server accepted it, created order **#5725** with the attacker-chosen price, and the pizza factory fulfilled the order (returned a JWT). The service never validated the submitted price against the menu, so any diner could buy any item for an arbitrary amount; stored order totals and the sales metrics were computed from attacker-controlled input.
- **Images:** ![self-2](images/self-2.png) — terminal transcript of the PoC run
- **Corrections made:** `addDinerOrder` now looks up each line item's price (and title) from the `menu` table by `menuId` and **ignores any client-supplied price**; an unknown `menuId` returns `400` before any factory call. The returned order carries the server-side price so the factory request and metrics use the real amount. Verified by the unit test suite (82 route tests passing). Live re-verification is pending redeploy of the service.

#### Attack 3 — Stack-trace / internal path disclosure
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** OWASP A05:2021 Security Misconfiguration (CWE-209 Information Exposure Through Error Message)
- **Severity:** 2 — Config / non-critical data
- **Description of result:** Two requests — a `403` (diner hitting admin-only `GET /api/user`) and a malformed-JSON `POST /api/auth` — each returned a full Node.js stack trace in the JSON body, including absolute server paths such as `/usr/src/app/routes/userRouter.js:96` and `/usr/src/app/node_modules/body-parser/lib/types/json.js`. This discloses the framework, file layout, dependency versions, and container path, aiding further attacks. The global error handler returned `err.stack` to clients unconditionally.
- **Images:** ![self-3](images/self-3.png) — terminal transcript of the PoC run
- **Corrections made:** The error handler now returns only `{ message }` to clients; `stack` is included only when `NODE_ENV !== 'production'`.

#### Attack 4 — CORS reflected origin with credentials
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** OWASP A05:2021 Security Misconfiguration
- **Severity:** 2 — Config / non-critical data
- **Description of result:** A request carrying `Origin: https://evil.example.com` came back with `Access-Control-Allow-Origin: https://evil.example.com` **and** `Access-Control-Allow-Credentials: true`. The server reflected any origin while allowing credentials, so an arbitrary attacker-controlled website could make credentialed cross-origin calls to the API against a logged-in victim.
- **Images:** ![self-4](images/self-4.png) — terminal transcript of the PoC run
- **Corrections made:** Origin is now reflected only when it is on an allowlist (`CORS_ORIGINS` env var, default = the production frontend origin), and `Allow-Credentials` is sent only for allowed origins. Added `Vary: Origin` and a `204` short-circuit for preflight `OPTIONS`.

#### Attack 5 — Login brute force / no rate limiting
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** OWASP A07:2021 Identification & Authentication Failures
- **Severity:** 1 — Low
- **Description of result:** Sent 12 rapid `PUT /api/auth` login attempts with wrong passwords for `a@jwt.com`; all 12 returned `404` with no throttling, lockout, delay, or CAPTCHA. Nothing limits credential guessing or password spraying. (Noted as a positive: the login returns an identical `404 unknown user` for both a bad email and a bad password, so there is **no** user-enumeration oracle.)
- **Images:** ![self-5](images/self-5.png) — terminal transcript of the PoC run
- **Corrections made:** Added an in-memory rate limiter (20 requests / 15 min per IP → `429` with `Retry-After`) on both register and login. Noted that production should use a shared store (e.g. Redis) and `app.set('trust proxy', ...)` so `req.ip` reflects the real client behind the ALB.

**Additional findings (not counted as separate records):**
- `/api/docs` disclosed a real RDS hostname (`<REDACTED RDS host>`) (A05). Fixed: removed `db` from the docs config output.
- `npm audit`: `proxy-addr` (critical), `qs` (moderate DoS) vulnerable (A06 Vulnerable & Outdated Components). Recommended `npm audit fix`.

### Peer 2 (peer) — 5 attack records
_To be completed by Peer 2 on their own deployment._

#### Attack 1
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 2
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 3
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 4
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 5
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

---

## 2. Peer Attacks

> Fill these in during the live peer session, only after both peers confirm the date
> and consent. Attack only the agreed target.

### Peer 1 attacks on Peer 2
_Target: https://pizza-service.benjaminanderson.me (Kalo attacking Benjamin's deployment; fixes are Benjamin's to make on his fork.)_

#### Attack 1 — JWT admin forgery / privilege escalation
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** OWASP A02:2021 Cryptographic Failures (with A07)
- **Severity:** 0 — Unsuccessful
- **Description of result:** Forged an admin `HS256` JWT with the default service secret and sent it to admin-only `GET /api/user`. Returned `401 unauthorized`. Same as our own deployment, the `DB.isLoggedIn` session-table check rejects any token whose signature was never issued, so forgery alone does not grant access.
- **Images:** ![peer-1](images/peer-1.png) — terminal transcript of the PoC run
- **Corrections made:** None needed (attack failed). Recommended to Benjamin anyway: pin `algorithms:['HS256']`, add token expiry, move the secret to env and rotate it.

#### Attack 2 — Order price manipulation (business logic)
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** OWASP A04:2021 Insecure Design
- **Severity:** 3 — High (data & financial integrity)
- **Description of result:** As an ordinary diner, sent `POST /api/order` for menu item 5 ("Charred Leopard", menu price `0.0099`) with a client-supplied `price` of `0.00001`. Server accepted it and created order **#1777** at the forged price; the factory fulfilled it. Benjamin's service trusts the client's price, so any diner can buy any item for an arbitrary amount.
- **Images:** ![peer-2](images/peer-2.png) — terminal transcript of the PoC run
- **Corrections made:** Benjamin to fix — look up price server-side from the `menu` table by `menuId` and ignore the client price (same fix applied to Peer 1's fork).

#### Attack 3 — Stack-trace / internal path disclosure
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** OWASP A05:2021 Security Misconfiguration (CWE-209)
- **Severity:** 2 — Config / non-critical data
- **Description of result:** A malformed-JSON `POST /api/auth` returned a full Node.js stack trace (`SyntaxError ... at /usr/src/app/...`) in the response body, disclosing framework, file layout, and container paths.
- **Images:** ![peer-3](images/peer-3.png) — terminal transcript of the PoC run
- **Corrections made:** Benjamin to fix — return only `message` to clients; include `stack` only when `NODE_ENV !== 'production'`.

#### Attack 4 — CORS reflected origin with credentials
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** OWASP A05:2021 Security Misconfiguration
- **Severity:** 2 — Config / non-critical data
- **Description of result:** A request with `Origin: https://evil.example.com` returned `Access-Control-Allow-Origin: https://evil.example.com` together with `Access-Control-Allow-Credentials: true`, so any site can make credentialed cross-origin calls against a logged-in victim.
- **Images:** ![peer-4](images/peer-4.png) — terminal transcript of the PoC run
- **Corrections made:** Benjamin to fix — reflect only allowlisted origins; send credentials only for those.

#### Attack 5 — Login brute force / no rate limiting
- **Date:** 2026-12-08
- **Target (website):** https://pizza-service.benjaminanderson.me
- **Classification:** OWASP A07:2021 Identification & Authentication Failures
- **Severity:** 1 — Low
- **Description of result:** 12 rapid wrong-password `PUT /api/auth` attempts all returned `404` with no throttling, lockout, or delay — unlimited credential guessing. (No user-enumeration oracle: same `404` for bad email and bad password.)
- **Images:** ![peer-5](images/peer-5.png) — terminal transcript of the PoC run
- **Corrections made:** Benjamin to fix — add a rate limiter (e.g. 20 req / 15 min per IP → 429) on register + login.

**Additional finding:** `/api/docs` disclosed Benjamin's RDS cluster host (`<REDACTED RDS host>`) (A05). Recommend removing `db` from the docs output.

### Peer 2 attacks on Peer 1
_Target: https://pizza-service.kalokjo.click_

#### Attack 1
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 2
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 3
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 4
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

#### Attack 5
- **Date:** _&lt;TBD&gt;_
- **Target (website):** https://pizza-service.kalokjo.click
- **Classification:** _&lt;OWASP category&gt;_
- **Severity:** _&lt;0–4&gt;_
- **Description of result:** _&lt;placeholder&gt;_
- **Images:** _&lt;placeholder&gt;_
- **Corrections made:** _&lt;placeholder&gt;_

---

## 3. Combined Summary of Learnings

- **Defense-in-depth works.** The single most dangerous-looking issue — a weak, static JWT
  signing secret — did **not** yield account takeover, because every request is independently
  gated on a server-side session table (`DB.isLoggedIn`). A forged token with a valid signature
  still has to exist in that table. One weak layer was covered by a second, independent check.
- **The real breach was business logic, not crypto.** Trusting a client-supplied `price` let a
  diner buy anything for a fraction of a cent (Severity 3). Input validation has to include
  *authority* over values, not just type/format: prices, roles, and ownership must be resolved
  server-side from trusted data, never accepted from the request.
- **Misconfiguration is cheap to exploit and cheap to fix.** Stack-trace leakage, reflected-CORS
  with credentials, an exposed RDS hostname, and missing rate limiting were all low-effort finds.
  They were fixed with small, local changes (conditional error bodies, an origin allowlist, a
  trimmed docs response, a rate limiter) and should be part of a baseline hardening checklist.
- **Keep dependencies patched.** `npm audit` flagged a critical (`proxy-addr`) and a moderate
  (`qs`) advisory — free wins via `npm audit fix`.
- **Things already done right (keep them):** parameterized SQL everywhere, LIKE-wildcard escaping,
  numeric coercion of pagination params, consistent auth error messages (no user enumeration),
  object-level authorization checks (`user.id === x || isRole(Admin)`), and aggressive secret
  masking in the Grafana/Loki logger.

**Hardening changes made to Peer 1's fork (`jwt-pizza-service`):**

| File | Change | Addresses |
|------|--------|-----------|
| `src/database/database.js` | Server-side price lookup from `menu`; ignore client price; 400 on unknown item | Attack 2 |
| `src/service.js` | Error handler hides `stack` in prod | Attack 3 |
| `src/service.js` | CORS origin allowlist; credentials only for allowed origins | Attack 4 |
| `src/service.js` | Removed `db` host from `/api/docs` | Additional (docs leak) |
| `src/routes/authRouter.js` | In-memory rate limiter on register + login | Attack 5 |
| `src/routes/authRouter.js` | Pin `HS256` on verify; `expiresIn` on sign | Attack 1 (defense-in-depth) |
| `src/config.js` | Secrets read from env with dev fallback | Attack 1 (secret hygiene) |
| `src/routes/orderRouter.test.js` | Updated expectation to 400 for unknown menu item | Test alignment |

_Still recommended (not yet applied): rotate the deployed `JWT_SECRET` to a long random value;
run `npm audit fix`; move rate limiting to a shared store with `trust proxy`._

---

## 4. Reminder

- [ ] **Apply the star rating in the Pizza Factory** for this penetration-test deliverable.
