# Hourglass

**English** | [简体中文](README.md)

[![License](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-blue.svg)](LICENSE)
[![Docs](https://img.shields.io/badge/Docs-hourglass--docs-2ea44f.svg)](https://github.com/kong0827/hourglass-docs)
[![Demo](https://img.shields.io/badge/Demo-online-brightgreen.svg)](http://43.156.155.204/hourglass/)
![Java](https://img.shields.io/badge/Java-8-orange.svg)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.18-6DB33F.svg)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1.svg)
![Frontend](https://img.shields.io/badge/Frontend-ES%20Modules%20%C2%B7%20No%20Build-f7df1e.svg)

> A self-hosted lightweight project management tool for small and medium R&D teams: low-cost onboarding, work as record, progress visible automatically, and full traceability from requirement to release.

**In one sentence**: Hourglass packs the entire R&D collaboration pipeline into a system you can deploy yourself:

> Ideas in the demand pool → review & scheduling → docs for the plan → break down into work items → kanban / calendar / Gantt → plan a version → complete, preview & confirm publication → weekly retrospective & monthly delivery list

![Hourglass · main collaboration flow](docs/diagrams/main-flow.png)

Requirements, work items, effective hours and actual release records are connected, reducing repeated reporting. Timers still require review and corrections, and authorized people confirm release records. Hourglass does not execute deployments, calculate billable amounts or obtain customer acceptance.

![Hourglass · capability panorama](docs/diagrams/capability-panorama.png)

- Project overview: [`docs/项目介绍.md`](docs/项目介绍.md) (Chinese)
- User manual: [`docs/用户使用手册.md`](docs/用户使用手册.md) (Chinese)
- API contract: [`docs/接口契约.md`](docs/接口契约.md) (Chinese)
- Quick start: [`docs/快速上手指南.md`](docs/快速上手指南.md) (Chinese)

> This repository only publishes product documentation and images; the product source code is maintained in a private repository and is not available for download. For commercial licensing or trial inquiries, see [Contact](#contact).

## Contents

- [Live Demo](#live-demo)
- [Interface Gallery](#interface-gallery)
- [Why This Project Exists](#why-this-project-exists)
- [Positioning](#positioning)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Documentation](#documentation)
- [Repository Layout](#repository-layout)
- [Scope & Trade-offs](#scope--trade-offs)
- [FAQ](#faq)
- [Collaboration](#collaboration)
- [Contact](#contact)
- [License](#license)

## Live Demo

| Item | Details |
| --- | --- |
| Demo URL | <http://43.156.155.204/hourglass/> |
| Guest account | username `visitor`, password `Visitor@2026` |
| Permission | Read-only (viewer role): browse the portfolio overview, demand pool, work items, versions and releases, tests, documents and reports of the demo workspace, without creating or modifying anything |
| Demo data | Entirely synthetic examples; may be reset or put under maintenance at any time |

> The guest account is for browsing only. To try write operations, deploy Hourglass yourself (deployment and operations documentation is provided with the source repository) or reach the maintainers via [Contact](#contact). Desktop Chrome / Edge (latest) is recommended.

---

## Interface Gallery

![Hourglass · interface gallery: key screens from requirement review to release retrospective](docs/diagrams/ui-gallery.png)

> Screens are illustrative; entries, fields and interactions follow the current version and the User Manual. Rules in the text take precedence; this does not claim physical-phone validation.

## Why This Project Exists

Hourglass came out of a direct observation of how small and medium teams struggle. The common problem is not "nobody is doing the work" — it's that **nobody can see the whole picture**:

1. **Broken requirement chains** — ideas live in chat logs, plans in documents, tasks on a kanban board, and delivery happens by word of mouth. Ask at month's end "what did we promise in this release, and where does each item stand" and no one can answer in a single sentence.
2. **Managers can't see the whole picture** — which project is slipping, whose plate is full, who has spare capacity, which risk is brewing. The information lives in everyone's heads; you don't know unless you ask.
3. **Time is unaccountable** — records only say "done". Afterward nobody can answer "how long did this actually take, where did this month go".
4. **Retrospectives are stitched together** — weekly and monthly reports are assembled from chat logs, emails, and meeting notes. Painful to write, and readers don't quite trust them either.

Other tools also provide requirements, time tracking and release management. Hourglass focuses on **connecting requirements, work items, effective hours and actual release records in a single-instance, self-hosted system**, so teams stitch information together less often and keep one more reconcilable record.

## Positioning

| Dimension | Description |
| --- | --- |
| Who it's for | Small and medium R&D teams that reconcile project effort, explain release scope and assign an operations owner; outsourcing, IT delivery and internal project teams can evaluate the same constraints. There is no headcount cap; actual capacity depends on data volume, attachments and concurrency |
| Form factor | Single instance, self-hosted: backend service + MySQL, with frontend static files served by a web server; no Redis / MQ / object storage dependency |
| Core thesis | **Low-cost onboarding, work as record, progress visible automatically**: task transitions time and leave traces, members see their own work, managers see real progress; the chain from demand to release stays traceable |
| Product style | Usability supports adoption; consistent conventions and traceable records deliver value — not feature count alone |
| Explicit non-goals | Multi-tenant SaaS, large-scale horizontal scaling, real-time collaborative spreadsheet editing, full workflow engines (approval flows / conditional branches; only column-level transition constraints are provided), plugin marketplace |

This chain can also be read as the team's "project memory": plans, completions and actual releases are recorded separately, so the next similar demand can look up how it was estimated, where it reworked and why it changed. It does not replace financial settlement, deployment execution or customer acceptance; effective hours are not necessarily billable, and a release snapshot is not customer sign-off. Billing rates, locked accounting, customer sign-off and external tamper-proof evidence are outside the current scope.

All capabilities share one ownership hierarchy: **workspace** owns configuration, **project set** groups, **project** owns delivery, and **work item** owns execution; versions and release plans reference across layers without changing ownership. Project sets are optional groupings with read-only roll-ups and never change project permissions.

![Hourglass · collaboration hierarchy: workspace sets boundaries, project sets group, projects deliver, work items execute](docs/diagrams/hierarchy.png)

## Key Features

### My

- **My Work**: a role-based workbench with tabs "To handle / Created by me / Watching". "To handle" groups my development items, tests I lead, test plans I execute, demands awaiting my review and test submissions awaiting my receipt, and surfaces reminders due in the next 7 days; review claims, cross-workspace work items and batched loading are supported. "Created by me" covers demands I submitted and work items I created, and "Watching" covers work items, demands, release plans and favorited docs. Both default to in-progress items plus those finished in the last 30 days, with a per-tab window of 7 / 14 / 30 / 60 / 90 days or all; space owners and admins also get a "Team" tab for this week's delivery
- **Reminders**: one-off scheduled reminders split into "Set by me / Reminding me"; set one from a demand, work item, document, version or test plan, or create a personal reminder; filter by scheduled / sent / canceled and object type, with notes and attachments; in-app delivery is guaranteed and deep-links back to the object, naming other recipients sends email by default, and reminders can be rescheduled, canceled, removed from or sent once more
- **Messages**: a full in-app notification page backed by the same data as the bell, with favorites, deep links and mark-all-read
- **Weekly Retrospective**: automatically summarizes the week's completed, pending-confirmation, and in-progress work; optional AI-drafted weekly report; personal scope — only work items I own, and hours show only my own timers for the week

### Planning

- **Demand Pool**: scheduling may leave the target version unspecified; any selected target must be nonreleased and in the same project. Planned dates are independent of the expected date. Replanning (including clearing the target), cancellation and restoration require a reason and revision, and never rewrite existing tasks. A reviewer with project write access can be assigned or can claim an unassigned demand (but not their own submission), and review outcomes are recorded
- **Projects / Portfolio**: the project entry opens the portfolio overview by default — this week's attention (overdue, blocked, overloaded members, due within 7 days) plus an 8 / 12-week version / milestone roadmap, filterable by project set or "owned by me", with each node drilling into the version or milestone and optional AI portfolio analysis (conclusions / key risks / suggested actions). The project list can be grouped and collapsed by project set; ungrouped projects sit under "Ungrouped", and a project set is a read-only grouping that never changes project permissions. In the project cockpit, maintain owner, objective and planned dates, review progress, hours, work-item distribution and member workload; project templates, archiving and deletion with impact preview are supported (protected when release evidence exists)
- **Versions / Release Workbench**: tasks may belong to multiple planned versions. Version content, cross-version release plans and each actual scope are distinct; one plan may cover multiple versions and projects. Versions move through planned / active / released / closed / canceled; closing or canceling requires a reason, entering active records a commitment baseline, and project milestones derive their state from releases, task conditions, or manual confirmation. A version gets one successful production deployment; later changes use a new hotfix version. The same artifact may be redeployed or rolled back, while replacing it requires a new version. A version closes only when every covered project has an effective successful production release; partial releases keep the version active and can be completed later, and a plan completes only when every included version is fully delivered (test/staging, rollback and partial releases do not count). A rollback returns the version to active and reopens completed plans; draft and canceled plans can be deleted, and completed plans can be reopened with a reason after a rollback. The release workbench adds preparation items, plan watching and reminders; it only reminds and never changes work-item state. Immutable snapshots remain separate from current hours; multiple links / events never multiply global work time.
- **Delivery Notes**: choose a successful production release record to generate customer / management / internal retrospective one-pagers; export freezes an immutable snapshot and can produce a read-only share link
- **Branches**: workspace-level branch tracking through development, testing, merge, and release; optional read-only GitLab repository sync

### Delivery

- **Work Items**: six views — kanban, list, hierarchy, impact chain, calendar, and Gantt. Kanban, list, hierarchy, calendar, and Gantt share one filter set; the impact chain expands dependencies in both directions. Kanban supports drag between columns, inline creation, and two-level column grouping (owner / priority / category). The hierarchy view indents by project / planned version / category and aggregates parent progress. Work items carry a separate test owner and show "unclaimed" until one is assigned. A work item has a terminal "Canceled" status: a reason is required, it can be restored to its previous column, and while canceled it leaves overdue and completion-rate denominators. Gantt adds dependencies (FS / SS / FF / SF), milestones, baseline variance, critical path, and member workload, with CSV export, A3 printing, and read-only share links
- **Documents**: rich-text / Markdown docs in a tree, with full-text search, historical snapshots, shareable publishing, and AI task-draft generation
- **Tests**: cases, defects, test plans, a coverage matrix, and test reports; defects default to open items sorted by severity, a failed case converts directly into a bug work item, a test-plan executor can be assigned and completed plans are locked as snapshots, and CSV import / export is supported; from a version page, "Go to test plans" opens the list pre-filtered by that version, and versions in plans and defects link back to the version's test tab

### Insight

- **Reports**: trends & distribution, completion records, process health checks (first-pass rate, requirement start delay, estimation accuracy), delivery charts (burndown, cumulative flow, velocity, lead-time distribution) and investment structure (annual / quarterly roll-up of people, hours and resources by project / member / company / role / function). The version page splits actual hours into product / design, development and test stages with drill-down by stage / category / owner / demand; the project cockpit and investment structure separate hours inside and outside the test window
- **Member Workload / Overdue & Blocked**: see busyness across projects and handle at-risk items centrally; capacity is converted by real workdays (statutory holidays excluded, make-up workdays included), showing adjusted capacity, gap / headroom and per-day adjustments, with workload split by project inside each member; workload supports person / week drill-down and a monthly hours CSV export
- **Risk Register**: a lightweight risk / issue loop with probability × impact, owner, mitigation and review date; pending / following up / closed with a required closure note; overdue reviews and items stale for 14+ days are flagged; overdue / blocked / stagnant work items convert in one click, and the portfolio "attention list" and project cockpit surface open risks with drill-down; no scoring formula, approval flow or ITSM

### Platform Capabilities

- **Time tracking**: dragging into "In Progress" starts the timer; dragging into "Done" stops it and chains to the next task; manual backfill with void-and-recompute
- **Permissions**: workspace roles (owner / admin / member / viewer) plus project-level visibility controls; invitations and new-project members can be pre-assigned read / write access to specific projects
- **Notifications**: in-app + SSE real-time push + email + external bots (Webhook / ServerChan / PushPlus); preferences are grouped by work items / demands & versions / tests / daily digest
- **Attachments**: images, PDF, Markdown, Word, ZIP, Excel; images, PDF, Markdown and Word open in a preview modal (images support zoom, rotation and panning), and `.xlsx` files can be edited right inside the work-item detail
- **AI assistant**: platform admins configure a team-wide AI, while members may explicitly switch to a personal model and key when allowed; used for doc-to-task breakdown, completion checks, test case generation, weekly report drafting and the in-app AI assistant, plus semantic Q&A over document bodies and attachment indexes (with citation jumps), natural-language automation reminder rules (template + trial-run before enabling) and an AI quality dashboard for platform admins. Writes require human confirmation unless the member explicitly grants auto-execution for the action and project
- **Data security**: rich-text whitelist sanitization, encrypted secrets, AI endpoints denied intranet access by default; workspace data moves as working data and never transfers official release evidence; existing evidence prevents destructive overwrite and official evidence is restored from full database backups
- **Transition constraints**: a source × target matrix per board column (allow / require reason / deny), permissive by default; column-level processing rules control timing and overdue independently
- **Search and audit**: global search across demands, work items, documents, and test cases; audit logs with filters and CSV export, plus system information for admins
- **Mobile**: three responsive breakpoints; installable PWA

## Tech Stack

| Layer | Choice |
| --- | --- |
| Backend | Spring Boot 2.7.18 / Java 8 / MyBatis / Spring Security (session login + CSRF) |
| Database | MySQL 8 (utf8mb4) |
| Realtime | SSE push for changes and notifications |
| Frontend | Vanilla JavaScript ES Modules, no framework, no build step; PWA offline shell |
| Deployment | Frontend served as static files, backend exposes only the API; systemd + one-command deploy script |

![Hourglass · technical architecture](docs/diagrams/tech-architecture.png)

A few deliberate architectural choices:

- **No Redis**: metadata lives in an in-process cache invalidated by TTL and workspace version numbers — hence the single-instance positioning
- **Frontend/backend split, same origin**: the frontend is build-free and independently deployable; same-origin keeps session cookies, CSRF, and SSE behaving unchanged
- **Metrics read fact tables directly**: hours, burndown, and workload read fact records directly; backfilled or voided entries recompute automatically, with no second set of aggregate data

For the deeper information model, unified metric rules, role-permission matrix and configuration reference, see [`docs/项目介绍.md`](docs/项目介绍.md) and [`docs/用户使用手册.md`](docs/用户使用手册.md) (Chinese).

![Hourglass · information model](docs/diagrams/info-model.png)

## Documentation

| File | Contents |
| --- | --- |
| [`docs/产品说明.md`](docs/产品说明.md) | Product overview: what it is, who it is for, core value and deployment shape (Chinese) |
| [`docs/快速上手指南.md`](docs/快速上手指南.md) | Quick start: an approximately 30-minute main-flow exercise (Chinese) |
| [`docs/项目介绍.md`](docs/项目介绍.md) | Background, positioning, information model, feature map, core mechanisms (Chinese) |
| [`docs/项目起源.md`](docs/项目起源.md) | Project origin: from the personal kanban wokstudio to a team workbench, with timeline and maintainers (Chinese) |
| [`docs/用户使用手册.md`](docs/用户使用手册.md) | End-user manual and unified metric rules (Chinese) |
| [`docs/常见问题.md`](docs/常见问题.md) | FAQ: metric conventions, statistics, deployment and trade-offs (Chinese) |
| [`docs/接口契约.md`](docs/接口契约.md) | API contract with appendices on hours, calendar, retrospective conventions (Chinese) |
| [`docs/UI设计理念.md`](docs/UI设计理念.md) | Interface design principles (Chinese) |
| [`docs/页面设计理念.md`](docs/页面设计理念.md) | Page layout and interaction design principles (Chinese) |
| [`docs/博客专栏/`](docs/博客专栏/) | Blog column: 13 methodology and practice articles and a reader entry (Chinese) |
| [`docs/博客-从需求到发布干活即记录.md`](docs/博客-从需求到发布干活即记录.md) | Standalone blog: work-as-record from demand to release (Chinese) |
| [`docs/博客-别再问这个版本做到哪了.md`](docs/博客-别再问这个版本做到哪了.md) | Standalone blog: plan, completion, actual release and effort (Chinese) |
| [`docs/博客-功能越多项目管理就越高效吗.md`](docs/博客-功能越多项目管理就越高效吗.md) | Standalone blog: coverage is not connection (Chinese) |

The full index is in [`docs/README.md`](docs/README.md). Documentation is kept in sync with product iterations; the latest commit of this repository is authoritative.

## Repository Layout

This repository contains only product documentation, images and license notices — no product source code.

```text
hourglass-docs/
├── README.md / README.en.md     # Project overview (Chinese / English)
├── LICENSE                      # PolyForm Noncommercial License 1.0.0
├── NOTICE / THIRD-PARTY-NOTICES.md
└── docs/
    ├── 产品说明.md / 项目介绍.md / 项目起源.md
    ├── 快速上手指南.md / 用户使用手册.md / 常见问题.md / 接口契约.md
    ├── UI设计理念.md / 页面设计理念.md
    ├── diagrams/                # main flow, capability panorama, information model, architecture, UI gallery
    ├── images/                  # documentation and blog images
    ├── brand/                   # brand assets
    └── 博客专栏/                # 13 methodology and practice articles
```

## Scope & Trade-offs

| Not doing / limited | Why |
| --- | --- |
| Multi-tenant SaaS, large-scale horizontal scaling | Suitable for self-hosted small and medium teams; single instance is a deliberate choice |
| Real-time collaborative spreadsheet editing | The online spreadsheet is for viewing attachments and quick edits; last-write-wins on save |
| Predictive statistics and AI scoring | Metrics are retrospective and traceable only; no unexplainable model outputs |
| Current integration gaps | No Jira / ZenTao task importers, general SSO (WeCom self-built-app login is provided) or Git repository / artifact pipeline collection; CI test results can be submitted as a read-only reference in release checks (never blocking); personal access tokens (read / write), a controlled OpenAPI and an MCP sidecar (26 read + 37 write tools, including a generic read-only `read_api`, for Qoder and similar clients) are available; gaps are not permanent non-goals |

## FAQ

**Is this open source? Can I use it commercially?**
No — it is not OSI-approved open source. Hourglass is licensed under PolyForm Noncommercial License 1.0.0, which permits noncommercial use; enterprise intranet deployments, client delivery and paid pilots require a commercial license first — see [License](#license).

**Where is the source code? Can I download it?**
The product source code is maintained in a private repository and is not available for download. This repository only publishes documentation and images. For commercial licensing, joint development or private deployment cooperation, see [Contact](#contact).

**How do I deploy and operate it?**
Hourglass is a single-instance, self-hosted system: backend + MySQL, with static frontend hosting; no Redis / MQ / object storage. Deployment and operations details are provided with the source repository. You can first explore the features via the [Live Demo](#live-demo), or follow the [Quick Start](docs/快速上手指南.md) (Chinese).

**Is my data uploaded when using Hourglass?**
Hourglass is self-hosted, so business data stays in your own database. Content is sent to external services only when you configure and enable external AI, email or bot notifications; AI endpoints are denied intranet access by default.

More Q&A in [`docs/常见问题.md`](docs/常见问题.md) (Chinese).

## Collaboration

This project evolved from a personal kanban project started by [chc2](https://gitee.com/chc2) (chenghongchang) into **Hourglass**, a private-deployment R&D collaboration workbench for small and medium teams. It is now maintained by kongxiangjin and chc2. See [`docs/项目起源.md`](docs/项目起源.md) for the origin and timeline (Chinese).

Key contributors:

- [kongxiangjin](https://github.com/kong0827) (aka 阿劲) — co-maintainer; leads product positioning, productization, overall architecture and product roadmap; named the product Hourglass; email [1351882069@qq.com](mailto:1351882069@qq.com)
- [chc2](https://gitee.com/chc2) (chenghongchang) — project creator; designed and implemented the original personal kanban project; continues to develop and expand Hourglass

## Contact

- Email: [1351882069@qq.com](mailto:1351882069@qq.com)
- GitHub: [@kong0827](https://github.com/kong0827)
- Documentation repository: [kong0827/hourglass-docs](https://github.com/kong0827/hourglass-docs)
- Questions and feedback: [GitHub Issues](https://github.com/kong0827/hourglass-docs/issues)

Please report documentation errors, feature suggestions and usage questions via GitHub Issues; check the [FAQ](docs/常见问题.md) first. The product source code is not public, so external code PRs are not accepted at this time.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE): **source-available, no commercial use**. This is not OSI-approved open source.

- **Permitted**: use, modification and distribution for noncommercial purposes — personal study, research, experimentation, hobby projects; and use by charitable organizations, educational institutions, public research organizations, public safety or health organizations, environmental protection organizations and government institutions, regardless of funding.
- **Not permitted**: any commercial use — running the software in business operations, offering the software or services based on it for a fee, or using it in client delivery projects.
- **Commercial licensing**: enterprise intranet deployments, client delivery and paid pilots require a separate commercial license from the copyright holders (email [1351882069@qq.com](mailto:1351882069@qq.com), GitHub [@kong0827](https://github.com/kong0827)).
- Copyright, project history and contributor license terms: see [NOTICE](NOTICE). Trademarks (the "Hourglass" name and logo) are not licensed.
- Bundled third-party libraries (Univer, SheetJS, SunEditor, marked, DOMPurify, React, RxJS) and backend dependencies remain under their original open-source licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
