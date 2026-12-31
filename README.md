<div align="center">

# User Authentication Module

Built by **[Rani Rangari](https://linkedin.com/in/rani-rangari)** • **[EdgeCaseExchange](https://edgecaseexchange.com)**

Architecture reference for a decoupled authentication system using **React**, **TypeScript**, **Tailwind**, **Spring Boot**, and **MySQL**.

</div>

---

## Key Specifications

- **OAuth2 & Magic Links:** Google/GitHub social sign-in with provider collision isolation, scoped `SameSite=Lax` cookies on `/api/auth`, and expiring single-use sign-in links using atomic consumption (`WHERE token_consumed = false`).
- **Device Control Center:** Refresh-token rotation with reuse detection, per-device active session management, atomic revocation, and a database kill-switch.
- **Security Audit Logging:** Append-only, application-level event history tracking logins, revocations, and token requests.

---

## Screenshots

_Device Session_
![Device Session](./magiclink.png)

_Audit Logging_
![Audit Trail](./audit.png)

---

## Repository Contents

| File | Purpose |
| :--- | :--- |
| [`architecture.md`](./architecture.md) | System boundaries, auth/OAuth2 flows, security notes |
| [`schema.sql`](./schema.sql) | Core tables and DDL definitions |
| [`openapi.json`](./openapi.json) | REST API contract |
| [`docker-compose.yml`](./docker-compose.yml) | Local container topology (MySQL, Spring Boot, Nginx/web) |
| [`.env.example`](./.env.example) | Required environment variables |
| [`setup.md`](./setup.md) | Local setup notes |
| [`folder-setup.md`](./folder-setup.md) | Frontend and backend package layout |

---

## Sample Scope & Access

This public repository contains architecture docs, schemas, API specs, and sample configuration rather than the complete private implementation. The full private codebase includes JUnit 5/Mockito tests with 98%+ JaCoCo coverage and is listed on [edgecaseexchange.com/user-authentication](https://www.edgecaseexchange.com/user-authentication).
