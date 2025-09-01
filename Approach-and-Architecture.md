# Phased Architecture & Delivery Guide for WordPress Plugins with External Data

> **Goal:** Deliver a fast-enough proof of concept quickly, without painting ourselves into a corner. Balance early results with long‑term stability, maintainability, and observability.

---

## Delivery Philosophy
* **FSM-first & FSM-centric** orchestrated readiness (but not loading) of (3rd party) libraries to avoid race conditions and errors.
Yes, FSMs should orchestrate “are we ready yet?” decisions and what happens on success/failure/timeout.
No, FSMs shouldn’t be the low-level script loader. Keep loading in a dedicated module (or WordPress enqueue system), and let the FSM control the user journey based on readiness signals.
* **Reasonable speed over premature perfection.** Favor a lean first implementation that proves value end‑to‑end.
* **Slow = Fast, selectively.** Move slower on architectural boundaries and data integrity (these are expensive to change); move fast on reversible UI and configuration details.
* **Design for recovery, not for never failing.** Assume partial failure, timeouts, and third‑party instability from day one.
* **Keep optionality.** Prefer interfaces, adapters, and feature flags over irreversible coupling.


---

## Pre-Flight Checklist

Before starting any phase:

* [ ] Can you describe the core feature in one sentence?
* [ ] Do you have access to the external data source?
* [ ] Is there a fallback if the external source fails?
* [ ] Can you accept "good enough" for v1?
* [ ] Do stakeholders understand the phased approach?

If any answer is "no", resolve it before writing code.

---

## Refactor vs. Rebuild Decision Matrix

**Rebuild if:**

* [ ] Core data model is fundamentally wrong
* [ ] > 60% of code needs changing
* [ ] No test coverage exists
* [ ] Security vulnerabilities are architectural
* [ ] Original developer unavailable and code is undocumented

**Refactor if:**

* [ ] Core features work but are brittle
* [ ] < 40% of code needs changing
* [ ] Some test coverage exists
* [ ] Issues are implementation, not design
* [ ] Team has domain knowledge

---

## Core Architectural Concepts: When, Why, and How

This section details the foundational patterns and tools that enable the phased strategy outlined below. Understanding when and why to use them is key to building a maintainable plugin.

### TypeScript

* **Why use it?** TypeScript adds static typing to JavaScript. This catches common bugs before the code even runs, provides excellent autocompletion in your editor, and makes large codebases much easier to refactor and understand. It acts as living documentation for your data structures.
* **When to use it?** Adopt it from **Phase 1** for any plugin with a non-trivial JavaScript front-end (e.g., an interactive settings page, a custom Gutenberg block, or a front-end widget). The larger the team or the longer the project's expected lifespan, the more valuable it becomes.
* **How to use it?** You'll need a build step. Use a tool like `Vite`, `Webpack`, or `esbuild` to compile your `.ts` or `.tsx` files into standard `.js` files. You then enqueue the compiled JavaScript file in WordPress as you normally would.
* **Plugin Examples:**
    * **Complex Admin Interfaces:** Form builders (Gravity Forms), page builders (Elementor), or SEO plugins (Yoast SEO) with many interactive settings.
    * **Gutenberg Blocks:** Any custom block with complex controls and attributes benefits immensely from typed props.
    * **Data-Heavy Dashboards:** A reporting plugin that fetches data and displays it in charts and tables.

### Finite State Machines (FSM)

* **Why use it?** FSMs prevent impossible states. They make your code predictable by strictly defining what states an object or process can be in and the exact actions that cause a transition from one state to another. This drastically simplifies debugging complex, multi-step processes.
* **When to use it?** Introduce FSMs in **Phase 2** when managing a process with a clear, finite number of states. It's perfect for anything more complex than a simple `true`/`false` boolean flag.
* **How to use it?** In PHP, this can be as simple as a class with `private const` states and public methods for transitions that validate legality. In JavaScript, libraries like [XState](https://xstate.js.org/) provide powerful tools for creating, visualizing, and managing complex statecharts.
* **Plugin Examples:**
    * **E-commerce:** Managing an order's lifecycle (`pending` -> `processing` -> `shipped` -> `complete` / `refunded`).
    * **Data Syncing:** An integration plugin that syncs data with a CRM (`idle` -> `syncing` -> `synced` / `error`).
    * **Multi-Step Forms/Wizards:** A setup wizard where each step is a state, and you can only proceed if the current state is valid.

### Unidirectional Data Flow

* **Why use it?** It creates a predictable and easily debuggable application. When data only flows in one direction (typically parent-to-child), you eliminate a whole class of bugs where state is changed unexpectedly from a distant part of the application. Your mental model of the app remains simple: **state flows down, events flow up**.
* **When to use it?** This is a core principle for modern JavaScript UI development and should be used from **Phase 1** if you're building with tools like React or Vue.
* **How to use it?** In a React/Vue component, the parent component holds the "source of truth" (`state`) and passes it down to child components as `props`. If a child component needs to change the state, it emits an event with the new data, which the parent listens for and uses to update its own state. The cycle then repeats.
* **Plugin Examples:**
    * **Modern Admin Pages:** A plugin dashboard built in React that displays various settings and stats. A change in one component (e.g., a date filter) reliably updates all other dependent components.
    * **Interactive Gutenberg Blocks:** A block with a complex inspector panel where adjusting one setting needs to update the block preview and other settings in a predictable way.

### Dependency Injection (DI) & Inversion of Control (IoC)

* **Why use it?** DI makes your code modular, flexible, and **testable**. By "injecting" dependencies (like a database connection or an API client) from the outside, your classes are no longer responsible for creating them. This decouples your code, allowing you to easily swap implementations without changing the class that uses them.
* **When to use it?** Start applying this principle in **Phase 1** and formalize it in **Phase 2**. It is essential for any plugin that interacts with external services, the database, or has distinct logical components.
* **How to use it?** The most common method is **Constructor Injection**. Instead of creating a service inside your class with `new ApiClient()`, your class's constructor requires an `ApiClient` instance to be passed in. A central "service container" or factory can be responsible for creating and wiring these dependencies together.
* **Plugin Examples:**
    * **Payment Gateways:** An e-commerce plugin that needs to support Stripe, PayPal, and others. The main `PaymentProcessor` class receives a gateway implementation via its constructor, allowing you to switch gateways easily.
    * **Caching Plugins:** A plugin that can use different caching backends (Redis, Memcached, Filesystem). The core logic is given a `CacheInterface` object and doesn't care about the specific implementation.
    * **Any Testable Plugin:** If you want to unit-test a service that sends emails, you can inject a `MockMailer` instead of a real one to verify its behavior without actually sending emails.

---

## Phased Plan & Exit Criteria

### Phase 0 — Emergency Stabilization (If Inheriting Broken Code)

**Objective:** Stop the bleeding without major refactoring. Get to a state where you can work without firefighting.

**Scope:**
* Add aggressive timeouts (2-5s) to all external calls
* Implement emergency circuit breaker on the most failing path
* Add basic error logging with context (user, timestamp, action)
* Create manual cache bypass for support ("Reset Data" button)
* Document the most critical data flows

**Team & Timeline:** 1 developer, 3-5 days

**Cost Implications:** None (uses existing infrastructure)

**Exit Criteria:**
* Plugin stops taking down sites (no fatal errors in 24 hours)
* Support can diagnose issues without code access
* Error rate drops below critical threshold (< 5% of requests)
* Basic monitoring dashboard exists

**Rollback Strategy:** Full plugin deactivation is safe

**Smell Test:** "Support tickets decreased by 50%"

**Stakeholder Message:**
> "We're stabilizing the plugin to stop critical failures. This won't add features but will prevent site outages. ETA: 1 week."

---

### Phase 1 — Proof of Concept (PoC): One‑Shot Core Feature

**Objective:** Ship a single, happy‑path core feature that fetches external data and renders it in WP Admin without brittleness.

**Scope:**
* Minimal vertical slice: Trigger → External fetch → Persist (transient) → Render admin view.
* One data source adapter (the primary API) with hard timeouts and a single fallback (cached last‑known good).
* Basic state markers (e.g., `PENDING` → `FETCHING` → `READY`/`ERROR`).
* Simple admin UI with loading states

**Team & Timeline:** 1-2 developers, 2-4 weeks

**Cost Implications:** Basic hosting sufficient

**Performance stance:**
* "Reasonable" runtime: end‑to‑end action completes under a practical budget (e.g., a few seconds) with non‑blocking UI
* Aggressive timeouts (e.g., 2–5s) and background retry via `wp_cron`
* Cache first where possible; never block page renders on network I/O

**Exit criteria:**
* End‑to‑end demo works on a clean WP install
* Page renders never perform synchronous external calls
* Basic logs for external calls (duration + status) visible in a debug panel
* Can demonstrate to stakeholders without apologies

**Rollback Strategy:** Full plugin deactivation safe; no data migration required

**Smell Test:** "Can demo without apologizing"

**Stakeholder Message:**
> "Core functionality is working. You can now [specific feature]. We're focusing on reliability before adding more features. Next update in 2 weeks."

---

### Phase 2 — Guardrails: Self‑Tests & Architecture Plan

**Objective:** Add confidence without over‑engineering. Lock in interfaces that preserve optionality as complexity grows.

**Scope:**
* Introduce a light **state machine** (enums + transition rules) and event logging (append‑only) for traceability
* Implement a **Repository + Circuit Breaker** adapter with one fallback source (cache/last‑known good), plus rate limiting
* **Contract checks**: JSON schema or PHP interface validation at the boundary (toggleable in settings)
* Add a **test harness**: unit tests for transforms, integration tests with WordPress loaded
* Create WP-CLI commands for common operations

**Team & Timeline:** 2-3 developers, 3-4 weeks

**Cost Implications:** May benefit from CI/CD infrastructure

**Performance stance:**
* Define explicit **performance budgets** (e.g., max request timeouts, max payload size, transient TTLs)
* Add timing metrics to logs and simple cache hit/miss counters
* Establish baseline metrics for comparison

**Exit criteria:**
* CLI command to fetch, inspect state, clear cache, and replay last request
* Toggleable runtime validation that can be safely disabled in production
* Short **Architecture Note** (1–2 pages): boundaries, interfaces, and future knobs
* Test coverage > 40% for critical paths
* Can debug issues without original developer

**Rollback Strategy:** Feature flags for new code paths; old code remains

**Smell Test:** "Can debug without the original developer"

**Stakeholder Message:**
> "We've added safeguards to prevent future issues and tools for faster problem resolution. The plugin is now maintainable by any WordPress developer. Preparing for beta testing."

---

### Phase 3 — Hardening & Beta

**Objective:** Make it sturdy for broader usage while keeping velocity.

**Scope:**
* Expand state machine with snapshots and replay capability; add **transition hooks** for side effects
* Health checks for all data sources; admin dashboard widget for source status
* **Feature flags** and safe rollbacks for risky changes; implement **canary toggles**
* Improve admin UX: progress indicators, async actions, user‑friendly error notices
* Add user documentation and admin help texts

**Team & Timeline:** 2-4 developers + QA, 4-6 weeks

**Cost Implications:**
* May require object cache (Redis/Memcached)
* Staging environment recommended
* Error tracking service beneficial

**Performance stance:**
* Introduce **request/response caching** strategy per endpoint
* Warm critical caches post‑activation and on schedule
* Optimize hot paths; profile slow operations
* Target < 3s for 95% of operations

**Exit criteria:**
* Metrics show stable error rates under induced failures
* Synthetic monitor exercises critical path daily
* Documentation: recovery playbook and known limitations
* Beta tested with 10+ real sites
* Support documentation complete

**Rollback Strategy:** Database migrations must be reversible; feature flags for all changes

**Smell Test:** "Can handle Black Friday traffic"

**Stakeholder Message:**
> "Plugin is beta-ready and tested on real sites. Performance is optimized and we have monitoring in place. Ready for gradual production rollout."

---

### Phase 4 — Scale, Optimization & Extensibility

**Objective:** Prepare for higher traffic, multiple data sources, and plugin extensibility.

**Scope:**
* Multiple **data source adapters** with prioritized fallback chain
* Pluggable **ResponseValidator** and **RateLimiter** strategies
* Introduce **custom tables** only where profiling shows necessity
* Observability pipeline: structured logs, correlation IDs
* Public APIs and extension points
* Internationalization (i18n) support

**Team & Timeline:** 3-5 developers + DevOps, 6-8 weeks

**Cost Implications:**
* Requires robust hosting (object cache mandatory)
* APM service recommended (New Relic, Datadog)
* CDN for static assets
* Log aggregation service

**Performance stance:**
* Establish **SLOs** (e.g., p95 fetch < 2s, cache hit rate > 80%)
* Batch operations and pagination for bulk workflows
* Implement read replicas support if needed
* Target < 100ms for cached operations

**Exit criteria:**
* Load test results meeting SLOs
* Extension points documented with examples
* Stable public interfaces versioned
* Multi-site compatible
* WCAG 2.1 AA compliant admin interface

**Rollback Strategy:** Blue-green deployment capability required; versioned APIs

**Smell Test:** "Can be extended without core changes"

**Stakeholder Message:**
> "Enterprise-ready with full extensibility. Handles high traffic, supports custom integrations, and meets accessibility standards. Ready for marketplace/distribution."

---

## Team Sizing & Budget Guide

| Phase     | Team Size         | Duration  | Infrastructure Cost | External Services      |
| :-------- | :---------------- | :-------- | :------------------ | :--------------------- |
| **Phase 0** | 1 dev             | 3-5 days  | $0                  | None                   |
| **Phase 1** | 1-2 devs          | 2-4 weeks | $0-50/mo            | None                   |
| **Phase 2** | 2-3 devs          | 3-4 weeks | $50-100/mo          | CI/CD                  |
| **Phase 3** | 2-4 devs + QA     | 4-6 weeks | $100-300/mo         | Object cache, staging  |
| **Phase 4** | 3-5 devs + DevOps | 6-8 weeks | $300-1000/mo        | APM, CDN, logs         |

---

## Stakeholder Communication Templates

### Phase Transition Email Template

```
Subject: [Plugin Name] Development Update - Entering Phase [X]

Status Summary:
- Completed: [Previous phase accomplishments]
- Starting: [Next phase goals]
- Timeline: [Expected duration]
- Impact: [What users will notice]

Next Milestone: [Date]
Questions? [Contact]
```

### Problem Escalation Template

```
Issue: [Brief description]
Impact: [Who/what affected]
Workaround: [Temporary solution]
Fix ETA: [Timeline]
Prevention: [How we'll prevent recurrence]
```

---

## Conclusion

Start with emergency stabilization if needed, then build a vertical PoC slice that's fast enough and safe by default. Add guardrails (state machine, circuit breaker, contracts) to sustain velocity. Harden for beta with health checks and UX polish, then scale with caching, extensibility, and observability.

**Remember:** Ship small, reversible steps. Invest deeply in boundaries and recovery. The goal is graceful degradation, not perfect availability.

### Quick Wins Checklist (Implement in Phase 0/1)

* [ ] Add 5-second timeout to all external requests
* [ ] Implement basic circuit breaker for primary API
* [ ] Add error logging with context
* [ ] Create fallback to cached data
* [ ] Add loading states to UI
* [ ] Implement request deduplication
* [ ] Add retry with exponential backoff

### Resources and Further Reading

* [WordPress Plugin Handbook](https://developer.wordpress.org/plugins/)
* [Microservices.io - Circuit Breaker](https://microservices.io/patterns/reliability/circuit-breaker.html)
* [Martin Fowler - Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
* [12 Factor App - Logs](https://12factor.net/logs)
* [WordPress Coding Standards](https://developer.wordpress.org/coding-standards/wordpress-coding-standards/)
