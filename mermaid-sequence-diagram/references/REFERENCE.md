# Mermaid Sequence Diagram Syntax Reference

> Source: https://mermaid.js.org/syntax/sequenceDiagram.html

## Basic Structure

```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server
    A->>B: Request
    B-->>A: Response
```

## Participant Types

| Keyword       | Renders as        |
|---------------|-------------------|
| `participant` | Rectangle box     |
| `actor`       | Stick figure      |
| `boundary`    | Boundary symbol   |
| `control`     | Control symbol    |
| `entity`      | Entity symbol     |
| `database`    | Database cylinder |
| `collections` | Collections symbol|
| `queue`       | Queue symbol      |

**Aliases** — use `as` to give a display label:
```
participant svc as Payment Service
actor u as User
```

**Explicit ordering** — declare participants at the top in desired order:
```mermaid
sequenceDiagram
    participant UI
    participant API
    participant DB
```

**Dynamic creation/destruction:**
```
create participant C
A->>C: Hello
destroy C
C-->>A: Bye
```

**Grouping with boxes:**
```
box Aqua Frontend
    participant UI
    participant Cache
end
box rgb(200,200,255) Backend
    participant API
    participant DB
end
```

## Message Arrow Types

| Arrow    | Meaning                              |
|----------|--------------------------------------|
| `->`     | Solid line, no arrowhead             |
| `-->`    | Dotted line, no arrowhead            |
| `->>`    | Solid line with arrowhead            |
| `-->>`   | Dotted line with arrowhead           |
| `<<->>` | Solid bidirectional arrowhead        |
| `<<-->>` | Dotted bidirectional arrowhead      |
| `-x`     | Solid line with cross (lost message) |
| `--x`    | Dotted line with cross               |
| `-)`     | Solid line, open arrow (async)       |
| `--)`    | Dotted line, open arrow (async)      |

## Activations

Show when a participant is actively processing:

```
A->>+B: Request
B-->>-A: Response
```

Or as separate declarations:
```
activate B
B-->>A: Processing
deactivate B
```

Activations can be stacked (nested calls):
```
A->>+B: Call
B->>+C: Sub-call
C-->>-B: Result
B-->>-A: Final result
```

## Notes

```
Note right of A: This is a note
Note left of B: Another note
Note over A,B: Spans two participants
```

## Control Flow

**Conditional (alt/else):**
```
alt Success
    A->>B: OK
else Failure
    A->>B: Error
end
```

**Optional (if without else):**
```
opt Retry
    A->>B: Retry request
end
```

**Loop:**
```
loop Every 5 seconds
    A->>B: Poll
    B-->>A: Status
end
```

**Parallel:**
```
par Async writes
    A->>B: Write log
and
    A->>C: Write metric
end
```

**Critical region with error handling:**
```
critical Acquire lock
    A->>DB: Lock row
option Timeout
    A->>A: Retry
option Deadlock
    A->>A: Abort
end
```

**Break (exception/early exit):**
```
break Token expired
    A->>Auth: Refresh token
end
```

## Background Highlighting

```
rect rgb(200, 240, 200)
    A->>B: Step 1
    B-->>A: Done
end

rect rgba(255, 0, 0, 0.1)
    A->>B: Error path
end
```

## Comments

```
%% This is a comment
```

## Sequence Numbers

Auto-number each arrow:
```mermaid
sequenceDiagram
    autonumber
    A->>B: First
    B-->>A: Second
```

## Example — Auth + API Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Web App
    participant Auth as Auth Service
    participant API as API Gateway
    participant DB as Database

    rect rgb(230, 240, 255)
        Note over User,Auth: Authentication Phase
        User->>UI: Login (email, password)
        UI->>+Auth: POST /auth/login
        Auth->>DB: Lookup user
        DB-->>Auth: User record
        Auth-->>-UI: JWT token
        UI-->>User: Logged in
    end

    rect rgb(230, 255, 230)
        Note over UI,DB: Data Fetch Phase
        User->>UI: Load dashboard
        UI->>+API: GET /dashboard (Bearer token)
        API->>Auth: Validate token
        Auth-->>API: Valid
        API->>+DB: Query data
        DB-->>-API: Results
        API-->>-UI: 200 OK + data
        UI-->>User: Render dashboard
    end
```
