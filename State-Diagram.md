```mermaid
---
title: Node with Text
---
flowchart TD
    Draft --> InReview
    InReview -->|Approved| Approved
    InReview -->|Changes requested| Draft
    Approved --> InProgress
    InProgress --> Blocked
    Blocked --> InProgress
    InProgress --> Done
    Done --> Archived

```

```mermaid
---
title: Node with Text
---
stateDiagram-v2
    [*] --> Draft
    Draft --> InReview
    InReview --> Approved : approve
    InReview --> Draft : request changes
    Approved --> InProgress
    InProgress --> Blocked
    Blocked --> InProgress
    InProgress --> Done
    Done --> Archived
    Archived --> [*]
```