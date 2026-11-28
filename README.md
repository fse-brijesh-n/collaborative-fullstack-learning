# Full Stack Engineer — Complete Syllabus & Learning Roadmap

> A comprehensive, production-oriented roadmap from **Design Thinking → AI Integration**, covering the full engineering lifecycle expected from a modern Full Stack Engineer.

---

## 🚀 End-to-End Engineering Path

```
Design Thinking → Figma → UX Research → Internet Fundamentals → HTML → CSS →
JavaScript → TypeScript → React → Redux → Next.js → Node.js → Express.js →
MongoDB → Core Java → DSA → Advanced Java → SQL → JDBC → Hibernate →
Spring → Spring MVC → Spring Boot → JPA → Spring Security → REST APIs →
gRPC → GraphQL → WebSocket → Kafka → RabbitMQ → Redis → Elasticsearch →
Design Patterns → System Design → Microservices → Distributed Systems →
Testing → Architecture → Docker → Kubernetes → CI/CD → Cloud →
Observability → Performance Engineering → AppSec → AI Integration
```
---
### 🔗 Start Learning

👉 **[Explore this repository's solutions on Getpath](https://learning.tecresearch.me/)**

Learn. Practice. Build. Become a better engineer.
---

## 📋 Program Overview

This repository is a **comprehensive Full Stack Engineer training and development roadmap** designed to build production-grade skills across the entire software engineering lifecycle.

## 🔧 Troubleshooting & Quick Fixes

> These are the most common issues encountered in large learning repositories and the exact fixes that work in Windows-based Git setups.

### 1) `git add .` fails with `Filename too long`

This usually happens because generated folders such as `.metadata`, `target`, `node_modules`, or very deep project paths are being indexed.

#### Fix

Add these patterns to `.gitignore`:

```gitignore
START-COPY-THIS-FOLDER-AND-PASTE-RENAME-TO-YOUR-WORKSPACE/
**/node_modules/
**/target/
**/.metadata/
**/.settings/
**/*.srt
```

Also enable Windows long-path support:

```bash
git config --global core.longpaths true
```

Then run:

```bash
git add .
```

### 2) Git push disconnects or hangs during upload

Large repos can fail with errors like `RPC failed; curl 55 Send failure: Connection was aborted`.

#### Fix

Increase the HTTP post buffer:

```bash
git config --global http.postBuffer 524288000
git push -u origin HEAD:<branch-name>
```

### 3) `LF will be replaced by CRLF` warnings

These warnings are usually harmless on Windows and do not block the commit or push.

#### Fix

If needed, normalize line endings with:

```bash
git config core.autocrlf false
```

---

| Domain | Focus Areas |
|--------|-------------|
| Design | Design Thinking, UX Research, Figma, Wireframing, Prototyping |
| Frontend | HTML, CSS, JavaScript, TypeScript, React, Next.js, Redux |
| Backend | Java, Spring Ecosystem, Node.js, Express |
| Databases | SQL, PostgreSQL, MongoDB, Redis, Elasticsearch |
| Distributed Systems | Kafka, RabbitMQ, Microservices, Event-Driven Architecture |
| Architecture | Clean, Hexagonal, DDD, SOLID, System Design |
| DevOps | Docker, Kubernetes, CI/CD, GitOps, Cloud |
| Quality | Testing, Contract Testing, Performance Testing |
| Security | AppSec, OAuth2, OIDC, mTLS |
| AI Integration | LLMs, RAG, Spring AI, Vector Databases, Agents |

### Learning Progression

| Phase | Focus | Duration |
|-------|-------|----------|
| Phase 0 | Design Thinking + Figma + UX | 2 weeks |
| Phase 1 | Web Fundamentals (HTML, CSS, JS, TS) | 4 weeks |
| Phase 2 | Frontend Engineering (React, Next.js) | 6 weeks |
| Phase 3 | Backend Foundations (Node, Express, MongoDB) | 4 weeks |
| Phase 4 | Java Mastery + DSA | 8 weeks |
| Phase 5 | Database Engineering (SQL, JDBC, Hibernate) | 4 weeks |
| Phase 6 | Spring Ecosystem | 8 weeks |
| Phase 7 | Real-Time & Messaging (WebSocket, Kafka, Redis) | 4 weeks |
| Phase 8 | Design Patterns + System Design | 4 weeks |
| Phase 9 | Architecture & Microservices | 6 weeks |
| Phase 10 | Quality Engineering | 3 weeks |
| Phase 11 | DevOps & Cloud | 4 weeks |
| Phase 12 | AI-Powered Applications | 3 weeks |
| Phase 13 | Agile, Communication, Career | 5 weeks |
| Phase 14 | Advanced (Reactive, SRE, Multi-Tenancy, Platform) | 12 weeks |
| **Total** | **Full Stack Engineer** | **~100 weeks** |

---

## 🛠 Complete Technology Stack

### Design & UX

| Category | Technologies |
|----------|-------------|
| Design Tools | Figma, FigJam, Adobe XD, Sketch |
| Prototyping | Figma Prototype, Framer, Marvel |
| Design Systems | Material Design, Ant Design, shadcn/ui, Tailwind UI |
| UX Research | User Interviews, Personas, Journey Maps, Heatmaps |
| Handoff | Zeplin, Figma Inspect, Storybook |

### Frontend

| Category | Technologies |
|----------|-------------|
| Core | HTML5, CSS3, JavaScript (ES2024+), TypeScript 5+ |
| Framework | React 18/19, Next.js 15+ |
| State | Redux Toolkit, RTK Query, Zustand, TanStack Query |
| Routing | React Router v7, Next.js App Router |
| Styling | Tailwind CSS, CSS Modules, Styled Components, shadcn/ui |
| Forms | React Hook Form, Zod, Formik |
| Testing | Jest, React Testing Library, Playwright, Cypress |
| Build | Vite, Turbopack, SWC, esbuild |
| Animation | Framer Motion, GSAP, Lottie |

### Java Backend

| Category | Technologies |
|----------|-------------|
| Language | Core Java 21 (LTS), OOP, Collections, Generics, Records, Sealed Classes |
| Functional | Streams, Lambda, Optional, CompletableFuture |
| Concurrency | Multithreading, ExecutorService, Virtual Threads, Structured Concurrency |
| J2EE | Servlets, JSP, JDBC |
| ORM | Hibernate 6, JPA 3.1, Spring Data JPA |
| Framework | Spring 6, Spring MVC, Spring Boot 3.x |
| Security | Spring Security 6, JWT, OAuth2, OIDC |
| Messaging | Spring Kafka, RabbitMQ, Spring Cloud Stream |
| Real-Time | WebSocket, STOMP, SSE |
| Build | Maven, Gradle |

### Node.js Backend

| Category | Technologies |
|----------|-------------|
| Runtime | Node.js 22+, V8, Event Loop, libuv |
| Framework | Express.js, Fastify, NestJS |
| Database | MongoDB, Mongoose, Prisma |
| Auth | JWT, Passport.js, bcrypt, OAuth2 |
| Validation | Joi, Zod, express-validator |
| Realtime | Socket.io, ws |

### Databases

| Type | Technologies |
|------|-------------|
| Relational | PostgreSQL, MySQL, H2 |
| NoSQL | MongoDB, Redis |
| Search | Elasticsearch, OpenSearch |
| Vector | Pinecone, Weaviate, pgvector, Chroma |
| Analytics | ClickHouse, DuckDB |

### DevOps & Cloud

| Category | Technologies |
|----------|-------------|
| Containers | Docker, Docker Compose, BuildKit |
| Orchestration | Kubernetes, Helm, Kustomize |
| CI/CD | GitHub Actions, GitLab CI, Jenkins, ArgoCD |
| GitOps | ArgoCD, Flux |
| Cloud | AWS (EC2, S3, RDS, ECS, EKS, Lambda), GCP, Azure |
| IaC | Terraform, Pulumi, Ansible |
| Monitoring | Prometheus, Grafana, ELK/Loki, Jaeger, OpenTelemetry |
| Service Mesh | Istio, Linkerd |

### AI & ML

| Category | Technologies |
|----------|-------------|
| LLM | OpenAI, Claude, Llama, Gemini, Mistral |
| Framework | Spring AI, LangChain4j, LangChain |
| Patterns | RAG, Function Calling, Agents, MCP |
| Vector DB | Pinecone, Weaviate, pgvector, Chroma |
| Tooling | Ollama, Hugging Face, OpenAI SDK |

---

## 🔀 Engineering Workflow & Git Collaboration (Company-Grade)

> Every module's project MUST follow this professional workflow.

### 1. Repository Setup (Fork & Clone)

| Step | Command | Purpose |
|------|---------|---------|
| Fork | GitHub UI → "Fork" | Create personal copy |
| Clone | `git clone git@github.com:<you>/fullstack-roadmap.git` | Copy to local |
| Add upstream | `git remote add upstream git@github.com:org/fullstack-roadmap.git` | Track original |
| Verify | `git remote -v` | Confirm remotes |
| Sync main | `git fetch upstream && git checkout main && git merge upstream/main` | Stay updated |

### 2. Branch Strategy

| Branch | Naming Convention | Purpose |
|--------|------------------|---------|
| `main` | `main` | Production-ready, protected |
| `develop` | `develop` | Integration branch |
| Feature | `feature/JIRA-123-user-auth` | New features |
| Bugfix | `bugfix/JIRA-456-login-error` | Non-critical fixes |
| Hotfix | `hotfix/JIRA-789-prod-down` | Critical production |
| Release | `release/v1.2.0` | Release preparation |
| Chore | `chore/update-deps` | Maintenance |
| Docs | `docs/api-readme` | Documentation |
| Refactor | `refactor/service-layer` | Code cleanup |
| Design | `design/figma-login-flow` | Design assets |

### 3. Commit Conventions (Conventional Commits)

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(auth): add JWT refresh token` |
| `fix` | Bug fix | `fix(cart): resolve null pointer` |
| `docs` | Documentation | `docs(readme): update setup steps` |
| `style` | Formatting | `style: apply prettier` |
| `refactor` | Code refactor | `refactor(user): extract mapper` |
| `perf` | Performance | `perf(query): add index hint` |
| `test` | Tests | `test(auth): add login tests` |
| `build` | Build system | `build: bump spring boot to 3.3` |
| `ci` | CI config | `ci: add sonar step` |
| `chore` | Maintenance | `chore: update .gitignore` |
| `revert` | Revert commit | `revert: feat(auth) ...` |
| `design` | Design assets | `design: add login wireframes` |

### 4. Code Review & Approval

| Step | Actor | Action |
|------|-------|--------|
| 1 | Author | Open PR, assign reviewers |
| 2 | CI | Run build, tests, lint, security scan |
| 3 | Reviewer | Review code, comment, request changes |
| 4 | Designer | Review UI/UX (if applicable) |
| 5 | Author | Address feedback, push fixes |
| 6 | Reviewer | Approve |
| 7 | Maintainer | Merge |

### 5. Review Rules

| Rule | `main` | `develop` |
|------|--------|-----------|
| Require PR | ✅ | ✅ |
| Required approvals | 2 | 1 |
| Design approval | ✅ (UI) | ✅ (UI) |
| Dismiss stale approvals | ✅ | ✅ |
| Require status checks | ✅ | ✅ |
| Require conversation resolution | ✅ | ✅ |
| Require signed commits | ✅ | ❌ |
| Require linear history | ✅ | ✅ |

### 6. Merge Strategies

| Strategy | When to Use | Command |
|----------|-------------|---------|
| Squash & Merge | Feature branches (default) | `gh pr merge --squash` |
| Rebase & Merge | Linear history preferred | `gh pr merge --rebase` |
| Merge Commit | Preserve history | `gh pr merge --merge` |

### 7. Release & Versioning (SemVer)

| Version | Meaning | Example |
|---------|---------|---------|
| MAJOR | Breaking change | `1.0.0 → 2.0.0` |
| MINOR | New feature | `1.0.0 → 1.1.0` |
| PATCH | Bug fix | `1.0.0 → 1.0.1` |

---

## 📚 Module 00 — Design Thinking & Figma

| Sub-Module | Topics |
|------------|--------|
| 00-01 Design Thinking | Empathize, Define, Ideate, Prototype, Test, Double Diamond, Design Sprint |
| 00-02 UX Research | User Interviews, Surveys, Personas, Empathy Maps, Journey Maps, User Stories |
| 00-03 Information Architecture | Sitemaps, User Flows, Card Sorting, Navigation Patterns |
| 00-04 Wireframing | Low-Fidelity, Mid-Fidelity, High-Fidelity, Sketching, Crazy 8s |
| 00-05 Figma Fundamentals | Frames, Auto Layout, Constraints, Components, Variants, Styles |
| 00-06 Figma Advanced | Design Tokens, Component Sets, Variables, Modes, Prototyping, Smart Animate |
| 00-07 Design Systems | Atomic Design, Tokens, Component Library, Documentation, Storybook |
| 00-08 Prototyping | Clickable Prototypes, Micro-interactions, Transitions, User Testing |
| 00-09 Handoff | Dev Mode, Inspect, Zeplin, Specs, Redlines, Asset Export |
| 00-10 Accessibility Design | Color Contrast (WCAG), Focus States, Touch Targets, Inclusive Design |
| 00-11 Visual Design | Typography, Color Theory, Spacing, Grid Systems, Hierarchy |
| 00-12 Design Critique | Heuristics (Nielsen), Feedback, Iteration, A/B Testing |

**Project:** End-to-End Design of a SaaS Dashboard (Research → Wireframe → Hi-Fi → Prototype → Handoff)

---

## 📚 Module 01 — Internet & Web Fundamentals

| Sub-Module | Topics |
|------------|--------|
| 01-01 How Internet Works | Client-Server, DNS, HTTP/HTTPS, HTTP/2, HTTP/3 (QUIC), TCP/IP, Request-Response, Status Codes, CDN basics |
| 01-02 Web Browsers | Browser Architecture, Rendering Engine, V8, Browser Storage, DevTools, Lighthouse, Core Web Vitals |
| 01-03 Web Security | HTTPS/TLS, CORS, CSP, XSS, CSRF, SQL Injection, Same-Origin, OWASP Top 10 |
| 01-04 Web Protocols | REST, GraphQL, gRPC, WebSocket, SSE, WebRTC |
| 01-05 Version Control | Git Internals, Branching, Merge vs Rebase, Cherry-pick, Bisect, Conventional Commits |
| 01-06 Domain & Hosting | Domain Registrar, DNS Records, SSL/TLS Certificates, CDN, Reverse Proxy |

**Project:** Personal Portfolio with Git Workflow (Fork → PR → Review → Merge)

---

## 📚 Module 02 — HTML5

| Sub-Module | Topics |
|------------|--------|
| 02-01 Fundamentals | Document Structure, Semantic Elements, Metadata, SEO, Open Graph |
| 02-02 Forms | Input Types, Validation, ARIA, File Uploads, FormData API |
| 02-03 Multimedia | Audio, Video, Canvas, SVG, iframe, Picture, Source |
| 02-04 Modern APIs | Web Components, Shadow DOM, Templates, Custom Elements, Web Storage, Drag & Drop |
| 02-05 Accessibility | WCAG 2.2, ARIA Roles, Keyboard Nav, Screen Readers, Focus Management |
| 02-06 PWA Basics | Manifest, Service Workers, Offline, Install Prompt |

**Project:** Accessible Multi-Page Website + PWA

---

## 📚 Module 03 — CSS3

| Sub-Module | Topics |
|------------|--------|
| 03-01 Fundamentals | Selectors, Specificity, Box Model, Units, Variables, Cascade, Inheritance |
| 03-02 Layout | Flexbox, Grid, Positioning, Multi-column, Container Queries, Subgrid |
| 03-03 Responsive | Mobile-First, Media Queries, Fluid Typography, Clamp, Container Units |
| 03-04 Modern CSS | Nesting, `:has()`, `:is()`, `:where()`, Layers, Logical Properties, `aspect-ratio`, `accent-color` |
| 03-05 Architecture | BEM, Tailwind, CSS Modules, CSS-in-JS, Atomic CSS |
| 03-06 Animation | Transitions, Keyframes, Transform 3D, Scroll-Driven, View Transitions |
| 03-07 Advanced | CSS Houdini, Paint API, Scroll Snap, Custom Properties, `color-mix()` |

**Project:** Responsive Admin Dashboard with Dark Mode + Animations

---

## 📚 Module 04 — JavaScript

| Sub-Module | Topics |
|------------|--------|
| 04-01 Fundamentals | Variables, Data Types, Coercion, Operators, Control Flow, Strict Mode |
| 04-02 Functions | Declarations, Arrow, Closures, IIFE, HOF, Currying, Memoization |
| 04-03 Objects | Creation Patterns, Prototype Chain, Classes, Getters/Setters, Symbol, WeakMap/WeakSet |
| 04-04 Arrays | map/filter/reduce, Destructuring, Spread/Rest, Iterators, Generators |
| 04-05 Modern JS | Template Literals, Modules, Optional Chaining, Nullish Coalescing, Top-Level Await |
| 04-06 Async | Event Loop, Callbacks, Promises, async/await, Combinators, AbortController |
| 04-07 DOM | Selection, Traversal, Events, Delegation, Forms, MutationObserver |
| 04-08 Browser APIs | Fetch, Storage, IndexedDB, Web Workers, IntersectionObserver, ResizeObserver, Geolocation, Clipboard |
| 04-09 Meta Programming | Proxy, Reflect, Symbol, Decorators |
| 04-10 Error Handling | try/catch, Custom Errors, Global Handlers, Error Boundaries |
| 04-11 Memory | Garbage Collection, Memory Leaks, Heap Snapshots |

**Project:** Task Management SPA (Vanilla JS)

---

## 📚 Module 05 — TypeScript

| Sub-Module | Topics |
|------------|--------|
| 05-01 Fundamentals | Type System, Inference, Interfaces vs Types, Enums, Tuples, `any` vs `unknown` |
| 05-02 Advanced Types | Union, Intersection, Generics, Conditional, Mapped, Template Literal, Discriminated Unions |
| 05-03 Utility Types | Partial, Required, Pick, Omit, Record, Readonly, Exclude, Extract, ReturnType |
| 05-04 TypeScript + React | Props, Hooks, Events, Context, Generic Components |
| 05-05 Tooling | tsconfig, Strict Mode, Declaration Files, Type Guards, `satisfies`, `const` assertions |
| 05-06 Advanced Patterns | Branded Types, Builder Types, Type-Level Programming |

**Project:** Type-Safe API Client Library

---

## 📚 Module 06 — React

| Sub-Module | Topics |
|------------|--------|
| 06-01 Fundamentals | Architecture, JSX, Components, Props, State, Lifecycle |
| 06-02 Hooks | useState, useEffect, useContext, useReducer, useRef, useMemo, useCallback, useLayoutEffect, useId, useTransition, useDeferredValue, useSyncExternalStore, Custom Hooks |
| 06-03 Patterns | Compound, Render Props, HOC, Controlled/Uncontrolled, Composition, Slots |
| 06-04 State Management | Local, Context, Redux Toolkit, RTK Query, Zustand, TanStack Query, Jotai |
| 06-05 Routing | React Router v7, Nested, Dynamic, Protected, Data Loaders, Lazy |
| 06-06 Forms | Controlled, React Hook Form, Zod, File Uploads, Multi-step |
| 06-07 API | Fetch, Axios, Error Handling, Cancellation, Optimistic Updates, Infinite Queries |
| 06-08 Performance | React.memo, useMemo/useCallback, Code Splitting, Virtualization, Profiler, Concurrent Features |
| 06-09 Testing | Jest, RTL, Hooks Testing, MSW, Integration Tests |
| 06-10 Production | Error Boundaries, Suspense, RSC, Portals, Build Optimization |
| 06-11 Advanced | Server Components, Streaming, Suspense Boundaries, Transitions |
| 06-12 Animation | Framer Motion, React Spring, Layout Animations |

**Project:** Enterprise React Admin Portal (JWT, RBAC, Charts, Realtime)

---

## 📚 Module 07 — Next.js

| Sub-Module | Topics |
|------------|--------|
| 07-01 Fundamentals | App Router, Layouts, Server vs Client Components, File-Based Routing |
| 07-02 Data | Server Components, Server Actions, Route Handlers, Caching, Revalidation, ISR |
| 07-03 Advanced | Middleware, Dynamic, Parallel, Intercepting Routes, Streaming, PPR |
| 07-04 Auth | NextAuth.js, Sessions, Protected Routes, OAuth |
| 07-05 Optimization | Image, Font, Metadata API, SEO, Edge Runtime |

**Project:** Full-Stack Blog with CMS

---

## 📚 Module 08 — Node.js

| Sub-Module | Topics |
|------------|--------|
| 08-01 Fundamentals | Architecture, V8, Event Loop, Non-Blocking I/O, npm, package.json |
| 08-02 Core Modules | fs, path, os, http, https, events, stream, crypto, buffer, worker_threads, child_process |
| 08-03 Async | Callbacks, Promises, async/await, EventEmitter, Streams (Readable/Writable/Transform) |
| 08-04 APIs | File System, HTTP Server, Env Vars, Process, Clustering, Signal Handling |
| 08-05 Performance | Profiling, Diagnostics, Memory Leaks, perf_hooks |

**Project:** CLI Tool & HTTP Server

---

## 📚 Module 09 — Express.js

| Sub-Module | Topics |
|------------|--------|
| 09-01 Fundamentals | Setup, Routing, Middleware, Error Handling, Template Engines |
| 09-02 REST | Methods, Status Codes, Content Negotiation, API Versioning |
| 09-03 Architecture | MVC, Routes → Controllers → Services → Repositories, DTOs, Validation |
| 09-04 Security | JWT, bcrypt, OAuth2, CORS, Helmet, Rate Limiting, Sanitization |
| 09-05 Advanced | Multer, Nodemailer, Socket.io, Cron, Winston/Pino, Swagger |

**Project:** Production REST API with Auth

---

## 📚 Module 10 — MongoDB

| Sub-Module | Topics |
|------------|--------|
| 10-01 Fundamentals | NoSQL, Documents, Collections, BSON, Shell, CRUD |
| 10-02 Querying | Operators, Projection, Sort, Pagination, Aggregation, Map-Reduce |
| 10-03 Modeling | Embedded vs Referenced, Patterns, Relationships, Denormalization |
| 10-04 Indexing | Types, Compound, Text, Geospatial, TTL, Explain |
| 10-05 Mongoose | Schemas, Models, Validation, Middleware, Population, Virtuals |
| 10-06 Advanced | ACID Transactions, Replica Sets, Sharding, Change Streams, Time Series |

**Project:** E-Commerce Backend (Node + MongoDB)

---

## 📚 Module 11 — Core Java

| Sub-Module | Topics |
|------------|--------|
| 11-01 Fundamentals | JDK/JRE/JVM, Variables, Types, Operators, Control Flow, Arrays, var |
| 11-02 OOP | Classes, Objects, Encapsulation, Inheritance, Polymorphism, Abstraction, Interfaces |
| 11-03 Advanced OOP | Inner Classes, Static, Final, Packages, Access Modifiers, Records, Sealed Classes, Pattern Matching |
| 11-04 Exceptions | Hierarchy, Checked/Unchecked, Custom, try-with-resources, Multi-catch |
| 11-05 Generics | Classes, Methods, Bounded Types, Wildcards, Type Erasure |
| 11-06 Collections | List, Set, Map, Queue, Deque, Comparable/Comparator, Concurrent Collections |
| 11-07 Functional | Lambda, Functional Interfaces, Method Refs, Streams, Optional |
| 11-08 Concurrency | Threads, Runnable, Callable, Synchronization, Locks, ExecutorService, CompletableFuture, Atomic, Virtual Threads, Structured Concurrency |
| 11-09 I/O & NIO | File I/O, BufferedReader/Writer, Serialization, NIO Channels, Path/Files |
| 11-10 JVM | Memory Model, GC (G1, ZGC), JIT, JVM Tuning, JMX |
| 11-11 Modules (JPMS) | module-info, Requires, Exports |
| 11-12 New Language Features | Text Blocks, Switch Expressions, Records, Sealed Classes |

**Project:** Banking System with Concurrency

---

## 📚 Module 12 — Data Structures & Algorithms

| Sub-Module | Topics |
|------------|--------|
| 12-01 Complexity | Big O, Time/Space, Amortized |
| 12-02 Arrays & Strings | Two Pointers, Sliding Window, Prefix Sum, Kadane, String Manipulation |
| 12-03 Linked Lists | Singly, Doubly, Circular, Fast/Slow, Reversal |
| 12-04 Stacks & Queues | Stack, Queue, Deque, Monotonic Stack, Priority Queue |
| 12-05 Hashing | Hash Tables, Collision, HashMap/HashSet, Frequency |
| 12-06 Trees | Binary, BST, Traversals, AVL, Red-Black, Segment, Fenwick, Trie |
| 12-07 Heaps | Min/Max, Heapify, Heap Sort, Top-K |
| 12-08 Graphs | Representation, BFS, DFS, Topological, Dijkstra, Bellman-Ford, Floyd-Warshall, MST, Union-Find |
| 12-09 Recursion | Patterns, Subsets, Permutations, Combinations, N-Queens, Sudoku |
| 12-10 DP | Memoization, Tabulation, 1D/2D, Knapsack, LCS, LIS, Matrix Chain, DP on Trees |
| 12-11 Advanced | Bit Manipulation, Greedy, Divide & Conquer, Intervals, Segment Trees, Sqrt Decomposition |
| 12-12 Problem Patterns | Sliding Window, Two Pointers, Fast/Slow, Merge Intervals, Cyclic Sort, Top-K, K-way Merge |

**Practice:** 300+ LeetCode Problems

---

## 📚 Module 13 — Advanced Java (J2EE)

| Sub-Module | Topics |
|------------|--------|
| 13-01 JDBC | Architecture, DriverManager, Connection Pooling, PreparedStatement, ResultSet, Batch, Transactions |
| 13-02 Servlets | Lifecycle, Request/Response, Sessions, Cookies, Filters, Listeners, ServletContext |
| 13-03 JSP | Lifecycle, Scriptlets, EL, JSTL, Custom Tags |
| 13-04 MVC | Model, View, Controller, Request Flow |

**Project:** MVC Web Application (Servlet + JSP + JDBC)

---

## 📚 Module 14 — SQL & Relational Databases

| Sub-Module | Topics |
|------------|--------|
| 14-01 Fundamentals | Concepts, Tables, Rows, Columns, Keys, Constraints |
| 14-02 CRUD | SELECT, INSERT, UPDATE, DELETE, UPSERT, MERGE |
| 14-03 Querying | WHERE, ORDER BY, GROUP BY, HAVING, DISTINCT, LIMIT/OFFSET |
| 14-04 Joins | INNER, LEFT/RIGHT, FULL OUTER, CROSS, Self |
| 14-05 Advanced | Subqueries, CTEs, Window Functions, Views, Materialized Views, Stored Procedures, Triggers |
| 14-06 Design | Normalization (1NF-BCNF), ER Diagrams, Relationships, Denormalization |
| 14-07 Transactions | ACID, COMMIT/ROLLBACK, Isolation Levels, Deadlocks |
| 14-08 Performance | Indexes, Query Optimization, EXPLAIN, Partitioning, Connection Pooling |
| 14-09 PostgreSQL | JSON/JSONB, Arrays, Full-Text Search, Extensions, Logical Replication |

**Project:** Enterprise HR Database

---

## 📚 Module 15 — Hibernate & JPA

| Sub-Module | Topics |
|------------|--------|
| 15-01 ORM | Concepts, Architecture, Session/SessionFactory, Entity Lifecycle |
| 15-02 Mapping | @Entity, @Table, @Id, @GeneratedValue, @Column, @Transient, @Embeddable |
| 15-03 Relationships | @OneToOne, @OneToMany, @ManyToOne, @ManyToMany, Cascade, Fetch |
| 15-04 Querying | HQL, JPQL, Criteria API, Native, Named Queries |
| 15-05 Advanced | Caching (1st/2nd), Lazy Loading, Fetch Strategies, Batch, Interceptors, Auditing |
| 15-06 Performance | N+1, Fetch Joins, Entity Graphs, Projections, Batching |

**Project:** Employee Management System

---

## 📚 Module 16 — Spring Framework

| Sub-Module | Topics |
|------------|--------|
| 16-01 Core | IoC, DI, Beans, Scopes, ApplicationContext, Bean Lifecycle |
| 16-02 Configuration | XML, Java Config, Annotations, Component Scanning, Profiles |
| 16-03 AOP | Aspect, Advice, Pointcuts, Join Points, Proxies |
| 16-04 Data Access | Spring JDBC, Transaction Management, @Transactional, ORM Integration |
| 16-05 Events | ApplicationEvent, @EventListener, Async Events |
| 16-06 Scheduling | @Scheduled, TaskScheduler, Quartz |

**Project:** Spring Core Application

---

## 📚 Module 17 — Spring MVC

| Sub-Module | Topics |
|------------|--------|
| 17-01 Architecture | DispatcherServlet, Handler Mapping, View Resolver, Request Flow |
| 17-02 Controllers | @Controller, @RestController, @RequestMapping, @GetMapping, @PostMapping, @PathVariable, @RequestParam, @RequestBody |
| 17-03 Validation | Bean Validation, @Valid, BindingResult, Custom Validators |
| 17-04 Exception Handling | @ExceptionHandler, @ControllerAdvice, ResponseEntity |
| 17-05 REST | Principles, Methods, Status Codes, Content Negotiation, HATEOAS |

**Project:** Spring MVC REST API

---

## 📚 Module 18 — Spring Boot

| Sub-Module | Topics |
|------------|--------|
| 18-01 Fundamentals | Auto-Configuration, Starters, Embedded Server, CLI |
| 18-02 Config | application.properties/yml, Profiles, @ConfigurationProperties, Env Vars |
| 18-03 REST | Controllers, DTOs, Validation, Exception Handling, HATEOAS |
| 18-04 Production | Actuator, Logging (Logback), Health, Metrics, Graceful Shutdown |
| 18-05 Docs | OpenAPI 3, Swagger, SpringDoc |
| 18-06 Testing | @SpringBootTest, @WebMvcTest, @DataJpaTest, MockMvc |
| 18-07 Advanced | DevTools, Native Image (GraalVM), Virtual Threads, AOT |

**Project:** Production-Ready REST API

---

## 📚 Module 19 — Spring Data JPA

| Sub-Module | Topics |
|------------|--------|
| 19-01 Fundamentals | EntityManager, Persistence Context, Entity States |
| 19-02 Repositories | JpaRepository, CrudRepository, PagingAndSorting, Derived Queries, @Query |
| 19-03 Relationships | All Mappings, Cascade, Orphan Removal |
| 19-04 Advanced | Specifications, Query by Example, Projections, Pagination, Sorting |
| 19-05 Performance | Lazy vs Eager, Fetch Joins, N+1, Entity Graphs, Batch |
| 19-06 Auditing | @CreatedDate, @LastModifiedDate, @CreatedBy |
| 19-07 Soft Delete | @SQLDelete, @Where |

**Project:** Enterprise Backend with JPA

---

## 📚 Module 20 — Spring Security & JWT

| Sub-Module | Topics |
|------------|--------|
| 20-01 Fundamentals | AuthN vs AuthZ, Filter Chain, SecurityContext |
| 20-02 Authentication | UserDetailsService, PasswordEncoder, AuthenticationManager, Provider |
| 20-03 JWT | Structure, Generation, Validation, Filter, Refresh Tokens, Stateless |
| 20-04 Authorization | Roles, Authorities, Method Security, @PreAuthorize, RBAC, ABAC |
| 20-05 OAuth2 & OIDC | Flows, Resource Server, Social Login, Keycloak |
| 20-06 Best Practices | Hashing, CORS, CSRF, Headers, Rate Limiting, mTLS |

**Project:** JWT-Secured Enterprise API

---

## 📚 Module 21 — Full Stack Integration

| Layer | Technologies |
|-------|-------------|
| Frontend | React + TS, Redux Toolkit, React Router, RHF, Axios Interceptors |
| Backend | Spring Boot, Security, JPA, JWT, Validation |
| Integration | REST, Auth Flow, Error Handling, CORS, Pagination, File Upload, Realtime |

**Project:** Full Stack Enterprise Management Portal (Auth, Employee/Client/Project Mgmt, Kanban, Dashboard, RBAC, Realtime)

---

## 📚 Module 22 — Testing

| Sub-Module | Topics |
|------------|--------|
| 22-01 Unit (Java) | JUnit 5, Assertions, Lifecycle, Parameterized, Test Doubles |
| 22-02 Mocking | Mockito, Mocks/Spies/Stubs, Matchers, Verification |
| 22-03 Spring | @SpringBootTest, @WebMvcTest, @DataJpaTest, MockMvc, TestRestTemplate |
| 22-04 Integration | Testcontainers, PostgreSQL, Kafka, MongoDB |
| 22-05 Frontend | Jest, RTL, User Event, MSW |
| 22-06 E2E | Playwright, Cypress, POM |
| 22-07 API | Postman, REST Assured, Newman |
| 22-08 Contract | Pact, Spring Cloud Contract |
| 22-09 Performance | JMeter, Gatling, k6 |
| 22-10 Best Practices | AAA, Isolation, Coverage, Mutation Testing (PIT) |

**Project:** Fully Tested Application (Coverage > 85%)

---

## 📚 Module 23 — WebSocket & Real-Time

| Sub-Module | Topics |
|------------|--------|
| 23-01 Fundamentals | HTTP vs WS, Lifecycle, Frames |
| 23-02 Spring WS | Config, STOMP, Broker, Topics, @MessageMapping |
| 23-03 Security | Auth, JWT, Authorization |
| 23-04 React | Client, STOMP.js, Realtime State, Reconnection |
| 23-05 SSE | SSE vs WS, Spring SSE, Use Cases |
| 23-06 Scale | Redis Pub/Sub, Broker Relay |

**Project:** Real-Time Chat & Notifications

---

## 📚 Module 24 — Apache Kafka

| Sub-Module | Topics |
|------------|--------|
| 24-01 Fundamentals | EDA, Brokers, Topics, Partitions, Offsets, Consumer Groups |
| 24-02 Producers/Consumers | API, Serialization, Deserialization, Acks |
| 24-03 Spring Kafka | KafkaTemplate, @KafkaListener, Error Handling, Retry, DLT |
| 24-04 Advanced | Partitioning, Ordering, Exactly-Once, Transactions, Kafka Streams |
| 24-05 Ecosystem | Kafka Connect, Schema Registry, ksqlDB |
| 24-06 Patterns | Event Sourcing, CQRS, Saga, Outbox |

**Project:** Event-Driven Order Processing

---

## 📚 Module 25 — RabbitMQ & Message Brokers

| Sub-Module | Topics |
|------------|--------|
| 25-01 Fundamentals | AMQP, Exchanges, Queues, Bindings |
| 25-02 Patterns | Work Queues, Pub/Sub, Routing, Topics, RPC |
| 25-03 Spring AMQP | RabbitTemplate, @RabbitListener |
| 25-04 Reliability | Acks, Nacks, Dead Letter, Idempotency |

**Project:** Task Queue System

---

## 📚 Module 26 — Redis & Caching

| Sub-Module | Topics |
|------------|--------|
| 26-01 Fundamentals | Why, Cache-Aside, Read/Write-Through, Write-Behind |
| 26-02 Redis | Data Structures, Commands, Persistence, Pub/Sub, Streams, Lua |
| 26-03 Spring Cache | @Cacheable, @CacheEvict, @CachePut, CacheManager |
| 26-04 Advanced | TTL, Invalidation, Distributed, Stampede, Redis Cluster |

**Project:** High-Performance Product Catalog

---

## 📚 Module 27 — Elasticsearch

| Sub-Module | Topics |
|------------|--------|
| 27-01 Fundamentals | Index, Document, Mapping, Analyzers |
| 27-02 Querying | Match, Term, Bool, Range, Fuzzy, Aggregations |
| 27-03 Spring Data | Repositories, Template, Criteria |
| 27-04 Advanced | Sharding, Replicas, ILM, Snapshots |

**Project:** Full-Text Search API

---

## 📚 Module 28 — Design Patterns (Complete Catalog)

| Sub-Module | Topics |
|------------|--------|
| 28-01 Creational | Singleton, Factory Method, Abstract Factory, Builder, Prototype, Object Pool |
| 28-02 Structural | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| 28-03 Behavioral | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |
| 28-04 Architectural | MVC, MVP, MVVM, Layered, Microkernel, SOA, Event-Driven, CQRS, Event Sourcing, Saga, Sidecar, Strangler Fig, BFF |
| 28-05 Enterprise | Repository, Unit of Work, Data Mapper, Active Record, Identity Map, Lazy Load, DTO, Value Object, Null Object, Specification |
| 28-06 Concurrency | Producer-Consumer, Reader-Writer, Thread Pool, Future, Actor, Reactor, Proactor |
| 28-07 Cloud | Circuit Breaker, Retry, Bulkhead, Rate Limiter, Timeout, Cache-Aside, Ambassador, Sidecar |
| 28-08 Anti-Patterns | God Object, Spaghetti Code, Big Ball of Mud, Golden Hammer, Premature Optimization |

**Project:** Design Patterns Implementation (Java + Spring + React)

---

## 📚 Module 29 — Software Design Principles

| Sub-Module | Topics |
|------------|--------|
| 29-01 SOLID | SRP, OCP, LSP, ISP, DIP |
| 29-02 Other Principles | DRY, KISS, YAGNI, SoC, Composition over Inheritance, Law of Demeter, Principle of Least Astonishment |
| 29-03 GRASP | Information Expert, Creator, Controller, Low Coupling, High Cohesion, Polymorphism, Pure Fabrication, Indirection, Protected Variations |
| 29-04 Code Quality | Clean Code, Naming, Functions, Comments, Formatting, Refactoring |
| 29-05 Code Smells | Long Method, God Class, Feature Envy, Duplicate Code, Dead Code |

**Project:** Refactoring Legacy Codebase

---

## 📚 Module 30 — Clean Architecture

| Sub-Module | Topics |
|------------|--------|
| 30-01 Concepts | SoC, Dependency Rule, Layers, Boundaries |
| 30-02 Structure | domain, application, infrastructure, interface |
| 30-03 Use Cases | Input/Output Ports, Interactors, DTOs |
| 30-04 Benefits | Testability, Maintainability, Framework Independence, Low Coupling |

**Project:** Clean Architecture Spring Boot App

---

## 📚 Module 31 — Hexagonal Architecture

| Sub-Module | Topics |
|------------|--------|
| 31-01 Concepts | Ports & Adapters, Domain Core, App Services |
| 31-02 Ports | Input (Use Cases), Output (Repos, Messaging) |
| 31-03 Adapters | REST, Database, Kafka, External API |
| 31-04 Testing | Mock Adapters, In-Memory Adapters |

**Project:** Hexagonal E-Commerce Backend

---

## 📚 Module 32 — Domain-Driven Design

| Sub-Module | Topics |
|------------|--------|
| 32-01 Strategic | Ubiquitous Language, Bounded Contexts, Context Mapping, Core/Supporting/Generic Domains |
| 32-02 Tactical | Entities, Value Objects, Aggregates, Domain Events, Repos, Factories, Domain Services |
| 32-03 Patterns | Aggregate Root, ACL, Repository, Specification, Event Sourcing |
| 32-04 Modeling | Event Storming, Domain Storytelling, Context Mapping Diagrams |

**Project:** DDD-Based Order Management

---

## 📚 Module 33 — System Design (Full Module)

| Sub-Module | Topics |
|------------|--------|
| 33-01 Fundamentals | Scalability, Availability, Reliability, Latency vs Throughput, Vertical vs Horizontal Scaling |
| 33-02 Load Balancing | L4 vs L7, Algorithms (Round Robin, Least Conn, IP Hash, Consistent Hash), HAProxy, Nginx, AWS ALB/NLB |
| 33-03 Caching | Client, CDN, Reverse Proxy, Application, Database; Cache Strategies, Eviction (LRU, LFU, FIFO) |
| 33-04 Databases | SQL vs NoSQL, Replication, Sharding, Partitioning, CAP, PACELC, Indexing, Denormalization |
| 33-05 Consistency | Strong, Eventual, Causal, Read-Your-Writes, Monotonic Reads |
| 33-06 Distributed Systems | Consensus (Raft, Paxos), Leader Election, Distributed Locking, Idempotency, 2PC |
| 33-07 Messaging | Queues, Pub/Sub, Kafka, RabbitMQ, Delivery Guarantees (At-Least-Once, Exactly-Once) |
| 33-08 Storage | Object (S3), Block (EBS), File (EFS), Distributed FS (HDFS) |
| 33-09 CDN & Edge | CDN, Edge Computing, Geo-Distribution, Anycast |
| 33-10 Rate Limiting | Token Bucket, Leaky Bucket, Fixed Window, Sliding Window, Distributed |
| 33-11 API Design | REST, GraphQL, gRPC, Pagination, Versioning, Idempotency |
| 33-12 Observability | Logging, Metrics, Tracing, Alerting, SLI/SLO/SLA |
| 33-13 Case Studies | URL Shortener, Twitter, Instagram, WhatsApp, Netflix, Uber, YouTube, Dropbox, Rate Limiter, Chat, Notification, Autocomplete, Web Crawler, Payment |
| 33-14 Interview Framework | Requirements, Estimation, High-Level Design, Deep Dive, Bottlenecks, Trade-offs |

**Project:** Design 5 Real-World Systems (Document + Diagrams + Trade-offs)

---

## 📚 Module 34 — Microservices

| Sub-Module | Topics |
|------------|--------|
| 34-01 Fundamentals | Monolith vs Modular vs Microservices, Boundaries, Decomposition |
| 34-02 Discovery | Eureka, Consul, Registration |
| 34-03 API Gateway | Spring Cloud Gateway, Routing, Filters, Rate Limiting |
| 34-04 Config | Spring Cloud Config, Centralized, Refresh |
| 34-05 Communication | REST, gRPC, Kafka, RabbitMQ, OpenFeign |
| 34-06 Resilience | Circuit Breaker, Retry, Timeout, Bulkhead, Fallback |
| 34-07 Transactions | Saga, Choreography, Orchestration, Eventual Consistency |
| 34-08 Observability | Tracing (Zipkin/Jaeger), Correlation IDs, ELK |
| 34-09 Service Mesh | Istio, Linkerd, Sidecar, mTLS |
| 34-10 Deployment | Blue-Green, Canary, Rolling |

**Project:** Enterprise Microservices Platform

---

## 📚 Module 35 — Distributed Systems

| Sub-Module | Topics |
|------------|--------|
| 35-01 Fundamentals | Scalability, Availability, Reliability, Fault Tolerance |
| 35-02 CAP | CAP, PACELC |
| 35-03 Consistency | Strong, Eventual, Causal |
| 35-04 Patterns | Idempotency, Distributed Locking, Leader Election, Rate Limiting, Circuit Breaker |
| 35-05 Reliability | Retry + Backoff, DLQ, Health Checks, Graceful Shutdown |
| 35-06 Consensus | Raft, Paxos (concepts) |
| 35-07 Clocks | Lamport, Vector Clocks, Hybrid Logical Clocks |

---

## 📚 Module 36 — API Design

| Sub-Module | Topics |
|------------|--------|
| 36-01 REST | Resource URLs, Methods, Status, Pagination, Filtering, Sorting |
| 36-02 Standards | DTOs, Versioning, Error Structure, Idempotency Keys, Rate Limit Headers |
| 36-03 GraphQL | Schema, Queries, Mutations, Resolvers, DataLoader, Subscriptions |
| 36-04 gRPC | Protobuf, Services, Streaming, Interceptors |
| 36-05 Docs | OpenAPI 3.0, Swagger, API Blueprint |
| 36-06 Security | API Keys, OAuth2, JWT, mTLS, HMAC |

**Project:** Well-Designed Public API (REST + GraphQL + gRPC)

---

## 📚 Module 37 — Docker

| Sub-Module | Topics |
|------------|--------|
| 37-01 Fundamentals | Containers vs VMs, Images, Docker Hub, Dockerfile |
| 37-02 Best Practices | Multi-Stage, Caching, .dockerignore, Security, Distroless |
| 37-03 Compose | Services, Networks, Volumes, Env Vars |
| 37-04 For Java/Node | JVM Containerization, Node, Health Checks, Jib, Buildpacks |

**Project:** Containerized Full Stack App

---

## 📚 Module 38 — Kubernetes

| Sub-Module | Topics |
|------------|--------|
| 38-01 Fundamentals | Architecture, Pods, Services, Deployments, Namespaces |
| 38-02 Config | ConfigMaps, Secrets, Env Vars |
| 38-03 Networking | ClusterIP, NodePort, LoadBalancer, Ingress, Network Policies |
| 38-04 Storage | Volumes, PV, PVC, StorageClass |
| 38-05 Advanced | Helm, HPA, Rolling Updates, Resource Limits, Operators, Service Mesh |
| 38-06 Security | RBAC, Service Accounts, Pod Security, Secrets |

**Project:** Kubernetes-Deployed Microservices

---

## 📚 Module 39 — CI/CD & GitOps

| Sub-Module | Topics |
|------------|--------|
| 39-01 Fundamentals | CI, CD, CD (Deployment) |
| 39-02 GitHub Actions | Workflows, Jobs, Secrets, Matrix, Reusable |
| 39-03 Jenkins | Pipelines, Jenkinsfile, Plugins |
| 39-04 Build Tools | Maven, Gradle, npm/yarn, pnpm |
| 39-05 GitOps | ArgoCD, Flux, Declarative Deployments |
| 39-06 Strategies | Blue-Green, Canary, Rolling, Feature Flags |

**Project:** Complete CI/CD Pipeline with ArgoCD

---

## 📚 Module 40 — Cloud (AWS)

| Sub-Module | Topics |
|------------|--------|
| 40-01 Fundamentals | IaaS/PaaS/SaaS, Regions, AZs |
| 40-02 Compute | EC2, ECS, EKS, Lambda, Fargate |
| 40-03 Storage | S3, EBS, EFS, Glacier |
| 40-04 Database | RDS, Aurora, DynamoDB, ElastiCache |
| 40-05 Networking | VPC, Subnets, SGs, Route 53, ALB/NLB |
| 40-06 DevOps | CodePipeline, CodeBuild, CodeDeploy, CloudFormation |
| 40-07 IaC | Terraform, Pulumi, CDK |
| 40-08 Serverless | Lambda, API Gateway, Step Functions, SAM |

**Project:** Cloud-Deployed Application

---

## 📚 Module 41 — Observability

| Sub-Module | Topics |
|------------|--------|
| 41-01 Logging | Structured, Levels, ELK, Loki |
| 41-02 Metrics | Prometheus, Grafana, Micrometer, Custom |
| 41-03 Tracing | OpenTelemetry, Jaeger, Zipkin |
| 41-04 Alerting | AlertManager, PagerDuty, Slack |
| 41-05 SLO/SLI/SLA | Error Budgets, Golden Signals |

**Project:** Fully Observable Application

---

## 📚 Module 42 — Performance Engineering

| Sub-Module | Topics |
|------------|--------|
| 42-01 Profiling | JProfiler, VisualVM, async-profiler, Chrome DevTools |
| 42-02 JVM Tuning | Heap, GC, JIT, Flags |
| 42-03 Database | Query Plans, Indexes, Partitioning, Connection Pools |
| 42-04 Load Testing | JMeter, Gatling, k6, Locust |
| 42-05 Frontend | Lighthouse, Core Web Vitals, Bundle Analysis |

**Project:** Performance Audit & Optimization Report

---

## 📚 Module 43 — Application Security (AppSec)

| Sub-Module | Topics |
|------------|--------|
| 43-01 OWASP Top 10 | Injection, Broken Auth, XSS, CSRF, SSRF, etc. |
| 43-02 Secure Coding | Input Validation, Output Encoding, Parameterized Queries |
| 43-03 Secrets | Vault, AWS Secrets Manager, SOPS |
| 43-04 Scanning | SAST, DAST, SCA, SonarQube, Trivy |
| 43-05 Compliance | GDPR, HIPAA basics |
| 43-06 Cryptography | Symmetric, Asymmetric, Hashing, Salting, Key Management |

**Project:** Security Hardening & Penetration Test Report

---

## 📚 Module 44 — AI Integration

| Sub-Module | Topics |
|------------|--------|
| 44-01 LLM Fundamentals | Transformers, Tokenization, Embeddings, Context |
| 44-02 Prompt Engineering | Patterns, Few-Shot, CoT, System Prompts |
| 44-03 Spring AI | ChatClient, EmbeddingClient, Vector Stores, Function Calling |
| 44-04 RAG | Loading, Chunking, Embedding, Search, Context |
| 44-05 Vector DBs | Pinecone, Weaviate, pgvector, Chroma |
| 44-06 Patterns | Function Calling, Agents, Memory, Guardrails |
| 44-07 Advanced | Fine-Tuning, LoRA, MCP, Multi-Agent |
| 44-08 Building | Chatbots, Doc Q&A, Code Assistants, Recommendations |

**Project:** AI-Powered Enterprise Assistant

---

# 🧭 Advanced & Supplementary Modules

> These modules complete the journey from **Full Stack Engineer** to **Senior / Lead / Cloud-AI Engineer**.

---

## 📚 Module 45 — Agile & Project Management

| Sub-Module | Topics |
|------------|--------|
| 45-01 Agile Fundamentals | Agile Manifesto, Values, Principles, Scrum vs Kanban vs XP vs SAFe |
| 45-02 Scrum | Roles (PO, SM, Dev), Ceremonies (Standup, Planning, Review, Retro), Artifacts |
| 45-03 Kanban | Board Design, WIP Limits, Flow Metrics, Cycle Time, Lead Time, Cumulative Flow |
| 45-04 Estimation | Story Points, Planning Poker, T-Shirt Sizing, Velocity, Burndown/Burnup |
| 45-05 Backlog Management | Epics, Stories, Tasks, Acceptance Criteria, DoD, Gherkin (Given-When-Then) |
| 45-06 Tools | Jira, Linear, Trello, Asana, Notion, Confluence |
| 45-07 Roadmapping | Product Roadmap, Release Planning, Milestones, OKRs |
| 45-08 DevOps Culture | Dev + Ops Collaboration, Shift-Left, Blameless Culture |

**Project:** Run a 2-Week Sprint Simulation with Jira + Retrospective

---

## 📚 Module 46 — Engineering Communication & Soft Skills

| Sub-Module | Topics |
|------------|--------|
| 46-01 Technical Writing | README, Docs, API Docs, Runbooks, Playbooks |
| 46-02 ADRs | Context, Decision, Consequences, Status, Superseded |
| 46-03 RFCs | Request for Comments, Design Docs, Peer Review |
| 46-04 Code Review Etiquette | Constructive Feedback, Nit vs Blocking, Review SLAs |
| 46-05 Pair Programming | Driver/Navigator, Mob Programming, Remote Pairing |
| 46-06 Mentoring & Coaching | 1:1s, Feedback Models (SBI), Growth Plans |
| 46-07 Stakeholder Communication | Status Updates, Escalation, Executive Summaries |
| 46-08 Presentations | Tech Talks, Demos, Lightning Talks, Storytelling |
| 46-09 Cross-Cultural Collaboration | Async Communication, Time Zones, Documentation-First |
| 46-10 Negotiation & Conflict | Trade-off Discussions, Priority Alignment, Disagreement Resolution |

**Project:** Write an ADR + RFC + Tech Talk for your Capstone

---

## 📚 Module 47 — Career & Interview Preparation

| Sub-Module | Topics |
|------------|--------|
| 47-01 Resume & Portfolio | ATS-Friendly Resume, GitHub Profile, Personal Site, Project Showcase |
| 47-02 LinkedIn & Networking | Profile Optimization, Cold Outreach, Referrals, Communities |
| 47-03 DSA Interview Prep | Patterns, Mock Interviews, Timed Practice, Company Tagged Problems |
| 47-04 System Design Interview | Framework, Estimation, Diagrams, Trade-offs, Deep Dives |
| 47-05 Backend Interview | Java/Spring, JVM, Concurrency, DB, API, Caching, Messaging |
| 47-06 Frontend Interview | JS/TS, React Internals, Performance, Accessibility, Browser APIs |
| 47-07 Behavioral Interview | STAR Method, Conflict, Leadership, Failure Stories |
| 47-08 Coding Round Strategies | Clarify, Brute Force, Optimize, Test, Complexity |
| 47-09 Take-Home Assignments | Time Management, Documentation, Testing, Clean Code |
| 47-10 Negotiation | Compensation, Levels (L3/L4/L5), Equity, RSU, Sign-On |
| 47-11 Open Source | Finding Projects, Contribution Guide, First PR, Maintainership |
| 47-12 Mock Platforms | Pramp, Interviewing.io, LeetCode Mock, Exponent |

**Project:** Complete 20 Mock Interviews + Publish 3 Open-Source PRs

---

## 📚 Module 48 — Frontend Architecture (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 48-01 Microfrontends | Module Federation, Single-SPA, qiankun, Runtime vs Build-Time Composition |
| 48-02 Monorepo | Nx, Turborepo, pnpm Workspaces, Lerna, Bazel |
| 48-03 Feature-Sliced Design | Layers, Slices, Segments, Public API, Cross-Imports |
| 48-04 Module Boundaries | ESLint Boundaries, Dependency Cruiser, Arch Unit for JS |
| 48-05 Design System Architecture | Tokens, Themes, Headless Components, Radix, shadcn/ui |
| 48-06 i18n / l10n | react-i18next, ICU MessageFormat, RTL Support, Locale Routing |
| 48-07 State Architecture | Server State vs Client State vs URL State vs Form State |
| 48-08 Rendering Strategies | CSR, SSR, SSG, ISR, Streaming SSR, PPR, Edge Rendering |
| 48-09 Frontend Security | CSP, XSS, CSRF, Sanitization, DOMPurify, Secure Cookies |
| 48-10 Web Performance Budget | Bundle Budgets, Lighthouse CI, Core Web Vitals, RUM |

**Project:** Microfrontend Shell with Module Federation + Design System

---

## 📚 Module 49 — Frontend Advanced Tooling

| Sub-Module | Topics |
|------------|--------|
| 49-01 Data Visualization | D3.js, Recharts, Visx, Chart.js, Victory, ECharts |
| 49-02 Storybook | Stories, Args, Controls, Addons, MDX, Chromatic Integration |
| 49-03 Visual Regression | Chromatic, Percy, Loki, BackstopJS |
| 49-04 WebAssembly | Wasm Basics, Rust → Wasm, AssemblyScript, Use Cases |
| 49-05 Web Components | Lit, Stencil, Shadow DOM, Custom Elements, Interop |
| 49-06 Canvas & WebGL | Canvas API, WebGL, Three.js, Babylon.js, PixiJS |
| 49-07 Animation Libraries | Framer Motion, GSAP, Lottie, Rive, React Spring |
| 49-08 PWA Advanced | Workbox, Offline Strategies, Background Sync, Push Notifications |
| 49-09 Accessibility Tooling | axe, Pa11y, Lighthouse A11y, Screen Reader Testing |
| 49-10 Build Analysis | webpack-bundle-analyzer, source-map-explorer, Vite Visualizer |

**Project:** Interactive Analytics Dashboard with D3 + Storybook Docs

---

## 📚 Module 50 — Reactive & Advanced Backend

| Sub-Module | Topics |
|------------|--------|
| 50-01 Reactive Programming | Reactive Streams, Backpressure, Publisher/Subscriber, Marble Diagrams |
| 50-02 Project Reactor | Mono, Flux, Operators, Schedulers, Error Handling |
| 50-03 Spring WebFlux | Router Functions, Functional Endpoints, WebClient, Reactive Security |
| 50-04 R2DBC | Reactive SQL, Connection Pool, Transactions, Repositories |
| 50-05 Spring Batch | Jobs, Steps, Readers, Processors, Writers, Chunking, Partitioning |
| 50-06 Spring Integration | Channels, Adapters, Routers, Transformers, Filters |
| 50-07 Spring Cloud Stream | Binders, Functions, Sources, Sinks, Processors |
| 50-08 Scheduling & Orchestration | Quartz, Camunda, Temporal, Airflow concepts |
| 50-09 Mappers & Utilities | MapStruct, ModelMapper, Lombok, Immutables |
| 50-10 Persistence Alternatives | MyBatis, jOOQ, JDBI, QueryDSL |
| 50-11 Connection Pooling Deep Dive | HikariCP, Tomcat JDBC, C3P0, Tuning |
| 50-12 Caching Advanced | Caffeine, Ehcache, Hazelcast, Redis Cluster |

**Project:** Reactive API with WebFlux + R2DBC + WebClient

---

## 📚 Module 51 — Database Migrations & DevOps

| Sub-Module | Topics |
|------------|--------|
| 51-01 Schema Versioning | Why Migrations, Immutable Changes, Ordering |
| 51-02 Flyway | Migrations, Baselines, Callbacks, Repeatable, Undo |
| 51-03 Liquibase | Changesets, Changes, Rollback, Contexts, Labels |
| 51-04 Migration Strategies | Expand-Contract, Backward-Compatible Changes, Zero-Downtime |
| 51-05 Test Data | Testcontainers, Faker, Data Faker, Snapshots |
| 51-06 Rollback Strategies | Forward-Only, Feature Flags, Blue-Green DB |
| 51-07 Multi-Environment | Dev, Test, Staging, Prod, DR |
| 51-08 Backup & Restore | pg_dump, mysqldump, Snapshots, PITR |

**Project:** Zero-Downtime DB Migration with Flyway + Testcontainers

---

## 📚 Module 52 — Database Advanced (DBA-Level)

| Sub-Module | Topics |
|------------|--------|
| 52-01 Replication | Master-Slave, Master-Master, Logical, Physical, Streaming |
| 52-02 Sharding | Range, Hash, Directory, Geo, Application vs DB-Level |
| 52-03 Partitioning | Range, List, Hash, Composite, Partition Pruning |
| 52-04 Backup & Recovery | Full, Incremental, Differential, PITR, WAL, Binlog |
| 52-05 Disaster Recovery | RPO, RTO, Multi-Region, Failover, Chaos Drills |
| 52-06 Connection Pooling | PgBouncer, ProxySQL, HikariCP, Pool Sizing |
| 52-07 Query Tuning | EXPLAIN ANALYZE, Index Advisor, Statistics, VACUUM |
| 52-08 High Availability | Patroni, Galera, PostgreSQL HA, MySQL Group Replication |
| 52-09 NoSQL Advanced | MongoDB Sharding, Cassandra, DynamoDB, ScyllaDB |
| 52-10 Data Warehousing | Star Schema, Snowflake, Redshift, BigQuery, ClickHouse |

**Project:** Multi-Region PostgreSQL Setup with Failover Drill

---

## 📚 Module 53 — Multi-Tenancy

| Sub-Module | Topics |
|------------|--------|
| 53-01 Fundamentals | SaaS Models, Tenant Isolation, Noisy Neighbor |
| 53-02 Isolation Strategies | Shared DB / Shared Schema, Shared DB / Separate Schema, Separate DB |
| 53-03 Row-Level Security | PostgreSQL RLS, Policies, Tenant Context |
| 53-04 Tenant Resolution | Subdomain, Header, JWT Claim, Path |
| 53-05 Data Partitioning | Per-Tenant Partitions, Sharding by Tenant |
| 53-06 Caching per Tenant | Namespaced Keys, Redis DBs, Cache Isolation |
| 53-07 Billing & Metering | Usage Tracking, Tiered Plans, Stripe Metering |
| 53-08 Tenant Onboarding | Provisioning, Migrations, Seeding, Offboarding |
| 53-09 Security | Cross-Tenant Leaks, Testing Isolation, Auditing |

**Project:** Multi-Tenant SaaS with RLS + Tenant-Aware Caching

---

## 📚 Module 54 — SRE & Incident Management

| Sub-Module | Topics |
|------------|--------|
| 54-01 SRE Fundamentals | SLO, SLI, SLA, Error Budgets, Toil Reduction |
| 54-02 Monitoring vs Observability | Metrics, Logs, Traces, Events, Profiles |
| 54-03 Incident Response | Severity Levels, Roles (IC, Comms), Escalation |
| 54-04 Runbooks & Playbooks | On-Call Guides, Standard Operating Procedures |
| 54-05 Postmortems | Blameless, Timeline, Root Cause, Action Items, 5 Whys |
| 54-06 On-Call Practices | Rotation, Handoff, Alert Fatigue, Paging Policies |
| 54-07 Chaos Engineering | Chaos Monkey, Litmus, Gremlin, Game Days |
| 54-08 Capacity Planning | Load Forecasting, Autoscaling, Headroom |
| 54-09 Reliability Patterns | Retries, Backoff, Timeouts, Circuit Breakers |
| 54-10 Continuous Profiling | Pyroscope, Parca, async-profiler, eBPF |

**Project:** Run a Game Day + Publish a Blameless Postmortem

---

## 📚 Module 55 — DevOps & Platform Engineering (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 55-01 CI Tools Deep Dive | GitHub Actions, GitLab CI, CircleCI, Jenkins, Tekton |
| 55-02 Artifact Repos | Nexus, Artifactory, GitHub Packages, Docker Registry |
| 55-03 Container Registries | ECR, GCR, ACR, Harbor, GHCR |
| 55-04 Kustomize | Overlays, Patches, Bases, Variants |
| 55-05 Policy as Code | OPA, Gatekeeper, Kyverno, Conftest |
| 55-06 Secrets in CI/CD | Sealed Secrets, External Secrets, Vault, SOPS |
| 55-07 Progressive Delivery | Argo Rollouts, Flagger, Feature Flags (Unleash, LaunchDarkly) |
| 55-08 Environment Management | Ephemeral Envs, Preview Envs, Sandbox, Prod Parity |
| 55-09 Platform Engineering | IDPs, Backstage, Golden Paths, Self-Service |
| 55-10 Cost Optimization | FinOps, Rightsizing, Spot Instances, Reserved, Savings Plans |

**Project:** Self-Service Platform with Backstage + ArgoCD + Kustomize

---

## 📚 Module 56 — Cloud Advanced (AWS / GCP / Azure)

| Sub-Module | Topics |
|------------|--------|
| 56-01 AWS Deep Dive | IAM, VPC, Transit Gateway, Direct Connect, Organizations |
| 56-02 AWS Messaging | SQS, SNS, EventBridge, Kinesis, MSK, Step Functions |
| 56-03 AWS Security | KMS, Secrets Manager, WAF, Shield, GuardDuty, Config |
| 56-04 AWS Networking | CloudFront, Route 53, Global Accelerator, PrivateLink |
| 56-05 AWS Containers | ECS, EKS, Fargate, App Runner, ECR |
| 56-06 AWS Serverless | Lambda, API Gateway, DynamoDB, SAM, CDK |
| 56-07 GCP Essentials | GKE, Cloud Run, Pub/Sub, BigQuery, Firestore, Cloud Functions |
| 56-08 Azure Essentials | AKS, Functions, Cosmos DB, Service Bus, App Service |
| 56-09 Multi-Cloud | Portability, Abstraction, Terraform Multi-Provider |
| 56-10 FinOps | Cost Explorer, Budgets, Tagging, Chargeback, Showback |

**Project:** Deploy Same App to AWS + GCP + Azure with Terraform

---

## 📚 Module 57 — Advanced Security & Compliance

| Sub-Module | Topics |
|------------|--------|
| 57-01 Identity Protocols | SAML 2.0, OAuth2, OIDC, SCIM, WS-Federation |
| 57-02 MFA & Passwordless | TOTP, WebAuthn, Passkeys, FIDO2, Magic Links |
| 57-03 Threat Modeling | STRIDE, DREAD, Attack Trees, Data Flow Diagrams |
| 57-04 Secure SDLC | Threat Modeling, Secure Design, Secure Coding, Security Testing |
| 57-05 Secrets Scanning | Gitleaks, TruffleHog, GitGuardian, pre-commit hooks |
| 57-06 OWASP ASVS | Verification Levels, Controls, Testing Guide |
| 57-07 Compliance | GDPR, HIPAA, SOC 2, ISO 27001, PCI DSS, DPDP |
| 57-08 Cryptography Ops | Key Rotation, KMS, HSM, Envelope Encryption |
| 57-09 Supply Chain Security | SBOM, Sigstore, Cosign, SLSA, Dependency Scanning |
| 57-10 API Security | Rate Limiting, Bot Detection, API Gateway WAF, mTLS |
| 57-11 Pentesting Basics | Recon, Enumeration, Exploitation, Reporting |
| 57-12 Zero Trust | BeyondCorp, Identity-Aware Proxy, Microsegmentation |

**Project:** Threat Model + SBOM + Signed Artifacts for Capstone

---

## 📚 Module 58 — Testing (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 58-01 Visual Regression | Chromatic, Percy, BackstopJS, Loki |
| 58-02 Fuzz Testing | AFL, libFuzzer, Jazzer, Property-Based (jqwik, fast-check) |
| 58-03 Soak & Spike | Long-Running Tests, Memory Leaks, Sudden Load |
| 58-04 WireMock / MockServer | Stubs, Record-Playback, Fault Injection |
| 58-05 Test Data Management | Faker, Fixtures, Factories, Anonymization |
| 58-06 Accessibility Testing | axe, Pa11y, WAVE, Screen Readers, WCAG Audits |
| 58-07 Cross-Browser Testing | BrowserStack, Sauce Labs, LambdaTest, Playwright Matrix |
| 58-08 Security Testing | ZAP, Burp Suite, Dependency-Check, Snyk |
| 58-09 Chaos Testing | Litmus, Chaos Mesh, Gremlin, ToxiProxy |
| 58-10 Test Pyramid vs Trophy | Unit, Integration, Contract, E2E, Manual |
| 58-11 Shift-Left & Shift-Right | Pre-Commit, CI Gates, Canary, Synthetic Monitoring |

**Project:** Full Testing Suite (Unit → Contract → E2E → Load → Security)

---

## 📚 Module 59 — Messaging & Streaming (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 59-01 Cloud Messaging | AWS SQS, SNS, EventBridge, GCP Pub/Sub, Azure Service Bus |
| 59-02 Apache Pulsar | Topics, Subscriptions, Multi-Tenancy, Tiered Storage |
| 59-03 ActiveMQ / Artemis | JMS, Queues, Topics, Persistence |
| 59-04 Apache Flink | Stream Processing, Windows, State, Checkpointing |
| 59-05 Spark Streaming | Micro-Batch, Structured Streaming, Kafka Integration |
| 59-06 Debezium (CDC) | Change Data Capture, Connectors, Outbox, Snapshot |
| 59-07 Kafka Connect | Source/Sink Connectors, Transformations, Schema Registry |
| 59-08 Event Mesh | Multi-Cluster Kafka, MirrorMaker, Confluent Replicator |
| 59-09 Backpressure & Flow Control | Reactive Streams, Credit-Based, Buffering |
| 59-10 Dead Letter & Retry | DLQ Design, Retry Topics, Poison Pills |

**Project:** CDC Pipeline with Debezium + Kafka + Flink + Elasticsearch

---

## 📚 Module 60 — Payments, Notifications & Integrations

| Sub-Module | Topics |
|------------|--------|
| 60-01 Payment Gateways | Stripe, Razorpay, PayPal, Adyen, Square |
| 60-02 Payment Flows | One-Time, Subscriptions, Invoices, Refunds, Disputes |
| 60-03 PCI Compliance | SAQ A, Tokenization, Vaulting, 3DS |
| 60-04 Email | SendGrid, SES, Mailgun, Postmark, Templates, DKIM/SPF/DMARC |
| 60-05 SMS | Twilio, SNS, MSG91, OTP Flows, Delivery Receipts |
| 60-06 Push Notifications | FCM, APNs, OneSignal, Topics, Segments |
| 60-07 Webhooks | Design, Signing, Retries, Idempotency, Verification |
| 60-08 Third-Party APIs | OAuth Integration, Rate Limits, Circuit Breakers |
| 60-09 File Storage | S3, Cloudinary, UploadThing, Presigned URLs |
| 60-10 Reporting & Docs | PDF (iText, PDFBox), Excel (POI), JasperReports |

**Project:** Subscription Billing + Multi-Channel Notifications

---

## 📚 Module 61 — Architecture (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 61-01 Onion Architecture | Layers, Dependencies, Domain-Centric |
| 61-02 Vertical Slice Architecture | Feature Folders, CQRS-Aligned, MediatR Pattern |
| 61-03 Modular Monolith | Modules, Boundaries, In-Process Events, Future Split |
| 61-04 CQRS Deep Dive | Command/Query Separation, Read Models, Projections |
| 61-05 Event Sourcing Deep Dive | Event Store, Snapshots, Replay, Projections |
| 61-06 BFF Pattern | Backend for Frontend, GraphQL Gateway, Aggregation |
| 61-07 Strangler Fig | Incremental Migration, Routing, Coexistence |
| 61-08 Sidecar & Ambassador | Service Mesh Sidecars, Cross-Cutting Concerns |
| 61-09 Cell-Based Architecture | Cells, Bulkheads, Blast Radius, Isolation |
| 61-10 Architecture Decision Records | When to Use, Format, Examples |
| 61-11 Fitness Functions | ArchUnit, dependency-cruiser, Automated Guards |
| 61-12 Trade-off Analysis | ATAM, Quality Attributes, Scenarios |

**Project:** Modular Monolith → Microservices Migration Playbook

---

## 📚 Module 62 — AI & LLM (Advanced / Production)

| Sub-Module | Topics |
|------------|--------|
| 62-01 LLMOps | Prompt Versioning, Eval Pipelines, A/B Testing, Monitoring |
| 62-02 RAG Evaluation | Faithfulness, Relevance, Context Precision, RAGAS |
| 62-03 Prompt Security | Prompt Injection, Jailbreaks, Guardrails, PII Redaction |
| 62-04 AI Security | Model Theft, Data Poisoning, Adversarial Inputs |
| 62-05 Multi-Modal | Vision, Audio, Video, Whisper, GPT-4o, Gemini |
| 62-06 Fine-Tuning | LoRA, QLoRA, PEFT, RLHF, DPO basics |
| 62-07 Local Models | Ollama, llama.cpp, vLLM, LM Studio, Quantization |
| 62-08 Cost & Latency | Token Optimization, Streaming, Batching, Caching, Distillation |
| 62-09 Agents & Tools | MCP, Function Calling, ReAct, Plan-and-Execute, Multi-Agent |
| 62-10 Responsible AI | Bias, Fairness, Transparency, Explainability, Governance |
| 62-11 MLOps Basics | Feature Stores, Model Registry, Drift, Retraining |
| 62-12 AI Observability | LangSmith, LangFuse, Helicone, Arize, Phoenix |

**Project:** Production RAG Chatbot with Eval + Guardrails + Observability

---

## 📚 Module 63 — Observability (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 63-01 OpenTelemetry Deep Dive | SDK, Collector, Instrumentation, OTLP |
| 63-02 Error Tracking | Sentry, Rollbar, Bugsnag, GlitchTip |
| 63-03 Continuous Profiling | Pyroscope, Parca, Polar Signals |
| 63-04 Log Aggregation | Loki, Fluent Bit, Vector, OpenSearch |
| 63-05 Dashboards as Code | Grafana Provisioning, JSONNET, Terraform |
| 63-06 Synthetic Monitoring | Checkly, Grafana Synthetic, Datadog Synthetics |
| 63-07 RUM | Real User Monitoring, Session Replay, Web Vitals |
| 63-08 Alerting as Code | Prometheus Rules, AlertManager Config, Runbook URLs |
| 63-09 Trace Sampling | Head-Based, Tail-Based, Adaptive |
| 63-10 Distributed Debugging | Correlated Logs, Traces, Metrics, Exemplars |

**Project:** End-to-End Observability Stack (OTel + Prometheus + Loki + Tempo + Grafana)

---

## 📚 Module 64 — API Design (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 64-01 AsyncAPI | Event-Driven APIs, Spec, Codegen |
| 64-02 GraphQL Federation | Apollo Federation, Subgraphs, Supergraph, Schema Stitching |
| 64-03 Webhooks Deep Dive | Delivery Semantics, Retries, Signing, Idempotency |
| 64-04 API Versioning Strategies | URI, Header, Media Type, Deprecation Policies |
| 64-05 API Gateways | Kong, APISIX, Ambassador, Tyk, AWS API Gateway |
| 64-06 API Monetization | Tiers, Metering, Billing, Developer Portal |
| 64-07 API Governance | Style Guides, Spectral Linting, Breaking Change Detection |
| 64-08 API Documentation Portals | Redoc, Stoplight, Docusaurus, Dev Portal |
| 64-09 API Contracts | Consumer-Driven Contracts, Pact Broker |
| 64-10 gRPC Advanced | Streaming, Interceptors, Deadlines, Reflection, Load Balancing |

**Project:** Federated GraphQL + AsyncAPI + API Gateway + Contract Tests

---

## 📚 Module 65 — Search (Advanced)

| Sub-Module | Topics |
|------------|--------|
| 65-01 OpenSearch | Fork, Compatibility, Migration from Elasticsearch |
| 65-02 Vector Search | Embeddings, k-NN, HNSW, IVF, PQ |
| 65-03 Hybrid Search | BM25 + Vector, RRF, Reranking |
| 65-04 Relevancy Tuning | Boost, Function Score, Learning to Rank |
| 65-05 Search Analytics | Query Logs, CTR, Zero-Result Queries |
| 65-06 Synonym & Analyzer | Custom Analyzers, Synonyms, Stemming, Stop Words |
| 65-07 Index Lifecycle | ILM, Hot/Warm/Cold, Rollover, Shrink, Force Merge |
| 65-08 Cross-Cluster Search | CCS, Remote Clusters, Federation |
| 65-09 Observability Search | Logs, Metrics, Traces Storage, Retention |

**Project:** Hybrid Search with Elasticsearch + Vector + Reranker

---

## 📚 Module 66 — Build & Tooling Deep Dive

| Sub-Module | Topics |
|------------|--------|
| 66-01 Maven Deep Dive | POM, Parent POM, BOM, Profiles, Plugins, Lifecycle, Enforcer |
| 66-02 Gradle Deep Dive | Groovy vs Kotlin DSL, Build Cache, Configuration Cache, Composite Builds |
| 66-03 Monorepo Builds | Nx, Turborepo, Bazel, Remote Caching, Affected Builds |
| 66-04 Dependency Management | Version Catalogs, Constraints, Dependency Locking |
| 66-05 Static Analysis | SonarQube, Checkstyle, SpotBugs, PMD, ESLint, Biome |
| 66-06 Code Formatting | Prettier, Google Java Format, Spotless, EditorConfig |
| 66-07 Pre-Commit Hooks | Husky, lint-staged, pre-commit, Lefthook |
| 66-08 Code Generation | OpenAPI Generator, jOOQ Codegen, Protobuf, MapStruct |
| 66-09 Release Automation | semantic-release, changesets, JReleaser, GoReleaser |

**Project:** Enterprise Monorepo with Nx + Remote Cache + Release Automation

---

## 🎓 Senior Engineer Competency Matrix

| Competency | Junior | Mid | Senior | Lead / Staff |
|------------|--------|-----|--------|--------------|
| Coding | Features | Modules | Systems | Platforms |
| Design | Local | Component | System | Cross-Org |
| Testing | Unit | Integration | Strategy | Culture |
| Architecture | Patterns | Clean/Hex | DDD/MS | Enterprise |
| System Design | Components | Scaling | Trade-offs | Strategy |
| DevOps | Docker | CI/CD | K8s/Cloud | Platform |
| Security | OWASP | Auth | Threat Model | Governance |
| AI | Prompting | RAG | Agents/Prod | AI Strategy |
| Leadership | Self | Mentor | Team Lead | Org Impact |
| Communication | Tasks | Docs | RFCs/ADRs | Vision |

---

## 🎯 Capstone Projects

| # | Project | Stack |
|---|---------|-------|
| 1 | E-Commerce Platform | React + Spring Boot + PostgreSQL + Kafka + Redis + Docker |
| 2 | Project Management Tool | Next.js + Node.js + MongoDB + WebSocket + AWS |
| 3 | Real-Time Analytics Dashboard | React + Spring Boot + Kafka + ClickHouse + Grafana |
| 4 | AI-Powered HR System | React + Spring Boot + Spring AI + pgvector + OpenAI |
| 5 | Microservices Banking System | Spring Cloud + Kafka + Kubernetes + PostgreSQL + Redis |
| 6 | Multi-Tenant SaaS Platform | Next.js + NestJS + PostgreSQL + Stripe + Terraform |
| 7 | System Design Portfolio | 10 Real-World System Designs with Diagrams + Trade-offs |

---

## 📖 Recommended Resources

### Books

| Category | Title |
|----------|-------|
| Design | "Don't Make Me Think" — Steve Krug |
| Design | "The Design of Everyday Things" — Don Norman |
| Clean Code | "Clean Code" — Robert C. Martin |
| Architecture | "Clean Architecture" — Robert C. Martin |
| Distributed | "Designing Data-Intensive Applications" — Kleppmann |
| Java | "Effective Java" — Joshua Bloch |
| Spring | "Spring in Action" — Craig Walls |
| Microservices | "Building Microservices" — Sam Newman |
| System Design | "System Design Interview" — Alex Xu (Vol 1 & 2) |
| DDD | "Domain-Driven Design" — Eric Evans |
| Patterns | "Design Patterns" — Gang of Four |
| Refactoring | "Refactoring" — Martin Fowler |

### Platforms

| Platform | Focus |
|----------|-------|
| LeetCode | DSA |
| Baeldung | Spring |
| Frontend Masters | Frontend |
| Figma Learn | Design |
| Udemy / Coursera | Courses |
| YouTube | FreeCodeCamp, Traversy, Amigoscode |
| System Design Primer | GitHub |
| Refactoring Guru | Design Patterns |

---

## 📅 Suggested Learning Path (Extended)

| Phase | Duration | Focus |
|-------|----------|-------|
| 0 | 2 weeks | Design Thinking + Figma + UX |
| 1 | 4 weeks | Web Fundamentals (HTML, CSS, JS, TS) |
| 2 | 6 weeks | React + Next.js |
| 3 | 4 weeks | Node.js + Express + MongoDB |
| 4 | 8 weeks | Core Java + DSA |
| 5 | 4 weeks | SQL + JDBC + Hibernate |
| 6 | 8 weeks | Spring Ecosystem |
| 7 | 4 weeks | WebSocket + Kafka + Redis |
| 8 | 4 weeks | Design Patterns + System Design |
| 9 | 6 weeks | Architecture + Microservices |
| 10 | 3 weeks | Testing |
| 11 | 4 weeks | Docker + K8s + CI/CD + Cloud |
| 12 | 3 weeks | AI Integration |
| 13 | 2 weeks | Agile & Project Management |
| 14 | 2 weeks | Engineering Communication |
| 15 | 3 weeks | Frontend Architecture + Tooling |
| 16 | 3 weeks | Reactive Backend + Migrations |
| 17 | 3 weeks | Advanced DB + Multi-Tenancy |
| 18 | 3 weeks | SRE + Incident Management |
| 19 | 3 weeks | DevOps Platform + Cloud Advanced |
| 20 | 3 weeks | Security Advanced + Compliance |
| 21 | 3 weeks | Testing + Messaging + Integrations |
| 22 | 4 weeks | Architecture + AI Production |
| 23 | 2 weeks | Observability + API + Search Advanced |
| 24 | 3 weeks | Career & Interview Prep |
| **Total** | **~100 weeks** | **Senior Full Stack Engineer (Cloud & AI)** |

---

## 🏆 Skills Matrix

| Skill Area | Beginner | Intermediate | Advanced |
|------------|----------|--------------|----------|
| Design | Wireframes | Figma Prototypes | Design Systems |
| Frontend | HTML/CSS/JS | React/TS | Next.js/Perf |
| Backend | Node/Express | Spring Boot | Microservices |
| Database | SQL CRUD | JPA/Indexing | Distributed/Sharding |
| Architecture | MVC | Clean/Hexagonal | DDD/Microservices |
| Design Patterns | Creational | Structural/Behavioral | Architectural |
| System Design | Components | Scaling/Trade-offs | Real-World Case Studies |
| DevOps | Git/Docker | CI/CD | Kubernetes/Cloud |
| AI | Prompting | RAG | Agents/Production |
| Security | OWASP basics | OAuth2/JWT | AppSec hardening |

---

## ✅ Master Coverage Checklist

| # | Area | Covered |
|---|------|---------|
| 1 | Design Thinking + Figma + UX | ✅ |
| 2 | Internet, HTML, CSS, JS, TS | ✅ |
| 3 | React + Next.js + Frontend Arch | ✅ |
| 4 | Node.js + Express + MongoDB | ✅ |
| 5 | Core Java + DSA + J2EE | ✅ |
| 6 | SQL + JDBC + Hibernate + JPA | ✅ |
| 7 | Spring Ecosystem + Security | ✅ |
| 8 | Testing (All Levels) | ✅ |
| 9 | WebSocket + Kafka + RabbitMQ | ✅ |
| 10 | Redis + Elasticsearch + Caching | ✅ |
| 11 | Design Patterns + Principles | ✅ |
| 12 | Clean + Hexagonal + DDD | ✅ |
| 13 | System Design + Microservices | ✅ |
| 14 | Distributed Systems | ✅ |
| 15 | API Design (REST/GraphQL/gRPC) | ✅ |
| 16 | Docker + Kubernetes | ✅ |
| 17 | CI/CD + GitOps + Platform Eng | ✅ |
| 18 | Cloud (AWS/GCP/Azure) | ✅ |
| 19 | Observability + SRE | ✅ |
| 20 | Performance Engineering | ✅ |
| 21 | AppSec + Compliance | ✅ |
| 22 | AI / LLM / RAG / Agents | ✅ |
| 23 | Agile + Project Management | ✅ |
| 24 | Engineering Communication | ✅ |
| 25 | Career + Interview Prep | ✅ |
| 26 | Frontend Advanced Tooling | ✅ |
| 27 | Reactive Backend + Batch | ✅ |
| 28 | DB Migrations + Advanced DBA | ✅ |
| 29 | Multi-Tenancy | ✅ |
| 30 | Payments + Notifications | ✅ |
| 31 | Build & Tooling Deep Dive | ✅ |
| 32 | Git Workflow (Fork→PR→Merge) | ✅ |

---

## 📝 License

This syllabus is open-source and available under the MIT License.

---

**Happy Learning! 🚀**
**Brijesh Nishad (Full Stack Engineer — Cloud & AI)**
