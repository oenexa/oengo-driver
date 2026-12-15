# Architecture Specification: oengo-driver

> **Domain:** Commerce/Fleet  
> **Status:** APPROVED & ACTIVE  
> **Classification:** Enterprise Architecture Baseline  

## 1. Domain Purpose & Responsibilities
Driver and courier mobile application for order dispatch, turn-by-turn navigation, delivery proof, and earnings tracking

## 2. Architectural Boundaries & Invariants
- **Single Responsibility:** oengo-driver manages exclusively its bounded context.
- **Data Sovereignty:** Exclusively owns its datastore (db_oengo_driver). Zero cross-service database access.
- **Inter-service Communication:** Strictly via REST/gRPC synchronous APIs or CloudEvents asynchronous message bus.
- **Secret Management:** Dynamically fetched via Vault; zero static credentials.

## 3. Component Architecture & Data Flow
```mermaid
flowchart LR
    Client["Client / API Gateway"] -->|"REST / gRPC"| Service["oengo-driver"]
    Service -->|"Read/Write"| DB[("Private Datastore")]
    Service -->|"CloudEvents"| Kafka["Kafka / NATS Event Bus"]
```
