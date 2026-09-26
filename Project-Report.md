# Uptaris project report

**Author:** Linas Aleksandravičius, IFF-3/2  
**Course:** T120B165 Web Application Design, Kaunas University of Technology  
**Review date:** 26 September 2026

This report describes the current implementation and the remaining submission evidence. The review covered all five requirement files in the local `reqs` directory: `Kriterijai.txt`, `L0_Linas_Aleksandravicius.txt`, and `lab1.txt`–`lab3.txt`.

## 1. Problem and scope

Infrastructure operators need one place to maintain server inventory, describe service checks, and record disruptions. Uptaris connects these records through a server → monitor → incident hierarchy, with a public summary and authenticated management interface.

The original proposal describes automatic HTTP/TCP/ICMP checks. The agreed implementation scope is manual: operators update states and incidents through the UI. No scheduler, network probes, or automatic recovery logic is included. This deviation is explicit and must be considered when assessing the original proposal.

## 2. Functional requirements

Visitors can read public totals, register, and sign in. Viewers can read their own inventory, filter and paginate lists, and view a scoped dashboard. Operators can create, edit, and delete their resources. Administrators can manage every user's resources, change roles, and delete users. See [requirements and roles](Functional-Requirements-and-User-Roles).

Every domain object has multiple fields. Servers describe addresses and operating systems; monitors describe types, targets, intervals, and expected health; incidents record impact, severity, state, and timestamps. One-to-many relationships connect all three domain objects without putting users into the required chain.

## 3. Architecture and deployment

The React/Vite client is static. TanStack Router handles navigation, Query handles server state, and Form handles input. The Go/Gin API validates requests, checks access, and uses GORM with PostgreSQL. Passwords use Argon2id; signed JWTs and rotating refresh cookies provide authentication. Sentry reporting is optional. See [architecture](Architecture).

| Deployment target | Responsibility |
| --- | --- |
| Cloudflare Pages — `uptaris.linux123123.com` | HTTPS delivery of static frontend |
| SparkedHost VPS — `uptaris-api.linux123123.com` | nginx HTTPS proxy and Go API process |
| PostgreSQL on the VPS | Persistent application records and sessions |

**Deployment diagram:** the author will insert the existing UML deployment diagram here. It must show the actual browser, hosting nodes, nginx, Go process, PostgreSQL, and communication paths. No replacement diagram is claimed in this report.

Service and proxy configuration are managed outside the repository. Public deployment and successful requests to the intended domains have not been verified. Operational commands remain in [build](https://github.com/Linux123123/uptaris/blob/main/docs/build.md), [development](https://github.com/Linux123123/uptaris/blob/main/docs/development.md), and [testing](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md) guides.

## 4. User interface design

[Browse all 21 wireframes](Wireframes), covering pages, create/edit forms, detail dialogs, and delete confirmations. All wireframe UI text is English.

The interface uses a dark blue palette, Geist Variable font, SVG icons, and responsive grids. Public navigation is horizontal on desktop and collapses into a mobile menu. The authenticated console uses a collapsible sidebar. Forms use text inputs, textareas, selects, and numeric spinners. Create/edit/delete operations use dialogs; validation, loading states, and notifications provide feedback.

Each custom component has its own file. Generated shadcn compound primitives retain their original files. Repeated detail cards, filters, deletion dialogs, form options, and query refresh behavior are shared.

### 4.1 Public status wireframe

The public page displays counts without exposing server addresses or ownership. Metric cards stack on narrow screens.

![Public status wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/public-status.svg)

### 4.2 Server and monitor wireframe

The server page groups metadata above a monitor table. Type/status filters and pagination keep every monitor reachable, including inventories larger than 100 records.

![Server monitor wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/server-monitors.svg)

### 4.3 Incident form wireframe

The incident dialog groups state, title, severity, and description. Inputs have linked labels and validation messages; submission is disabled while saving.

![Incident dialog wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/incident-dialog.svg)

The SVG designs were rendered and inspected.

### 4.4 Actual interface screenshots

[Browse all 24 screenshots](Screenshots), captured from the local app on 2026-09-26 using the production frontend build. They cover pages, forms, detail and delete dialogs, and mobile navigation. All UI text is English.

![Public status](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/public-status.png)

![Server monitors](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/server-monitors.png)

![Add incident](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/add-incident.png)

![Mobile navigation](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/mobile-navigation.png)

## 5. API and verification

The API exposes 26 application operations, including 15 domain CRUD/list operations. Resource paths preserve parent-child scope. Lists include pagination and hypermedia links; the dashboard combines multiple entity counts. [API reference](API-Reference) links to the generated OpenAPI schemas, request examples, and response codes.

After the package refactor, all 26 API operations were exercised against a local API process: response codes matched expectations and temporary records were deleted. Additional checks covered roles, ownership, validation rollback, descendant deletion, session revocation, and 36 concurrent PATCH pairs. OpenAPI operation contracts remained unchanged apart from package-qualified schema names. The repository [testing guide](https://github.com/Linux123123/uptaris/blob/main/docs/testing.md) documents manual verification through Swagger UI. These checks do not establish public deployment.

| Requirement group | Evidence / result |
| --- | --- |
| Three domain objects, complete CRUD/list, nested hierarchy | Models, migrations, nested handlers, manual walkthrough |
| Pagination, filtering, hypermedia, composite resource | Shared list/filter helpers, domain links, dashboard; monitor UI pagination and filters added |
| Meaningful database data | Demo seeding creates at least five servers, monitors, and incidents in an empty database |
| Rapid API demonstration and OpenAPI | Swagger UI, 26-operation walkthrough, generated schemas and examples |
| Registration/login/logout, JWT, refresh, roles, ownership | Auth service; session, role, and ownership checks passed during review |
| UI CRUD, responsive layout, icons, images, font, animation, dialogs | Implemented components and styles; desktop and mobile views captured and visually reviewed |
| Public frontend/backend hosting | Deployment instructions documented; publication and public URL checks pending |
| Report and three wireframes | This report and 21 editable English SVG designs |
| UML deployment diagram | Author's existing diagram awaiting insertion |
| Actual interface screenshots | 24 browser captures in the screenshot gallery |
| Automatic checks from initial proposal | Explicitly excluded by agreed manual scope |

Automated checks cover TypeScript, ESLint, formatting, production builds, Go vet, staticcheck, and dependency vulnerability checks. The repository contains no Go test files, browser test suite, or Postman collection. API behavior is verified manually using the testing guide. The checks performed during this review do not replace a maintained regression suite.

## 6. Conclusions

1. The domain hierarchy makes each monitor and incident traceable to its server and gives the API a clear scope for access checks.
2. Shared presentation and request helpers reduce repeated logic; monitor filtering and pagination remove the previous 100-record UI limit.
3. Session checks and refresh rotation let users stay signed in while allowing logout and administrator changes to revoke access.
4. The application supports manual operational records. Automated availability measurement is outside the agreed scope, so recorded status must not be interpreted as probe evidence.
5. Deployment instructions and bilingual documentation support the remaining handoff. Public hosting and insertion of the author's deployment diagram remain necessary before claiming all submission evidence is complete.

---

[Home](Home) · [Architecture](Architecture) · [API reference](API-Reference) · [Lietuviškai](Project-Report-lt-LT)
