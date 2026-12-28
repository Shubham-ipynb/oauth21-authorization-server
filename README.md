# OAuth 2.1 Authorization Server for MCP

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![OAuth 2.1](https://img.shields.io/badge/OAuth-2.1%20%2B%20PKCE-EB5424?logo=auth0&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-RS256%20%2F%20JWKS-000000?logo=jsonwebtokens&logoColor=white)
![RFCs](https://img.shields.io/badge/RFCs%20implemented-6-7C3AED)
![Status](https://img.shields.io/badge/status-in%20production-16A34A)

A complete **OAuth 2.1 authorization server**, written from the specs rather than assembled from a
library, that guards a Model Context Protocol endpoint so any AI client can authenticate against it —
self-registering, consenting, and receiving scoped tokens — without a human provisioning anything.

> **About the screenshots.** This is a design write-up, not the source. Every screen is the real
> interface rendered against **invented data** — fictional users, fictional sellers, fictional
> clients. No employer data, no client data, no keys and no source code are published here.

---

## Why this had to exist

MCP lets an AI client call tools on a server. The moment those tools can **spend money on live ad
campaigns**, "who is calling, and what are they allowed to touch?" stops being a nice-to-have.

The specific problem is that the caller is not a person at a browser. It is an AI client that may
have been installed five minutes ago by someone on the ads team, and it needs to obtain credentials
**without an engineer issuing them by hand**. That rules out static API keys pasted into config files,
which is exactly what everyone does and exactly what cannot be revoked, scoped or audited.

OAuth 2.1 with dynamic client registration solves it properly: the client registers itself, the human
behind it consents in a browser, and the server issues a short-lived scoped token it can revoke.

## The specifications it implements

| RFC | What it gives you |
|---|---|
| **OAuth 2.1** + **PKCE (S256)** | Mandatory proof-key exchange — an intercepted auth code is useless without the verifier |
| **RFC 7591** Dynamic Client Registration | A new AI client registers itself; no engineer in the loop |
| **RFC 8414** Authorization Server Metadata | Clients discover endpoints from `/.well-known/` instead of being configured |
| **RFC 9207** `iss` in the redirect | Defeats mix-up attacks where a malicious AS steals a code meant for another |
| **RFC 9728** Protected Resource Metadata | The MCP endpoint advertises which AS protects it, so discovery works from the resource side |
| **RFC 8707** Resource Indicators | A token is bound to the resource it was requested for, so it cannot be replayed elsewhere |

Tokens are **RS256 JWTs** signed with an RSA key and published through **JWKS**, so nginx can verify a
request at the edge without calling back into the application.

---

## Architecture

```mermaid
flowchart TB
    AI["AI client (MCP)"] -->|"1 - discover"| WK["/.well-known/<br/>RFC 8414 + 9728"]
    AI -->|"2 - self-register<br/>RFC 7591"| REG["Dynamic client registration"]
    AI -->|"3 - authorize + PKCE challenge"| AUTH["Authorization endpoint"]
    AUTH --> LOGIN["Sign-in<br/>password policy, lockout, CSRF"]
    LOGIN --> CONSENT["Consent screen<br/>scopes, sellers, marketplaces"]
    CONSENT -->|"4 - code + iss (RFC 9207)"| AI
    AI -->|"5 - code + verifier + resource (RFC 8707)"| TOK["Token endpoint"]
    TOK --> JWT["RS256 JWT<br/>+ rotating refresh token"]
    JWT --> AI
    AI -->|"6 - Bearer"| NGINX["nginx auth_request"]
    NGINX -->|"/auth/verify"| VER["JWT validation"]
    VER -->|"200"| MCP["MCP tool endpoint"]
    KEYS[("RSA keypair")] --> JWKS["/jwks.json"]
    JWKS -.verify.-> VER
    DB[("SQLite - users, clients,<br/>codes, tokens, sellers, permissions")] --- TOK
```

### Verification at the edge, not in the app

`/auth/verify` exists so nginx can use `auth_request` to validate the Bearer token **before** the
request ever reaches the MCP process. An expired or forged token is rejected by the web server; the
application only ever sees traffic that already authenticated.

That matters more than it sounds: the MCP server is the thing holding live marketplace credentials.
The fewer unauthenticated requests that can reach its process, the smaller the blast radius of any
bug in it.

### Three-tier permission scoping

A token is not simply "valid". Access is resolved across three independent axes before any tool runs:

```mermaid
flowchart LR
    T["Valid token"] --> A{"User approved<br/>by an admin?"}
    A -->|no| X1["denied"]
    A -->|yes| B{"Permitted for<br/>this tool - read/write?"}
    B -->|no| X2["denied"]
    B -->|yes| C{"Permitted for<br/>this seller account?"}
    C -->|no| X3["denied"]
    C -->|yes| D{"Permitted for<br/>this marketplace?"}
    D -->|no| X4["denied"]
    D -->|yes| OK["tool executes"]
```

**Signing up does not grant access.** A new account lands in a pending queue and an administrator
approves it, then grants per-tool, per-seller and per-marketplace rights. An analyst who should see
one brand in one marketplace gets exactly that, and the token cannot be stretched beyond it.

---

## The interface

### Sign in and consent
What the human behind the AI client sees: authentication, then an explicit consent screen naming the
scopes being requested.

![Sign in](docs/signin.png)
![Consent](docs/docs.png)

### Admin dashboard
The estate at a glance — users, clients, pending approvals, sellers.

![Admin dashboard](docs/admin.png)

### Users and the permission grid
Per-user rights across tools, sellers and marketplaces.

![Users](docs/admin_users.png)

### Approvals
New accounts wait here. Nothing is granted by signing up.

![Approvals](docs/admin_approvals.png)

### Sellers and settings
Seller accounts and the system configuration behind them.

![Sellers](docs/admin_sellers.png)
![Settings](docs/admin_settings.png)

### Security
Rate limiting, lockout thresholds, password policy and security headers.

![Security](docs/admin_security.png)

---

## Engineering decisions

| Decision | Why |
|---|---|
| **Wrote the AS rather than using a hosted IdP** | The authorization model is per-seller and per-marketplace — dimensions no off-the-shelf IdP models. Mapping it into someone else's scope system would have been a bigger, more fragile job than implementing the specs. |
| **PKCE mandatory, not optional** | OAuth 2.1 requires it, and public clients cannot keep a secret. Making it optional means the weakest client sets the security level for everyone. |
| **RS256 with JWKS, not HS256** | A shared symmetric secret means every verifier can also mint tokens. Asymmetric signing lets nginx verify without holding the power to issue. |
| **Verification at nginx via `auth_request`** | Keeps unauthenticated traffic away from the process holding marketplace credentials. |
| **Approval queue by default** | "Registered a client" must never equal "can spend money". A human decides. |
| **Resource-bound tokens (RFC 8707)** | A token for one resource replayed at another is a lateral-movement primitive. Binding closes it. |
| **SQLite** | Thousands of rows and a single writer. A database server would have added an operational dependency and bought nothing. |

## Stack

**Python** · **Flask** · **OAuth 2.1 / PKCE (S256)** · **RS256 JWT + JWKS** · **RSA** · **SQLite** ·
**nginx `auth_request`** · **rate limiting · CSRF · account lockout · security headers** · **Linux (EC2)**

## More of the interface

**Usage & activity**

![admin_activity](docs/admin_activity.png)

---

*Design write-up only. No source code, keys, credentials, employer data or client data are published
here. Every user, seller and client shown is invented.*
