# Marco Paolo Kurylo

Backend developer (C# / .NET) based in Kraków, Poland. I design, build and run services end to end: schema, REST APIs, authentication, CI/CD, containers and monitoring. I study Computer Science at Cracow University of Technology (2024 – 2028).

I practise **Spec-Driven Development**: write the spec first, build against acceptance checks, and record what actually shipped. At Montrose Software I ran knowledge-sharing sessions on it and co-organised a company-wide hackathon that brought 10+ engineers from other teams onto the method.

## Featured project

### [Paper-trading platform](https://github.com/paper-trading-platform/pp-platform)

Users register, watch replayed market prices update live, and place paper market and limit orders against 100,000 virtual USD.

- **Architecture:** services in Go, .NET, Python and Angular, split across five repositories. The services share no code, only versioned contracts (OpenAPI and event schemas).
- **Ledger service:** .NET, ASP.NET Core Minimal APIs with vertical slices, EF Core, PostgreSQL. Money is never a float. Ownership is enforced inside every SQL query, and pagination uses a keyset cursor backed by an index.
- **Reliability:** event consumers tolerate redelivery, and tests prove it. Integration tests run against real PostgreSQL and Valkey through Testcontainers, and responses are validated against the API contract.
- **Process:** every change is a work package with a written spec, acceptance checks, a "break it and watch the test fail" step, and a Result section. Architecture decisions are recorded as ADRs.
- **Runs on:** Docker Compose locally, then a local Kubernetes cluster (kind).

## Other work

**Ambience Mixer**: a SaaS platform for composing and sharing ambient soundscapes, built and operated on my own.

- Microservices: a main REST API, an auth service and a YAML-configured reverse-proxy gateway with JWT validation and RBAC.
- Authentication: OAuth 2.0 access and refresh tokens, Google sign-in and FIDO2/WebAuthn passkeys.
- Search and recommendations: Elasticsearch fuzzy search, plus a recommendation engine in Go that scores tags concurrently.
- Audio: a Rust/WASM audio engine with 6 real-time effects, used by the Angular 17 front end.
- Delivery: GitHub Actions CI/CD to GKE and Coolify on NixOS. A release takes under 5 minutes. Prometheus and Grafana for monitoring.

**Montrose Software** (2025 – 2026): owned the QuickBooks Online integration, which syncs statements of work and generates invoices automatically. It saved the finance team an estimated 3–4 hours a week. I also built features for an internal Django / React HR platform.

## Tech

| | |
|---|---|
| **Languages** | C#, Go, TypeScript, Python, Rust |
| **Backend** | ASP.NET Core, Entity Framework Core, Gin, Django, REST, microservices |
| **Data** | PostgreSQL, MongoDB, Elasticsearch, Redis / Valkey, MinIO |
| **Auth** | OAuth 2.0, JWT, WebAuthn / passkeys, RBAC |
| **DevOps** | Docker, Kubernetes, GCP, GitHub Actions, NixOS, Prometheus, Grafana |
| **Frontend** | Angular, React, WebAssembly |
| **Testing** | xUnit, Testcontainers, Playwright, Go integration tests |

## Contact

[LinkedIn](https://www.linkedin.com/in/marco-paolo-kurylo-20aa71217) · I speak Ukrainian, Polish and English.
