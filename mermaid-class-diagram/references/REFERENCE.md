# Mermaid Class Diagram Syntax Reference

> Source: https://mermaid.js.org/syntax/classDiagram.html

### Basic Structure

```mermaid
classDiagram
    class Animal {
        +String name
        +int age
        +makeSound() void
    }
```

### Defining Classes

Two ways to define a class:

```
class Animal
Vehicle <|-- Car
```

Class names must use only alphanumeric characters, underscores, and dashes.

**Class labels** (display name separate from id):
```
class Animal["Animal 🐾"] {
    +String name
}
```

### Defining Members

**Colon syntax** (one member at a time):
```
Animal : +String name
Animal : +makeSound()
```

**Brace syntax** (multiple members at once):
```
class Animal {
    +String name
    +int age
    +makeSound() String
}
```

**Return types** — add after the closing `)` with a space:
```
+getAge() int
+getName() String
```

**Generic types** — use `~` (tilde):
```
+List~String~ tags
+getItems() List~Item~
```

### Visibility Modifiers

| Symbol | Meaning          |
|--------|------------------|
| `+`    | Public           |
| `-`    | Private          |
| `#`    | Protected        |
| `~`    | Package/Internal |

**Additional classifiers** (appended after `()` or return type):
- `*` — Abstract: `draw()*` or `draw() void*`
- `$` — Static: `create()$` or `count int$`

### Relationship Types

```
[ClassA][Arrow][ClassB]
[ClassA][Arrow][ClassB]:Label
[ClassA] "cardinality1" [Arrow] "cardinality2" [ClassB]:Label
```

| Arrow   | Relationship  |
|---------|---------------|
| `<\|--` | Inheritance   |
| `*--`   | Composition   |
| `o--`   | Aggregation   |
| `-->`   | Association   |
| `--`    | Link (solid)  |
| `..>`   | Dependency    |
| `..\|>` | Realization   |
| `..`    | Link (dashed) |

Arrows are reversible: `--|>`, `--*`, `--o`, `<--`, etc.

**Two-way relations:**
```
ClassA "1" *-- "many" ClassB : contains
```

**Lollipop interfaces:**
```
bar ()-- foo
```

### Cardinality

Place within quotes near the arrow:
```
Customer "1" --> "0..*" Order : places
```

Options: `1`, `0..1`, `1..*`, `*`, `n`, `0..n`, `1..n`

### Annotations

```
<<Interface>>
<<Abstract>>
<<Service>>
<<Enumeration>>
```

Usage:
```
class Shape {
    <<Interface>>
    +draw() void
}
```

Or on a separate line:
```
class Shape
<<Interface>> Shape
```

### Namespaces

```
namespace Payments {
    class Invoice {
        +float total
    }
    class Receipt
}
```

### Direction

```mermaid
classDiagram
    direction LR
```

Options: `TB` (top-bottom, default), `BT`, `LR`, `RL`

### Comments

```
%% This is a comment
```

### Notes

```
note "This is a global note"
note for ClassName "Note about this class"
```

### Styling

```
classDef highlight fill:#f9f,stroke:#333,stroke-width:2px
cssClass "ClassName" highlight
```

Or inline with `:::`:
```
class Animal:::highlight
```

### Example

```mermaid
classDiagram
    direction LR

    class UserService {
        <<Service>>
        -UserRepository repo
        +register(email String, password String) User
        +login(email String) String
    }

    class User {
        +String id
        +String email
        +String passwordHash
        +createdAt DateTime
    }

    class UserRepository {
        <<Interface>>
        +findById(id String) User
        +save(user User) void
    }

    class PostgresUserRepository {
        -DbConnection conn
        +findById(id String) User
        +save(user User) void
    }

    UserService --> UserRepository : uses
    UserRepository <|.. PostgresUserRepository : implements
    UserService ..> User : creates
    UserRepository --> User : returns
```
