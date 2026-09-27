# Uptaris project report

**Author:** Linas Aleksandravičius, IFF-3/2  
**Course:** T120B165 Web Application Design, Kaunas University of Technology

## 1. Problem description

### 1.1 System purpose

Uptaris provides a shared place to record servers, describe service checks and manage incidents. An operator can find a server, view its monitors and follow the history of related disruptions. Server and monitor states are maintained manually.

The three main objects form a hierarchy: one server has many monitors, and one monitor has many incidents. A server stores its address, operating system and state. A monitor describes the check type, target, interval and expected result. An incident records the disruption, severity, state and start and resolution times.

### 1.2 Functional requirements

| User | Available actions |
| --- | --- |
| Visitor | View public totals, register and sign in. |
| Viewer | View their servers, monitors, incidents and dashboard. |
| Operator | Create, view, update and delete their servers, monitors and incidents. |
| Administrator | Manage all resources, list users, change roles and delete accounts. |

Server, monitor and incident lists support filtering and pagination. Detail views link to related objects. The dashboard combines server, monitor and open-incident counts within the user's access scope.

Registered users can sign out, set or change their password, connect or disconnect Google and GitHub accounts, manage passkeys, and configure authenticator codes and backup codes. The session can be refreshed without signing in again. Removing a sign-in method must leave another working method.

## 2. System architecture

The planned deployment places the static React frontend on Cloudflare Pages. A SparkedHost VPS runs nginx, the Go API and PostgreSQL. The browser uses HTTPS; nginx forwards API requests to the Go process.

<!-- Insert the author's existing UML deployment diagram here. -->

## 3. User interface design

The following three SVG wireframes are paired with screenshots captured from the local application. The interface text is in English.

### 3.1 Server list

The status filters, server table and add button retain their planned positions. The implementation also lets the user choose the number of rows per page.

**Wireframe**

![3.1 Server list — wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/servers.svg)

**Implementation**

![3.1 Server list — implementation](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-servers.png)

### 3.2 Server monitors

Server details remain above the monitor table. In the implementation, type and status filters share the table header with the add button.

**Wireframe**

![3.2 Server monitors — wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/server-monitors.svg)

**Implementation**

![3.2 Server monitors — implementation](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-server-monitors.png)

### 3.3 Incident creation

The dialog keeps the planned field order: state, title, severity and description. Save and close actions sit below the form.

**Wireframe**

![3.3 Incident creation — wireframe](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/wireframes/incident-dialog.svg)

**Implementation**

![3.3 Incident creation — implementation](https://raw.githubusercontent.com/wiki/Linux123123/uptaris/assets/screenshots/report-add-incident.png)

## 4. API specification

The separate [api-spec.yaml](https://github.com/Linux123123/uptaris/blob/main/api-spec.yaml) file describes the API in OpenAPI 3.1 format. It includes request and response schemas, authentication, response codes and examples.

The [API reference](API-Reference) provides a request, response and list of possible response codes for every method: 45 application operations under `/api/v1` and the `/healthz` endpoint. Examples cover both completed sign-in and a pending second factor. WebAuthn examples identify the values supplied by the browser.

## 5. Conclusions

1. The server–monitor–incident hierarchy keeps each disruption connected to a specific service and server. Users can move from an overview to the relevant incident without searching separate lists.
2. Roles and ownership checks separate viewing, maintenance and administration. Operators can manage their own records while administrators retain access across accounts.
3. Filtered, paginated tables and focused dialogs support the main record-management tasks. The three comparisons show how the planned layouts became working screens, including the added page-size control.
4. The OpenAPI file and method examples describe the same API used by the interface. They give another client enough information to form requests and handle successful responses, validation failures and authentication steps.
5. Uptaris supports manual incident tracking. Its summaries reflect recorded states, so keeping them useful depends on operators updating records when a service changes state.
