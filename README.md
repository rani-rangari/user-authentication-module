<div align="center">

# User Authentication Module

Built by **[Rani Rangari](https://linkedin.com/in/rani-rangari)** • **[EdgeCaseExchange](https://edgecaseexchange.com)**

Architecture reference for authentication system using **React 19.2**, **TypeScript 6.0**, **Tailwind v4**, **Spring Boot 4.1**, and **MySQL**.

</div>

---

## Key Specifications

-  **OAuth2 & Magic Links:** Social sign-in (Google, GitHub) with profile sync and expiring single-use sign-in links.
-  **Security Audit Logging:** Comprehensive application-level event history tracking logins and token requests.
-  **Device Control Center:** Real-time active session management with atomic session revocation and a database kill-switch.

---

##  Screenshots

![Audit](https://github.com/rangari-rani/buildwithrani-react-springboot-ecommerce/blob/25f9dedd42809e989f8d3c79c6d73c204c06cd31/frontend/public/audit.png)

![List Order](https://github.com/rangari-rani/buildwithrani-react-springboot-ecommerce/blob/1446b4d38f40087f47083fcf5e815c11e1b3493b/frontend/public/listorder.png)

![List Product](https://github.com/rangari-rani/buildwithrani-react-springboot-ecommerce/blob/1446b4d38f40087f47083fcf5e815c11e1b3493b/frontend/public/listproduct.png)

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

This public repository contains architecture docs, schemas, API specs, and sample configuration rather than the complete private implementation. Full source code and test suites are listed on [edgecaseexchange.com/user-authentication](https://www.edgecaseexchange.com/user-authentication).

