# Functional Requirements and User Roles

## System purpose

Project goal: build a system for monitoring status and availability of servers and services running on them.

The system consists of a web application and REST API. Operators add servers, describe HTTP, TCP, or ICMP monitors, and manually update status and record incidents. Automatic network checks and automatic incident recovery are outside the agreed scope. This is an explicit exception to the automatic checks described in the original project proposal.

Core domain objects:

- **Server** — monitored server.
- **Monitor** — availability check assigned to a server.
- **Incident** — disruption recorded by a monitor.

Objects are connected through relationships: one server can have many monitors, and one monitor can have many incidents.

## Functional requirements

### Unregistered user

- View public system status page.
- Register.
- Sign in.

### Registered user

- Sign out.
- View available servers.
- View server monitors.
- View monitor incidents.
- Filter and paginate server, monitor, and incident lists.
- View dashboard with summarized server, monitor, and incident information.

### Operator

- Perform every user action.
- Add, edit, and delete servers.
- Create, edit, and delete server monitors.
- Create, edit, and delete monitor incidents.

### Administrator

- Perform every operator action.
- View system users.
- Manage every user's servers, monitors, and incidents.
- Delete system users.

---

[Home](https://github.com/Linux123123/uptaris/wiki/Home) · [Requirements and roles](https://github.com/Linux123123/uptaris/wiki/Functional-Requirements-and-User-Roles) · [![lt-LT](https://flagcdn.com/24x18/lt.png) Lietuviškai](https://github.com/Linux123123/uptaris/wiki/Functional-Requirements-and-User-Roles-lt-LT) · [Repository](https://github.com/Linux123123/uptaris)
