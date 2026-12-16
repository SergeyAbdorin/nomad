# Nomad — VPN Infrastructure Management Platform

[Русская версия](README.ru.md)

Nomad is a platform for deploying and managing VPN infrastructure
on self-hosted or rented servers.

The web interface allows you to provision and configure servers,
manage traffic routing, and control user access. Once the platform
is deployed, there is no need to manually edit configuration files
on individual servers.

The source code is maintained in a private repository.
This repository provides an overview of the architecture,
core features, and management interface.

## How It Works

Each device receives a unique subscription URL that can be added
to a VPN client. The client automatically fetches its configuration
and keeps it up to date.

User traffic reaches an entry server (Ingress), travels through
a secure tunnel to an exit server (Egress), and accesses
the internet from there.

The platform supports multiple ingress and egress servers
across different countries and hosting providers.
Traffic is distributed between them according to routing rules.

![System architecture](screenshots/architecture.png)

## Key Features

- **Centralized configuration management.**
  When servers are added, replaced, or disabled, users do not
  need to update their settings manually. Changes are applied
  the next time the client refreshes its subscription.

- **Multiple connection protocols.**
  Ingress servers can support different protocols, allowing
  clients to maintain connectivity when one of them
  becomes unavailable.

- **Flexible traffic routing.**
  Traffic to specific destinations can be routed through
  servers in different countries, sent directly, or blocked.

- **Device-level access management.**
  Each device has its own subscription. Access can be revoked
  for an individual device without affecting other devices.

- **Infrastructure automation.**
  Server provisioning, configuration, and updates are managed
  through a single interface.

## Infrastructure Management

To add a new server, simply specify its address and select
its role. The platform automatically provisions the server
and tracks its readiness.

Server configurations are generated centrally. An agent running
on each server fetches the latest configuration and applies
the changes.

Servers can be added, replaced, or removed as needed,
making it possible to scale the infrastructure and adapt
it to changing requirements.

## Web Interface

### Server Management

The server management page displays all registered servers,
their roles, regions, hosting providers, and current status.

The interface allows administrators to add servers,
update their settings, exclude them from client configurations,
and disable them.

![Server management](screenshots/nodes.png)

### Routing Rules

Routing rules determine which servers handle traffic
to specific destinations.

Each rule has a configurable priority, matching conditions,
and routing action. Rules can be edited, temporarily disabled,
or deleted.

![Routing rules](screenshots/routing-rules.png)

---

All data shown in the screenshots is for demonstration purposes.
IP addresses are taken from ranges reserved for documentation.
