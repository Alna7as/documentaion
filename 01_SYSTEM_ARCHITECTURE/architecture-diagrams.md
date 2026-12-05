# Architecture Diagrams

## Component diagram
```mermaid
flowchart TB
    subgraph Client
        B[Browser / PWA]
        D[Windows Launcher]
        Q[QZ Tray]
    end
    subgraph App[Sellona PHP Monolith]
        P[pages/*.php]
        A[ajax/*.php]
        I[includes/*.php]
        SVC[app/Services + Templates]
        AI[app/Platform/AI]
        CFG[config + bootstrap]
    end
    DB[(SQL Server)]
    OR[OpenRouter AI API]

    D --> B
    B --> P
    B --> A
    P --> I
    P --> SVC
    A --> AI
    P --> CFG
    A --> CFG
    I --> DB
    P --> DB
    AI --> DB
    AI --> OR
    B --> Q
```

## Module dependency (high level)
```mermaid
flowchart LR
    Sales --> Products
    Sales --> Customers
    Sales --> Inventory
    Sales --> Accounting
    Sales --> Treasury
    Purchases --> Products
    Purchases --> Suppliers
    Purchases --> Inventory
    Purchases --> Accounting
    Returns --> Sales
    Returns --> Purchases
    Returns --> Inventory
    Returns --> Accounting
    Payroll --> HR
    Payroll --> Accounting
    Expenses --> Treasury
    Expenses --> Accounting
    Dashboard --> Sales
    Dashboard --> Purchases
    Dashboard --> Inventory
    Dashboard --> Customers
    Dashboard --> Suppliers
    AI --> DashboardData
```
