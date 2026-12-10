# AuthenKit system design reference

A walkthrough of every component and how they interact, written as interview preparation material. Every flow below is taken from the code, not from the plan. Items marked **planned** are in `docs/INSTRUCTIONS.md` but not built yet.

Diagrams use Mermaid, which GitHub renders.

---

## 1. One-paragraph summary

AuthenKit is a multi-tenant identity provider. Relying parties (for example a website called "Website A") send users to AuthenKit to sign in with OAuth 2.0 authorization code flow plus PKCE, and receive ES256-signed ID and access tokens. Users have passwords hashed with Argon2id, login attempts are throttled in Redis, and third-party apps need the user's consent. Downstream APIs will verify access tokens offline using a public JWKS, through a gateway (`gate-core`, planned) and a resource service (`gate-resources`, planned).

---

## 2. Components

| Component | Status | Responsibility |
|---|---|---|
| **Browser** | external | Carries `__Host-session` and `__Host-csrf` cookies; follows redirects. |
| **Website A (`apps/demo-app`)** | built | Public OIDC client. Generates state, nonce and PKCE verifier; exchanges the code server to server; verifies the ID token. |
| **gate-identity** | built | Login, registration, sessions, consent, OAuth 2.0 and OIDC endpoints, signing keys, login throttle, audit. The core of the product. |
| **gate-core** | partial | Health and Redis readiness only. Planned: API gateway that verifies JWTs, enforces scopes and rate limits, then forwards to gate-resources (M4). |
| **gate-resources** | partial | Health and Postgres readiness only. Planned: RBAC resources such as groups, projects and issues (M5). |
| **PostgreSQL 16** | built | Control database plus `cell_a` and `cell_b`. Holds users, sessions, clients, codes, refresh tokens, signing keys, consents and audit events. |
| **Redis 7.2** | built | Login throttle counters. Planned: gateway rate limits and an access-token denylist. |
| **HaveIBeenPwned range API** | built, external | k-anonymity breach check on registration. Fails closed. |
| **Keycloak 26.8** | planned (M8) | SAML identity provider. Running in Compose, not wired to any service. |
| **Prometheus v3.16** | partial | Scrapes `/metrics` on each service. The endpoints aren't implemented yet. |
| **Admin CLI** (`gate-identity client create`) | built | Creates OAuth clients. Prints the client secret once. |
| **CI (GitHub Actions)** | written, never run | Lint, test, govulncheck, gitleaks, compose smoke test. The repo has no remote yet. |

---

## 3. Deployment topology (local, Docker Compose)

```mermaid
flowchart LR
    subgraph Host["Developer machine (ports bound to 127.0.0.1)"]
        Browser([Browser])
        subgraph Compose["docker compose"]
            Demo["demo-app :8090<br/>Website A (public PKCE client)"]
            GI["gate-identity :8081<br/>login, consent, OAuth/OIDC"]
            GC["gate-core :8080<br/>health only (planned gateway)"]
            GR["gate-resources :8082<br/>health only (planned RBAC)"]
            PG[("PostgreSQL 16<br/>control, cell_a, cell_b")]
            RD[("Redis 7.2<br/>login throttle")]
            KC["Keycloak 26.8<br/>SAML (planned M8)"]
            PR["Prometheus :9090<br/>scrape targets"]
        end
    end
    HIBP[("HIBP range API<br/>external")]

    Browser -->|HTTP| Demo
    Browser -->|HTTP| GI
    Demo -->|server-to-server token call| GI
    GI --> PG
    GI --> RD
    GI -->|k-anonymity range query| HIBP
    GC -.->|readyz| RD
    GR -.->|readyz| PG
    PR -.->|scrape /metrics planned| GI
    PR -.->|scrape /metrics planned| GC
    PR -.->|scrape /metrics planned| GR
```

Dashed lines are planned or not yet implemented.

---

## 4. Trust boundaries

```mermaid
flowchart TB
    subgraph Public["Untrusted: the internet and the browser"]
        B([Browser])
        WA[Website A]
    end
    subgraph Edge["Identity boundary (gate-identity)"]
        Pages["HTML pages<br/>CSRF, CSP, no inline script"]
        Token["Token endpoints<br/>client auth, PKCE, rotation"]
    end
    subgraph Trusted["Trusted internal: data and secrets"]
        PG[(Postgres<br/>hashed tokens, encrypted keys)]
        RD[(Redis)]
        KEK["KEY_WRAPPING_KEY<br/>env var, never stored"]
    end
    subgraph Downstream["Downstream (planned)"]
        GW["gate-core<br/>verifies JWT offline via JWKS"]
        RS["gate-resources"]
    end

    B --> Pages
    WA -->|back channel: code plus PKCE verifier| Token
    B --> WA
    Pages --> PG
    Token --> PG
    Pages --> RD
    KEK -.->|unwraps signing key at start-up| PG
    B -->|Bearer access token| GW
    GW -->|verified request| RS
```

Things an interviewer might ask about:
- Only the **token endpoint** receives client secrets, and only from the back channel.
- Signing keys sit in Postgres **encrypted with AES-256-GCM**. The wrapping key lives only in the environment, so a database dump alone can't mint tokens.
- Opaque tokens (refresh tokens, authorization codes, session IDs) are stored as **SHA-256 hashes**, so a database leak doesn't reveal usable tokens.

---

## 5. Sequence diagrams

### 5.1 Registration

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant B as Browser
    participant GI as gate-identity
    participant H as HIBP API
    participant DB as Postgres

    U->>B: fill email and password
    B->>GI: POST /register (csrf, email, password)
    GI->>GI: CSRF double-submit check
    GI->>GI: CheckPolicy: min 12 runes, max 256 bytes
    GI->>H: GET range/SHA1 prefix (5 chars only)
    alt HIBP unreachable
        H-->>GI: error
        GI-->>B: 503 "temporarily unavailable" (fail closed)
    else password found in a breach
        H-->>GI: suffix list
        GI-->>B: 422 "appears in a known data breach"
    else not breached
        GI->>GI: Argon2id hash (m=19 MiB, t=2, p=1)
        GI->>DB: INSERT users (ErrEmailTaken on 23505)
        GI->>DB: INSERT audit_events
        GI-->>B: 303 redirect to login
    end
```

Question to be ready for: why check the breach list with only a 5-character SHA-1 prefix? Because the server never sees the full hash, which is k-anonymity. HIBP only learns which prefix was asked about, not which password.

### 5.2 Login with brute-force protection

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant B as Browser
    participant GI as gate-identity
    participant R as Redis
    participant DB as Postgres

    U->>B: submit email and password
    B->>GI: POST /login (csrf, email, password, next)
    GI->>GI: CSRF check
    GI->>R: Check: acct and IP counters
    alt Redis error
        R-->>GI: error
        GI-->>B: 503 + Retry-After 30 (fail closed)
    else locked
        R-->>GI: blocked, RetryAfter
        GI-->>B: 429 + Retry-After (same response for every email)
    else allowed
        GI->>DB: find user by tenant and email
        alt unknown email
            GI->>GI: verify against dummy Argon2 hash (equal timing)
        else user found
            GI->>GI: Argon2id verify (constant-time)
        end
        alt wrong password or unknown user or disabled
            GI->>R: RecordFailure (acct and IP counters)
            GI->>DB: audit login_failed
            GI-->>B: 401 "Invalid email or password."
        else correct password
            GI->>R: RecordSuccess (clears the account counter only)
            GI->>DB: INSERT sessions (12 h TTL, token stored as hash)
            GI->>DB: audit login_succeeded
            GI-->>B: 303 next, Set-Cookie __Host-session
        end
    end
```

Backoff for the account counter: the first 5 failures are free. After that, each failure doubles the delay, from 1 s up to 15 minutes. The IP counter is separate, with a threshold of 20. Counters expire after 15 minutes of inactivity.

Question to be ready for: why throttle both per account and per IP? A single account is the target of guessing against one user. A single IP is the source of password spraying across many accounts. Each control covers the other's blind spot.

### 5.3 Authorization code with PKCE and consent

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant B as Browser
    participant WA as Website A (client)
    participant GI as gate-identity
    participant DB as Postgres

    U->>B: click "Log in with AuthenKit"
    B->>WA: GET /login
    WA->>WA: create state, nonce, code_verifier (kept in memory)
    WA-->>B: 302 to /oauth/authorize?response_type=code&client_id&redirect_uri&scope=openid email&state&nonce&code_challenge(S256)
    B->>GI: GET /oauth/authorize
    GI->>GI: validate client, exact redirect_uri, scopes, S256
    alt no session
        GI-->>B: 303 /login?next=/oauth/authorize?...
        B->>GI: POST /login (see 5.2)
        GI-->>B: 303 back to /oauth/authorize
    end
    alt client is not first-party and no consent yet
        GI-->>B: 303 /consent?...
        U->>B: Allow
        B->>GI: POST /consent (csrf, decision=allow)
        GI->>DB: INSERT consent_grants
        GI-->>B: 303 back to /oauth/authorize
    end
    GI->>DB: INSERT authorization_codes (hash only, 60 s TTL, challenge, nonce)
    GI-->>B: 303 redirect_uri?code=...&state=...
    B->>WA: GET /callback?code&state
    WA->>WA: state must match the stored value, single use
```

The authorize endpoint doesn't issue a token. It issues a short-lived code, which the browser carries back to the client. That keeps tokens out of the browser's URL bar and history.

### 5.4 Code exchange and ID-token verification

```mermaid
sequenceDiagram
    autonumber
    participant WA as Website A (server)
    participant GI as gate-identity
    participant DB as Postgres

    WA->>GI: POST /oauth/token (grant_type=authorization_code, code, redirect_uri, code_verifier, client auth)
    GI->>GI: authenticate client (public: no secret; confidential: secret)
    GI->>DB: ConsumeAuthCode(hash, client_id): atomic DELETE/UPDATE, expiry, client binding
    alt code reused or unknown
        GI->>DB: revoke the code's refresh family (if known)
        GI-->>WA: 400 invalid_grant
    else valid
        GI->>GI: check SHA256(code_verifier) == code_challenge
        GI->>GI: sign access token: ES256, aud=gate-resources, 10 min
        GI->>GI: sign ID token: iss, aud=client, sub, nonce, at_hash, auth_time, sid, amr, email; 5 min
        GI->>DB: INSERT refresh_tokens (hash, family, 14 d idle, 30 d family cap)
        GI-->>WA: 200 access_token, id_token, refresh_token
    end
    WA->>GI: GET /.well-known/jwks.json (cached)
    WA->>WA: verify ID token: signature (ES256), iss, aud, exp, nonce, at_hash
    WA->>GI: GET /userinfo (Bearer access token)
    GI->>GI: verify signature, claims, denylist
    GI-->>WA: 200 sub, email
```

The access token's audience is `gate-resources`, and the ID token's audience is the client. The two tokens have different jobs, and mixing them up is a classic bug to mention in an interview.

### 5.5 Refresh-token rotation and reuse detection

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GI as gate-identity
    participant DB as Postgres

    C->>GI: POST /oauth/token (grant_type=refresh_token, refresh_token=R1, client auth)
    GI->>DB: ConsumeRefreshToken(hash(R1), client_id) atomic
    alt R1 is live
        GI->>GI: mint new access token and ID token
        GI->>DB: INSERT R2 in the same family; mark R1 used
        GI-->>C: 200 with R2
    else R1 already used (replay)
        GI->>DB: RevokeFamily: all refresh tokens and sessions in that family
        GI->>DB: audit refresh_reuse_detected
        GI-->>C: 400 invalid_grant
        Note over C,GI: the legitimate client and the attacker are both logged out
    end
```

Why this design: if a refresh token is stolen and used, the next use by either party fails. Revoking the whole family limits the damage. Users have to sign in again, which is the safe outcome.

### 5.6 Revocation and access-token checks

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant B as Browser
    participant GI as gate-identity
    participant DB as Postgres
    participant C as Client

    U->>B: Remove access for Website A (/me)
    B->>GI: POST /consent/revoke (csrf, client_id)
    GI->>DB: DELETE consent_grants for user and client
    GI->>DB: RevokeFamily for the user's refresh tokens with that client
    GI-->>B: 303 /me
    Note over C,GI: The client's next refresh fails with invalid_grant

    C->>GI: POST /oauth/revoke (RFC 7009, client auth, token)
    GI-->>C: 200 always, even for unknown tokens (no oracle)
    GI->>DB: refresh token: revoke family. access token: insert into revoked_access_tokens (jti)

    C->>GI: POST /oauth/introspect (RFC 7662, token)
    GI->>GI: only the token's own client may introspect it
    GI-->>C: active true or false, with claims
```

Access tokens last 10 minutes, so an access token outlives a revocation by at most that long. That is the trade-off of stateless JWTs. A denylist closes the gap only for tokens that have been explicitly revoked.

---

## 6. Data model

```mermaid
erDiagram
    tenants ||--o{ users : has
    tenants ||--o{ oauth_clients : has
    users ||--o{ sessions : has
    users ||--o{ consent_grants : gives
    oauth_clients ||--o{ consent_grants : receives
    oauth_clients ||--o{ authorization_codes : issues
    sessions ||--o{ authorization_codes : "authenticates"
    oauth_clients ||--o{ refresh_tokens : holds
    users ||--o{ refresh_tokens : owns
    tenants ||--o{ signing_keys : has
    users ||--o{ audit_events : "subject of"

    tenants {
        uuid id PK
        text slug UK
    }
    users {
        uuid id PK
        uuid tenant_id FK
        text email UK_per_tenant
        text password_hash "Argon2id PHC"
        bool disabled
    }
    sessions {
        uuid id PK
        uuid user_id FK
        text token_hash "SHA-256"
        timestamptz expires_at
    }
    oauth_clients {
        text client_id PK
        text secret_hash "SHA-256, null for public"
        text[] redirect_uris
        bool first_party
    }
    authorization_codes {
        text code_hash PK
        text code_challenge
        text nonce
        timestamptz expires_at "60 s"
        bool used
    }
    refresh_tokens {
        text token_hash PK
        uuid family_id
        timestamptz idle_expires_at
        timestamptz family_expires_at
        bool used
    }
    consent_grants {
        uuid user_id FK
        text client_id FK
        text[] scopes
    }
    signing_keys {
        text kid PK
        bytea private_key_encrypted "AES-256-GCM"
        text public_jwk
    }
    revoked_access_tokens {
        text jti PK
        timestamptz expires_at
    }
    audit_events {
        bigint id PK
        text event
        text outcome
        timestamptz at
    }
```

Table names and columns are from the migrations. The ER diagram is a simplified view: a few columns are omitted and some are described in words.

---

## 7. Token lifetimes and cryptography

| Artifact | Format | Lifetime | Where it's checked |
|---|---|---|---|
| Authorization code | opaque, SHA-256 at rest | 60 s, single use | token endpoint |
| Access token | JWT, ES256 | 10 min | gate-resources (planned), userinfo, introspection |
| ID token | JWT, ES256 | 5 min | the client |
| Refresh token | opaque, rotated on use | 14 d idle, 30 d per family | token endpoint |
| Session cookie `__Host-session` | opaque, SHA-256 at rest | 12 h | every HTML request |
| CSRF cookie `__Host-csrf` | double-submit | per session | every state-changing form |
| Signing key | P-256, AES-256-GCM at rest | rotation planned (M3) | JWKS |

Key IDs (`kid`) are the first 16 characters of base64url(SHA-256(x‖y)). The JWKS endpoint publishes the public keys, and clients cache them.

Password hashing: Argon2id with m = 19 MiB, t = 2, p = 1, the OWASP baseline.

---

## 8. Failure modes

| Failure | What the system does | Why |
|---|---|---|
| Redis down during login | 503 with Retry-After 30 | Throttle can't be checked, so the login is refused. Fail closed. |
| HIBP unreachable during registration | 503 | The breach check can't run, so the password is refused. Fail closed. |
| Postgres down | readyz returns 503 and the process can't serve | Nothing to authenticate against. |
| Refresh token replayed | Whole family revoked, user signed out everywhere | Stolen-token containment. |
| Authorization code replayed | Code rejected, family revoked | Code injection defence. |
| Access token used after revocation | Rejected by userinfo and introspection | Denylist of revoked JTIs. Gap: downstream services that verify offline won't see it until expiry (≤10 min). |
| Unknown email at login | Same 401 message, same timing | No account enumeration. |
| Signing key unavailable at start-up | Process won't start | The key can't be decrypted without the wrapping key. |
| Website A's redirect URI doesn't match | Rejected before any user interaction | Open-redirect and code theft defence. |

---

## 9. Planned: gateway and resource path (M4 and M5)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client app
    participant GW as gate-core (planned)
    participant R as Redis (planned)
    participant RS as gate-resources (planned)
    participant DB as Postgres

    C->>GW: GET /api/v1/projects (Bearer access token)
    GW->>GW: verify ES256 signature, iss, aud=gate-resources, exp using cached JWKS
    GW->>R: rate-limit check (per client and per user)
    GW->>R: denylist check on jti
    alt any check fails
        GW-->>C: 401 or 429
    else
        GW->>RS: forward with verified identity headers
        RS->>RS: check scope (projects:read) and RBAC role
        RS->>DB: query within tenant and cell
        RS-->>GW: 200 data
        GW-->>C: 200 data
    end
```

The gateway checks tokens offline with the cached JWKS, so it doesn't call gate-identity on each request. That's the reason to sign tokens asymmetrically. The denylist is the one place it needs shared state.

---

## 10. Scaling and multi-tenancy (planned)

- **Cells (M9):** each cell is a separate database and set of services. `cell_a` and `cell_b` already exist in the local Postgres to show the pattern. Tokens carry a `cell` claim, so a gateway can route to the right cell.
- **Tenants:** every query is scoped by `tenant_id`. The local stack uses one default tenant.
- **Stateless services:** gate-identity keeps no in-process state apart from the in-memory demo client. You can run several replicas behind a load balancer.
- **Bottlenecks to discuss:** the Argon2id hash is CPU-heavy by design, so login throughput is bounded by cores. Redis and Postgres are shared, and each has its own scaling path.

---

## 11. Trade-offs to be ready to defend

- **Authorization code + PKCE instead of implicit flow.** The implicit flow puts tokens in the URL. PKCE stops a stolen code from being exchanged by anyone else.
- **Opaque refresh tokens instead of JWT refresh tokens.** The server can revoke and rotate them immediately. A JWT would need a denylist that grows over time.
- **Short-lived JWT access tokens.** Offline verification is cheap and scales, at the cost of revocation lag of up to 10 minutes.
- **ES256 instead of HS256.** Only the identity service holds the private key. Other services verify with the public key and can't forge tokens.
- **Fail closed on Redis and HIBP.** Availability suffers during an outage, but no protection is skipped.
- **Single identity service at this stage.** Simpler to reason about and deploy. The cell model is the planned route to scale.
- **Server-rendered pages with a strict CSP and no inline scripts.** Smaller attack surface, and it works without JavaScript.

---

## 12. Glossary

- **OIDC (OpenID Connect):** an identity layer on OAuth 2.0. It adds the ID token and the `userinfo` endpoint.
- **PKCE:** proof key for code exchange. The client sends a hash of a secret (`code_challenge`) and later reveals the secret (`code_verifier`).
- **JWKS:** JSON Web Key Set. The published public keys used to verify JWT signatures.
- **JTI:** JWT ID. A unique token identifier used for revocation.
- **Family (refresh tokens):** the chain of rotated refresh tokens that started from one login.
- **k-anonymity:** the breach check sends only a hash prefix, so the server can't learn the full password.
- **Fail closed:** when a safety check can't run, deny the action.
