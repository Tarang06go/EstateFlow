# EstateFlow

![EstateFlow desktop showing the portfolio dashboard](docs/showcase/banner.png)

**Property and rental management for Windows.** Follow a lease from its first monthly charge through partial receipts, overdue balances and operating income.

[Download for Windows](https://github.com/Tarang06go/EstateFlow/releases/latest) · [Screenshot tour](#desktop-tour) · [Database and first sign-in](docs/RELEASE_AND_BACKUP.md) · [Builds](https://github.com/Tarang06go/EstateFlow/actions/workflows/windows.yml)

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/java/java-original.svg" height="32" alt="Java"> **Java 25 · JavaFX 25** &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/mysql/mysql-original.svg" height="32" alt="MySQL"> **MySQL 8.4 · JDBC** &nbsp; <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/maven/maven-original.svg" height="32" alt="Maven"> **Maven · jpackage**

## Desktop tour

![Five-screen animated tour of EstateFlow](docs/showcase/tour.gif)

This 15-second slideshow uses actual application captures. Select a screen for the full-size image.

| Portfolio overview | Rent ledger | Operating income |
|---|---|---|
| [![Dashboard](docs/showcase/overview.png)](docs/showcase/overview.png) | [![Charges and receipts](docs/showcase/ledger.png)](docs/showcase/ledger.png) | [![Profitability](docs/showcase/profitability.png)](docs/showcase/profitability.png) |
| Compare billed and collected rent with occupancy. | Inspect partial receipts and see which payments were voided. | Compare cash received with recorded operating expenses. |

| Deposits | Property assistant | Sign-in |
|---|---|---|
| [![Deposits](docs/showcase/deposits.png)](docs/showcase/deposits.png) | [Open assistant screenshot](docs/showcase/assistant.png) | [![Login](docs/showcase/login.png)](docs/showcase/login.png) |
| Track collections, deductions and refunds separately from income. | Ask for a local, permission-checked financial summary. | Password sign-in and optional Windows face verification. The release defaults to password sign-in. |

## Try the desktop client

1. Download the Windows x64 ZIP from Releases and extract the entire folder. Java is bundled.
2. Use a **fresh disposable MySQL 8.4 instance** for a demo. Apply the [schema](db/schema.sql) and migrations v1.1 through v1.8 in the [setup guide](docs/RELEASE_AND_BACKUP.md). Each script targets the estateflow schema. For sample leases, charges and receipts, run the [sample dataset](db/seed.sql) once on the newly initialized, empty instance.
3. Copy [the connection template](db/db.properties.example) to `%USERPROFILE%\.estateflow\db.properties` and enter your demo database connection details. Open the extracted EstateFlow executable and follow the first administrator setup in the guide.

## Inside the application

```mermaid
flowchart LR
    UI[JavaFX and FXML] --> C[Controllers] --> S[Services]
    S --> A[Authorization and transaction rules]
    S --> D[DAO interfaces] --> J[JDBC implementations] --> M[(MySQL)]
```

Creating an agreement generates its monthly charges in one transaction. Recording a payment locks the charge before comparing the payment with its outstanding balance. Additional modules cover maintenance requests, vendors, work orders, inspections and documents.

```mermaid
erDiagram
    OWNER ||--o{ PROPERTY : owns
    PROPERTY ||--o{ RENTAL_AGREEMENT : leased_under
    TENANT ||--o{ RENTAL_AGREEMENT : signs
    RENTAL_AGREEMENT ||--o{ RENT_CHARGE : generates
    RENT_CHARGE ||--o{ PAYMENT : receives
    PROPERTY ||--o{ MAINTENANCE_REQUEST : requires
    TENANT o|--o{ MAINTENANCE_REQUEST : reports
```

[Architecture](docs/4.EstateFlow_Architecture.pdf) · [Database migrations](db/migrations) · [Facial verification and limitations](docs/FACIAL_VERIFICATION_IMPLEMENTATION_STATUS.md)

## Build from source

On Windows x64 with JDK 25 and Maven installed, run `mvn verify` for the default test suite or `mvn javafx:run` for development. The [integration test instructions](db/test-schema-setup.md) cover the separate MySQL test schema. Run `./scripts/package-windows.ps1` in PowerShell to build the portable runtime image.

[Developer handbook and configuration reference](DEVELOPMENT.md)
