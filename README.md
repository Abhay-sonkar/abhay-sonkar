# Hi, I'm Abhay Kumar Sonkar

Backend-focused full-stack developer building reliable distributed systems and AI-powered web apps. Open-source contributor to CNCF projects (Jaeger, Meshery). B.Tech IT at IIIT Sonepat, batch of 2028.

## Projects

**HookRelay** — multi-tenant webhook delivery engine
- Idempotent event ingestion, transactional outbox, `FOR UPDATE SKIP LOCKED` worker leases, exponential backoff with full jitter, dead-lettering, and manual replay
- Cut p95 fan-out wait from a 35–59 s backlog to <0.5 s at 100 events/s (k6) by replacing a per-event query loop with a single batched PostgreSQL CTE
- HMAC-SHA256 payload signing, AES-256-GCM secret encryption, and socket-level SSRF protection against DNS rebinding; covered by unit, PostgreSQL integration, and `SIGKILL` crash-recovery tests
- Stack: TypeScript, Fastify, PostgreSQL, Drizzle ORM, Docker, Vitest, k6 · [Repo](https://github.com/Abhay-sonkar/HookRelay) · [Demo](ADD_DEMO_VIDEO_LINK)

**CampusFlow** — multi-role campus operations backend
- Notices, opportunities, complaint workflows, and resource booking for students, faculty, and admins
- JWT access/refresh authentication with role-based access control on a modular Express REST API
- Concurrency-safe booking conflict handling, validated by automated API and race-condition tests
- Stack: TypeScript, Node.js, Express, MongoDB, Jest · [Repo](ADD_CAMPUSFLOW_REPO_LINK)

**PolyMind** — full-stack multi-LLM AI chat platform
- Multi-LLM routing via OpenRouter with automatic provider fallback when a model call fails
- JWT authentication, persistent conversation threads in MongoDB, and a Python FastAPI RAG service
- Stack: React, Node.js, Express, MongoDB, FastAPI (deployed on Vercel & Render) · [Live demo](https://polymind-red.vercel.app) · [Repo](ADD_POLYMIND_REPO_LINK)

## Open Source

**Meshery (CNCF)**
- Fixed a UI bug in the environment card component ([#20257](https://github.com/meshery/meshery/pull/20257), merged)
- Fixed a duplicate variable check in the DryRun component ([#19992](https://github.com/meshery/meshery/pull/19992), merged)
- Fixed a leaked debounce timeout in `useWindowDimensions` by clearing it on unmount ([#20329](https://github.com/meshery/meshery/pull/20329), under review)

**Jaeger (CNCF)**
- Replaced obsolete Helm chart URLs and stale master-branch links across 40+ files of the v2 docs ([#1122](https://github.com/jaegertracing/documentation/pull/1122), merged)
- Fixed a timer and `requestAnimationFrame` leak in `AccordionEvents` and added Vitest coverage ([#4062](https://github.com/jaegertracing/jaeger-ui/pull/4062), under review)

## Tech Stack

**Languages:** TypeScript, JavaScript, C++, Java, Python
**Backend & Frameworks:** Node.js, Fastify, Express, FastAPI, React, Socket.IO
**Databases & ORMs:** PostgreSQL, MongoDB, MySQL, Redis, Drizzle ORM
**Testing & DevOps:** Docker, GitHub Actions, Git, Vitest, Jest, k6, AWS S3, Vercel, Render

## Certifications & Recognition

- AlgoUniversity Technology Fellowship (2025) — top 8% nationwide
- Oracle Cloud Infrastructure AI Foundations Associate (2025)
- [HackerRank SQL Certificate](https://www.hackerrank.com/certificates/60f219b10389)

## Contact

[LinkedIn](https://www.linkedin.com/in/abhay-kumar0705) · [LeetCode](https://leetcode.com/u/AbhayKumar-19) · abhaykumarsonkar07@gmail.com
