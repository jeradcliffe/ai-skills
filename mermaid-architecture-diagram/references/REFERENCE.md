# Mermaid Architecture Diagram Syntax Reference

> Source: https://mermaid.js.org/syntax/architecture.html
> Requires Mermaid v11.1.0+

## Basic Structure

```mermaid
architecture-beta
    group {groupId}({icon})[{label}]
    service {serviceId}({icon})[{label}]
    {serviceId}:{side} {arrow} {side}:{serviceId}
```

All four building blocks — `group`, `service`, `edge`, `junction` — can be declared in any order, but an identifier must be declared before it is referenced by another component.

---

## Groups

Declare a logical boundary (VPC, region, tier, etc.):

```
group public_api(cloud)[Public API]
```

Nest a group inside another with `in`:

```
group private_api(cloud)[Private API] in public_api
```

---

## Services

Declare a node (service, resource, component):

```
service database1(database)[My Database]
```

Place inside a group with `in`:

```
service database1(database)[My Database] in private_api
```

---

## Edges

### Syntax

```
{serviceId}:{side} {arrow} {side}:{serviceId}
```

### Side Specifiers

| Value | Meaning |
|-------|---------|
| `L`   | Left    |
| `R`   | Right   |
| `T`   | Top     |
| `B`   | Bottom  |

### Arrow Types

| Arrow  | Meaning              |
|--------|----------------------|
| `--`   | No arrowhead (link)  |
| `-->`  | Arrow into right     |
| `<--`  | Arrow into left      |
| `<-->` | Bidirectional        |

### Examples

```
db:R -- L:server          %% plain link, right of db to left of server
subnet:R --> L:gateway    %% arrow pointing into gateway
client:R <--> L:api       %% bidirectional
db:T -- L:server          %% 90-degree edge
```

### Edges out of Groups

When a service is inside a group and the edge should visually exit the group boundary, append `{group}` to the service id:

```
service server[Server] in groupOne
service subnet[Subnet] in groupTwo

server{group}:B --> T:subnet{group}
```

---

## Junctions

A junction is a 4-way split node — useful for fan-out patterns:

```
junction split
service A[Service A]
service B[Service B]
service C[Service C]

A:R --> L:split
split:R --> L:B
split:B --> T:C
```

Junctions can also be placed inside a group:

```
junction hub in core_group
```

---

## Built-in Icons

`cloud`, `database`, `disk`, `internet`, `server`

Additional icons from [iconify.design](https://iconify.design) (200,000+) require a registered icon pack. Use the format `"pack:icon-name"` after registration.

---

## Configuration

**Randomize layout** (v11.14.0+) — may produce better spacing on complex diagrams:

```
%%{init: {"architecture": {"randomize": true}}}%%
architecture-beta
    ...
```

---

## Example — Three-Tier Web App on Cloud

```mermaid
architecture-beta
    group internet(internet)[Public Internet]
    group cloud(cloud)[Cloud Region]
    group frontend(cloud)[Frontend Tier] in cloud
    group backend(cloud)[Backend Tier] in cloud
    group data(cloud)[Data Tier] in cloud

    service user(internet)[User] in internet
    service cdn(server)[CDN] in frontend
    service lb(server)[Load Balancer] in frontend
    service api1(server)[API Server 1] in backend
    service api2(server)[API Server 2] in backend
    service cache(disk)[Redis Cache] in data
    service db(database)[Primary DB] in data
    service storage(disk)[Object Storage] in data

    user:R --> L:cdn
    cdn:R --> L:lb
    lb:R --> L:api1
    lb:B --> T:api2
    api1:R --> L:cache
    api2:R --> L:cache
    api1:B --> T:db
    api2:B --> T:db
    api1:T --> B:storage
```
