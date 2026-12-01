# InventiJ — Municipal Inventory Management

### Technical Case Study | Ajuntament de Sóller

InventiJ is a Catalan-language Java desktop application developed at the Ajuntament de Sóller for municipal inventory management. It brings asset records, accounting values, fiscal-year snapshots, and reporting into one application.

**Project type** · Municipal software development  
**Role** · Backend Software Developer

> This documentation-only case study describes the application's design and key workflows. The source code, physical database schema, and municipal data remain private.

## 1. Project Overview

Municipal inventory covers records with different information needs. A laptop needs equipment details, a building needs property details, and a right or a revertible asset has its own legal context. Staff also need to work with the current inventory and review what was captured for a fiscal year.

InventiJ uses a common asset record with subtype-specific details. A Catalan desktop interface provides institution-scoped views for movable assets, real property, real and personal rights, securities, and revertible assets. Staff can filter records, open asset details, and work with inventory snapshots by fiscal year.

## 2. Technology Stack

| Area | Technologies |
|---|---|
| Language and build | Java 17, Maven |
| Desktop UI | JavaFX, FXML |
| Application framework | Spring Boot |
| Persistence | Spring JDBC, SQLite |
| Reporting | Apache PDFBox, TSV export |

## 3. System Architecture

JavaFX provides the desktop views and controllers. Spring Boot supplies dependency injection and service transactions within the same application. Application services validate operations and coordinate workflows. Repositories use Spring JDBC to map records from SQLite.

```mermaid
flowchart TD
    User["Inventory staff"] --> UI["Catalan desktop UI<br/>JavaFX and FXML"]
    UI --> Services["Application services<br/>Validation and transactions"]
    Services --> Repositories["Repositories<br/>Spring JDBC"]
    Repositories --> Database[("Local SQLite database")]
    UI --> Reporting["Reporting services"]
    Reporting --> Files["PDF reports and TSV exports"]
```

## 4. Key Engineering Features

### Shared records with subtype details

Common information lives in a shared asset record. Specialized records hold fields for assets such as vehicles, IT equipment, machinery and tools, or movable cultural assets. The movable-asset registration workflow generates an inventory code and saves the shared and subtype records in one transaction. Retirement has a dedicated workflow that records the change in asset history.

### Fiscal-year snapshots and accounting

An inventory snapshot saves selected asset and accounting values for a fiscal year so they can be reviewed after the live records change. A draft can be recaptured. Preparing a year for closure requires an eligible snapshot and moves the year to pending approval. Opening the next fiscal year finalizes the previous year and calculates new book values where the accounting setup supports automatic calculation, including straight-line depreciation.

### Reports from filtered results

The movable-assets view exports the current filtered rows as TSV or PDF. The PDF includes the institution, fiscal year, and active filters so the reader can interpret the results. The snapshot view also offers exports for captured asset rows.

## 5. Engineering Challenges

**Handling overlapping edits.** Selected asset updates check the record's last-update timestamp before saving, so an older edit cannot silently overwrite a newer change.

**Maintaining dated asset history.** Location and valuation records can change over time. SQLite enforces date-range rules to prevent overlapping periods in those histories.

## 6. Project Outcome

The implementation brings asset search and maintenance, fiscal-year snapshots, and reporting together in a single desktop application. My work covered the relational model, layered Java application, Catalan JavaFX screens, and workflows for managing and reporting on inventory.

---

**Developer** · Josep Méndez
