# Uptaris project report

**Author:** Linas Aleksandravičius, IFF-3/2  
**Course:** T120B165 Web Application Design, Kaunas University of Technology

## 1. Problem description

### 1.1. System purpose

Uptaris brings server records, service checks, and incident management into one place. An operator can select a server, view its monitors, and follow the history of related disruptions. Server and monitor states are updated manually.

The three main objects form a hierarchy:

- One server has many monitors.
- One monitor has many incidents.

A server record stores its address, operating system, and state. A monitor describes the check type, target, interval, and expected result. An incident records the disruption, severity, state, start time, and end time.

### 1.2. Functional requirements

| User | Available actions |
| --- | --- |
| Visitor | View the public summary, register, and sign in. |
| Viewer | View their servers, monitors, incidents, and dashboard. |
| Operator | Create, view, update, and delete their servers, monitors, and incidents. |
| Administrator | Manage all resources, list users, change their roles, and delete accounts. |

Server, monitor, and incident lists support filtering and pagination. Users can navigate from a resource to its related records. The dashboard shows counts of servers, monitors, and open incidents within the user's access scope.

Registered users can sign out, set or change their password, connect or disconnect Google and GitHub accounts, manage passkeys, enable two-factor authentication, and obtain backup codes. Sessions refresh without requiring another sign-in.

## 2. System architecture

The static React frontend is hosted on Cloudflare Pages. A SparkedHost VPS runs nginx, the Go API, and PostgreSQL.

![Uptaris UML deployment diagram](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/diagrams/deployment.jpg)

## 3. User interface design

The following three SVG wireframes are paired with screenshots of the implemented interface.

### 3.1. Server list

The status filters, server table, and add button remain in their planned positions. The implementation also lets users choose how many rows appear on a page.

**Wireframe**

![3.1. Server list — wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/servers.svg)

**Implementation**

![3.1. Server list — implementation](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-servers.png)

### 3.2. Server monitors

Server details appear above the monitor table. In the implementation, type and status filters sit in the table header beside the add button.

**Wireframe**

![3.2. Server monitors — wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/server-monitors.svg)

**Implementation**

![3.2. Server monitors — implementation](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-server-monitors.png)

### 3.3. Incident creation

The dialog keeps the planned field order: state, title, severity, and description. Save and close buttons appear below the form.

**Wireframe**

![3.3. Incident creation — wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/incident-dialog.svg)

**Implementation**

![3.3. Incident creation — implementation](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-add-incident.png)

## 4. API specification

The separate [api-spec.yaml](https://github.com/Linux123123/uptaris/blob/main/api-spec.yaml) file describes the API in OpenAPI 3.1 format. It contains request and response schemas, authentication methods, response codes, and examples.

The [API reference](API-Reference) gives a request, response, and possible response codes for each method. It covers all 45 application operations. Sign-in examples show both a completed sign-in and one awaiting a second factor. WebAuthn examples mark the values supplied by the browser.

## 5. Conclusions

1. Using a REST API separated the server and client parts of the system. The React application can use the API without depending on its Go implementation, and other clients or integrations can use the same endpoints.

2. Go made it straightforward to build a server application that can be compiled and deployed easily. Static typing caught some mistakes before they could appear at runtime.

3. Gin provided the basic HTTP routing and middleware mechanisms without adding many framework abstractions. The application still needed its own structure for layers, validation, and error handling.

4. React's component model made interface elements quick to build and reuse. Separate pages and features did not require the same UI code to be written again.

5. TanStack Router, Query, Form, and Table covered most of the frontend's routing, data management, forms, and tables. Their detailed documentation reduced the time needed to implement these features.

6. shadcn components sped up interface development and provided a sound starting structure. Their default themes and component design remain recognizable, which makes the interface harder to distinguish from similarly built applications.

7. JWTs made authenticated API requests straightforward without storing the state of each access token on the server. A JWT alone, however, does not provide a good way to revoke an issued token immediately.

8. Database-backed authentication sessions addressed that JWT limitation. After sign-out or session revocation, the system can reject tokens associated with that session and manage sign-ins separately.

9. PostgreSQL's relational model fits Uptaris because users, servers, monitors, incidents, and authentication sessions have clear relationships. Database constraints can enforce those relationships.

10. The static React frontend can be deployed independently of the Go API. Cloudflare Pages removes the need for a separate static-file server, supports automated deployment, and keeps the frontend infrastructure simpler.

11. Separate frontend and backend deployment gives more flexibility, but it also requires additional configuration for CORS, cookies, domains, and authentication that a monolithic application would not need.

12. Clear separation between API routes, handlers, middleware, authentication, and data layers reduced coupling and made the backend easier to extend and maintain.

13. The hardest parts of the project were authentication, authorization, session management, validation, security restrictions, and correct HTTP error handling rather than CRUD operations. These parts required more attention than the core record-management logic.
