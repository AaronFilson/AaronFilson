### Hi, I'm Aaron 👋

Senior full stack engineer in Tacoma, WA. I build production web apps in **Java/Spring Boot**, **Angular**, **React**, and **TypeScript/Node** — plus systems and scientific tools in **Python**, **Go**, **Rust**, and **Ruby on Rails** — and ship them on **AWS**, **Google Cloud**, and **Azure**. I'm open to remote senior engineering roles. Portfolio & engineering case studies: **[aaronfilson.github.io](https://aaronfilson.github.io)**.

Most recently I was a Senior Software Engineer at Buyers Edge Platform on **Back Office**, a restaurant operations and accounting SaaS used by 4,000+ restaurants (including half of the top 100 US chains). There I designed the data model that turns POS data from ~25 systems into accounting-ready views operators can trust.

#### Live & Flagship Projects

| Project | Live / Repo | Core Stack | Highlights |
| --- | --- | --- | --- |
| **Studio Manager** | [studiomanager.glazecalcapp.com](https://studiomanager.glazecalcapp.com) · [repo](https://github.com/AaronFilson/studiomanager) | Java 25, Spring Boot 4.2, Spring Modulith, PostgreSQL 18, React 19, Expo | Multi-tenant SaaS, RLS + `@TenantId`, double-entry ledger, Kafka outbox, MCP OAuth 2.1, 3-reader invoice eval, Dual UI + A/B Lab |
| **Glazecalc** | [glazecalcapp.com](https://glazecalcapp.com) · [repo](https://github.com/AaronFilson/glazecalc) | Angular 22, Node 24/Express 5, MongoDB 9, AWS | 105 live languages, 24,400+ SSG pages, PWA, MCP Registry + OAuth 2.1, 4,450+ tests, Observatory A+ |
| **DCI Tailor** | [dci-tailor.glazecalcapp.com](https://dci-tailor.glazecalcapp.com) · [repo](https://github.com/AaronFilson/detective-ceramic-ingredient-tailor) | Ruby 3.3, Rails 8.1, PostgreSQL 16/PostGIS 3.4, Hotwire, Kamal 2 | Offline-capable wild clay & glaze field guide, OGC/WFS geology & soils, multi-registry EPA/USGS hazard map, XRF normalizer & 26-lab directory |
| **Updraft Pottery Studio** | [updraftpotterystudio.com](https://updraftpotterystudio.com) · [repo](https://github.com/AaronFilson/updraftwebsite) | AWS Lambda, S3, CloudFront OAC, Square APIs | Serialized concurrency-1 checkout proven in 12-buyer contention load test, AVIF/WebP pipeline |
| **Glaze Vault** | [repo](https://github.com/AaronFilson/glaze-vault) *(pre-release)* | Tauri 2, Rust (SQLCipher, Argon2id, HPKE), React 19 | Offline-first encrypted desktop/mobile (iOS & Android), Ed25519 audit logs, TLS 1.3 + SPAKE2 LAN sync |
| **Omnifilter** | [Cloud Run](https://omnifilter-3uthre4zva-uc.a.run.app) · [repo](https://github.com/ocgears/omnifilter) | C++/OpenCL, WebGPU, WebGL2, Angular 22, Node.js | 57 GPU photo filters, live camera & reaction-diffusion/ripple animations, Web Worker GIF89a encoder |
| **Kilndesigner** | [repo](https://github.com/AaronFilson/kilndesigner) *(Engine v2)* | Python 3.14, FastAPI, SciPy/HiGHS, Cantera, SUNDIALS DAE, React 19 | Validated on 52 reference kilns; HiGHS LP masonry statics, transient heat & combustion, 2D SVG blueprints, BOMs & build plans |
| **Kilnscrub** | [repo](https://github.com/AaronFilson/kilnscrub) | Go 1.24, Next.js 16, React 19, Three.js, Modbus RTU | Zero-runtime-dep scrubber designer, CAD/BOM exporter, 3D/2D studio, closed-loop PID safety controller |

Shared open-source chemistry libraries powering **Glazecalc**, **Glaze Vault**, and **Studio Manager**: [`glazecalc-core`](https://github.com/AaronFilson/glazecalc-core) (zero-dependency TypeScript, 98%+ branch coverage) and [`glazecalc-catalog`](https://github.com/AaronFilson/glazecalc-catalog) (100% test coverage, verified identically across Node, JavaScriptCore, and SpiderMonkey).

#### Enterprise SaaS & Live Web Apps

- **[Studio Manager](https://studiomanager.glazecalcapp.com)** ([repo](https://github.com/AaronFilson/studiomanager)): an open-source multi-tenant platform that runs a community pottery studio, from pieces and kilns to firing fees, scheduling, supplies, maintenance, and an offline-capable glaze book with Glazecalc sync.
  - **Backend:** Spring Boot 4.2 on Java 25, a Spring Modulith modular monolith with test-verified module boundaries, and an OpenAPI-first contract that fails the build on drift.
  - **Data & Isolation:** PostgreSQL 18 row-level security bound per transaction from a Java 25 `ScopedValue`, plus Hibernate `@TenantId` on writes behind a startup bypass guard, and a double-entry ledger the database keeps balanced. Owners configure their own roles and permissions.
  - **Events:** a transactional outbox for email, SSRF-safe signed webhooks, and domain events streamed to Kafka; background jobs run as a system principal with a role ceiling.
  - **AI & Invoices:** an MCP server on the official Java SDK (personal API tokens and OAuth 2.1 via a Spring Authorization Server bridge), where an assistant reads freely and changes wait as proposals for staff to approve. Supplier invoices are read by Claude, Google Document AI (workload identity federation), or Azure Document Intelligence behind one interface, with an eval set and side-by-side comparison.
  - **Clients & Delivery:** React 19 web (shipping dual **Classic A** and **Workbench B** floor interfaces over one cache with a zero-tracker `localStorage` **A/B Lab**) and Expo mobile clients share one generated TypeScript client, with Microsoft Entra External ID and GitHub sign-in. CI deploys every merge to Azure Container Apps via Terraform and keyless OIDC (passwordless managed-identity DB access, JVM AOT cache, Playwright smoke test, seeded demo studio), backed by Error Prone/NullAway (`-Werror`), Testcontainers, `jqwik`, JaCoCo, and CodeQL.
  - **Docs:** read the [architecture study](https://aaronfilson.github.io/case-studies/studiomanager-architecture.html), the [STRIDE threat model](https://github.com/AaronFilson/studiomanager/blob/main/docs/security/threat-model.md), and the [26 decision records](https://github.com/AaronFilson/studiomanager/tree/main/docs/adr).
- **[Glazecalc](https://glazecalcapp.com)** ([repo](https://github.com/AaronFilson/glazecalc)): a free glaze chemistry calculator for potters. I revived a 2017 AngularJS app as a maintained product:
  - **Stack:** Angular 22 (standalone, signals, zoneless), a TypeScript Node 24/Express 5 API, and MongoDB 9, backed by extracted packages [`glazecalc-core`](https://github.com/AaronFilson/glazecalc-core) and [`glazecalc-catalog`](https://github.com/AaronFilson/glazecalc-catalog).
  - **Reach:** translated into 105 live languages, including right-to-left Arabic and Urdu, with 24,400+ prerendered public pages (SSG), offline PWA support, and 237 materials/colorants plus 168 clay bodies sourced from manufacturers' data sheets.
  - **AI assistants:** a stateless [MCP server](https://glazecalcapp.com/assistants) listed in the [MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.glazecalcapp/glazecalc) as `com.glazecalcapp/glazecalc`, so Claude, Copilot, Cursor, and Gemini can run the chemistry. Apps reach your own records only with your consent through Glazecalc's own OAuth 2.1 authorization server or a revocable access token (read-only unless you allow changes, with optional approval per change and audit/rollback), checked against the official MCP conformance suite in CI.
  - **Security & quality:** Google, GitHub, and Microsoft OAuth 2.0/OIDC sign-in with PKCE, optional WebAuthn passkeys, TOTP MFA, and recovery codes; graded **A+** on Mozilla's HTTP Observatory, with an SBOM and signed SLSA build provenance. Backed by 4,450+ tests (97% server / 99% client coverage, 450+ Playwright + axe WCAG 2.2 AA tests), Lighthouse 98/100/100/100, and keyless approval-gated AWS deploys with rollback (~$13/mo).
  - **Docs:** read the [case study](https://aaronfilson.github.io/case-studies/glazecalc.html) ([repo markdown](https://github.com/AaronFilson/glazecalc/blob/master/docs/case-study.md)) and the [31 decision records](https://github.com/AaronFilson/glazecalc/tree/master/docs/adr).
  - **Packages:** [`glazecalc-core`](https://github.com/AaronFilson/glazecalc-core) (stateless glaze and clay-body chemistry core) and [`glazecalc-catalog`](https://github.com/AaronFilson/glazecalc-catalog) (oxides, cones, limits, densities, expansion, and standard materials).
- **[DCI Tailor](https://dci-tailor.glazecalcapp.com)** ([repo](https://github.com/AaronFilson/detective-ceramic-ingredient-tailor)): an open-source, zero-auth, offline-capable PWA field evaluation, empirical studio testing, and analytical lab-handoff guide for wild clays, rocks, sands, and wood ash built with Ruby 3.3, Rails 8.1, PostgreSQL 16 + PostGIS 3.4, Hotwire, and Tailwind CSS v4 (deployed on ARM64 via Kamal 2 over AWS SSM). Deliberately avoids guessing chemical formulas from maps; instead integrates 12+ national and global OGC/WFS geological and soil surveys (Macrostrat, BGS, EGDI, GSJ, GA, GNS, USDA SSURGO, SoilGrids) and published reference assays (with observed min–max variability), a concurrent multi-registry Safety & Pollution Screening Map (EPA Superfund/RCRA/FRS, USGS MRDS, England EA Landfills, OSM Overpass) with per-source status transparency, an empirical SHAB/triaxial studio workbench + XRF/LOI → Glazecalc normalizer, and a 26-lab global geoanalytical XRF/ICP directory.
- **[Updraft Pottery Studio](https://updraftpotterystudio.com)** ([repo](https://github.com/AaronFilson/updraftwebsite)): a live shop for a Tacoma ceramics studio that takes real Square payments. Features a build-time AVIF/WebP image pipeline, private S3 + `AWS_IAM` Lambda Function URLs behind CloudFront OAC, and a serialized concurrency-1 checkout Lambda proven under a 12-buyer live contention test, with staging and production CloudFormation IaC and Lighthouse 98–100.

#### Desktop, Systems, GPU & Engineering Tools

- **[Glaze Vault](https://github.com/AaronFilson/glaze-vault)** *(pre-release, feature-complete)*: an encrypted offline-first desktop and mobile app for studios with proprietary recipes, built with Tauri 2, a Rust core (SQLCipher, Argon2id, XChaCha20-Poly1305, HPKE RFC 9180, Ed25519-signed revisions, chained audit logs), and React 19 sharing `@glazecalc/core` ([38 ADRs](https://github.com/AaronFilson/glaze-vault/tree/main/docs/adr)). Includes a blind LAN host (`hostd`) syncing desktop, Android, and iOS replicas over TLS 1.3 and SPAKE2 pairing.
- **[Omnifilter](https://omnifilter-3uthre4zva-uc.a.run.app)** ([repo](https://github.com/ocgears/omnifilter)): a 2016 team project revived as a GPU photo-filter app live on Google Cloud Run — 57 filters implemented as OpenCL kernels in a C++ Node.js addon (with SHA-256-verified prebuilds), plus WebGPU and WebGL2 engines running identical filter plans on live camera feeds, stepped reaction-diffusion/water-ripple animations, and a dependency-free Web Worker GIF89a encoder.
- **[Kilndesigner](https://github.com/AaronFilson/kilndesigner)** *(Engine v2)*: a Python 3.14 kiln-engineering platform (FastAPI, SciPy/HiGHS, Cantera, SUNDIALS DAE, `scikit-fem`, DuckDB/Parquet, `build123d`, PostgreSQL, Valkey/arq) with a React 19 + TanStack Router + CodeMirror web app and MCP server (98%+ branch coverage, [18 ADRs](https://github.com/AaronFilson/kilndesigner/tree/main/docs/adr)). Validated from first principles against 52 built reference kilns for HiGHS LP limit-analysis masonry statics (flat, sprung-arch, catenary, pointed, sail-dome, and crossing-vault roofs, cold/hot profiles, wall stability), transient wall and 2D-FEM ground heat transfer, Monte Carlo + WSGG radiation, and Cantera equilibrium combustion across electric, gas, oil, wood, and coal (including reduction `λ < 1`), outputting 2D SVG architectural blueprints, brick/castable BOMs, and printable SVG/HTML build plans with sources and working for every number.
- **[Kilnscrub](https://github.com/AaronFilson/kilnscrub)**: a pure-Go 1.24 zero-dependency kiln exhaust scrubber designer, CAD/BOM (`.stl`/`.dxf`/`.zip`) build-packet exporter, embedded Next.js 16 / React 19 + Three.js 3D/2D studio, and active closed-loop PID + fail-safe safety controller (`Modbus RTU`, SSE telemetry, Cypress + Go E2E CI).

#### Related pottery projects

An open-source ceramics toolset built alongside [Updraft Pottery Studio](https://updraftpotterystudio.com) ([repo](https://github.com/AaronFilson/updraftwebsite)):

- **Glaze & Clay Chemistry:** [Glazecalc](https://glazecalcapp.com) ([repo](https://github.com/AaronFilson/glazecalc)) · [`glazecalc-core`](https://github.com/AaronFilson/glazecalc-core) · [`glazecalc-catalog`](https://github.com/AaronFilson/glazecalc-catalog) · [`glaze-vault`](https://github.com/AaronFilson/glaze-vault) · [DCI Tailor](https://dci-tailor.glazecalcapp.com) ([repo](https://github.com/AaronFilson/detective-ceramic-ingredient-tailor))
- **Kiln Engineering:** [`kilndesigner`](https://github.com/AaronFilson/kilndesigner) · [`kilnscrub`](https://github.com/AaronFilson/kilnscrub)
- **Community Studio Ops:** [Studio Manager](https://studiomanager.glazecalcapp.com) ([repo](https://github.com/AaronFilson/studiomanager))

#### How I work with AI

I direct coding agents (Claude Code) every day across 10+ repositories in 6 languages, with engineering guardrails:

- 110+ architecture decision records (ADRs), threat models, and written plans come before code.
- Security-sensitive work gets an adversarial review.
- Every change passes automated tests and CI gates (CodeQL, axe accessibility, Lighthouse budgets, live synthetic checks) before an approved deploy.

I've also built AI agents and agent-building tooling at company hackathons.

#### Tools I use

- **Languages:** Java (17, 25), TypeScript, JavaScript, SQL, Python, Go, Rust, Ruby, C++
- **Frameworks & Web:** Spring Boot 4, Spring Modulith, Hibernate/JPA, Angular 22, React 19, Next.js, Expo/React Native, Node.js/Express, FastAPI, Ruby on Rails 8, Tauri 2
- **Data & Messaging:** PostgreSQL (RLS, PostGIS), MySQL, DB2, MongoDB, Redis, Kafka
- **Cloud & DevOps:** AWS (EC2, S3, Lambda, CloudFront, CloudFormation/SAM, SSM), Azure Container Apps, Google Cloud Run, Terraform, Docker, GitHub Actions, CircleCI
- **Security & AI:** OAuth 2.0/2.1 & OIDC (PKCE), WebAuthn passkeys, Entra ID, SQLCipher/Argon2id, SLSA/SBOM, MCP servers & OAuth 2.1, Claude API, Document AI
- **Testing & Quality:** JUnit, Testcontainers, JaCoCo, Error Prone/NullAway, pytest, Vitest, Playwright, Cypress, axe, Lighthouse, k6, CodeQL, OpenTelemetry

#### Off the keyboard

I'm a potter, which is why so much of my side work involves glazes and kilns. I also run, kayak, and camp.

🌐 [Portfolio & Case Studies (aaronfilson.github.io)](https://aaronfilson.github.io) · 📫 [LinkedIn](https://www.linkedin.com/in/aaronfilson/)
