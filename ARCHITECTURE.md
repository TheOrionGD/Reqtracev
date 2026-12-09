# System Architecture — Reqtracev

```mermaid
flowchart LR
    classDef ui fill:#F8F6F0,stroke:#C0C0C0,stroke-width:2px,color:#414A4C
    classDef core fill:#414A4C,stroke:#D4AF77,stroke-width:2px,color:#F8F6F0

    App["Android App (app/ + build.gradle.kts)"]:::ui --> Roles["Role-Based Screens (PAGE_LIST_AND_ROLES.txt)"]:::core
```
