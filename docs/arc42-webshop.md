# MonolithicWebshop – arc42 (Kapitel 4, 5, 9)

---

# 4. Solution Strategy

**Zerlegung:** Der Monolith wird nach fachlichen Geschäftsfähigkeiten in drei eigenständige Services geschnitten: **User**, **Product** und **Order**. Ein **API Gateway** davor ist der einzige Einstiegspunkt für das Frontend.

**Daten:** Jeder Service besitzt eine eigene MySQL-8.0-Datenbank (`user_db`, `product_db`, `order_db`) mit eigenen Credentials und Migrationen. Keine gemeinsamen Tabellen, keine Cross-DB-Joins, keine Foreign Keys über Service-Grenzen. Order speichert Produktname und Preis als Snapshot.

**Kommunikation:** Synchron per REST für Reads und Commands mit Sofortantwort; asynchron per Events für Seiteneffekte und Zustandsänderungen. Events sind at-least-once, Consumer sind idempotent.

**Konsistenz:** Der Checkout läuft als **orchestrierte Saga** im Order Service. Jede Service-Transaktion bleibt lokal; die Outbox garantiert, dass DB-Commit und Event-Publikation zusammenpassen. Fehler werden kompensiert (Lager freigeben, Bestellung stornieren).

**Sicherheit:** Login über einen managed OIDC-Provider (Cognito, lokal Keycloak). Das Gateway validiert das JWT; die Services prüfen die Ressourcen-Ownership.

**Betrieb:** Serverless auf AWS: API Gateway, Lambda, Aurora Serverless v2 (MySQL), EventBridge, SQS mit DLQ, S3/CloudFront für das Frontend.

**Migration:** Strangler Fig. Zuerst das Gateway vor den Monolithen, dann User → Product → Order extrahieren, am Ende den Monolithen abschalten.

**Qualitätsziele:** unabhängige Deploybarkeit, Fehlerisolierung, skalierbare Produkt-Reads, korrekter Checkout (kein Überverkauf, keine Doppelzahlung), Sicherheit, niedrige Betriebskosten.

---

# 5. Building Block View

## 5.1 Whitebox Overall System

```mermaid
flowchart LR
    buyer([Buyer]) --> web["Webshop Client<br/>(SPA)"]
    web -->|HTTPS/JSON| gw["API Gateway<br/>JWT, Routing, Rate Limit"]

    gw --> us["User Service"]
    gw --> ps["Product Service"]
    gw --> os["Order Service"]

    us --> udb[("user_db")]
    ps --> pdb[("product_db")]
    os --> odb[("order_db")]

    os -->|REST| psp[["Payment Provider<br/>(extern)"]]

    us -.->|Events| bus{{"Event Bus"}}
    ps -.->|Events| bus
    os -.->|Events| bus
```

| Baustein | Verantwortung | Eigene DB | Schnittstellen | Begründung |
|---|---|---|---|---|
| **Webshop Client** | UI, Warenkorb im Browser | – | Public REST über Gateway | Ein Web-Client benötigt keine Micro-Frontends. |
| **API Gateway** | Einstiegspunkt, Routing, JWT-Prüfung, Rate Limiting, CORS | – | Public REST | Zentraler Einstieg bündelt technische Schutzmaßnahmen. |
| **User Service** | Registrierung, Login, Profil, Adressen, Rollen | `user_db` | REST, Events | Benutzerdaten bilden einen eigenen fachlichen und geschützten Bereich. |
| **Product Service** | Katalog, Kategorien, Preise, Lagerbestand und Reservierungen | `product_db` | REST, Events | Produktfunktionen können unabhängig vom Checkout skaliert werden. |
| **Order Service** | Checkout, Bestellungen, Status, Zahlungs-Orchestrierung | `order_db` | REST, Events | Ein Verantwortlicher steuert den gesamten Bestellablauf. |
| **Payment Provider** | Autorisierung und Abrechnung | – | REST (extern) | Externer Anbieter übernimmt die Zahlungsabwicklung. |

**Datenhoheit:** User besitzt Benutzerdaten, Product besitzt Katalog und Bestand, Order besitzt Bestellungen und Zahlungsversuche. Fremde Daten werden nur über API oder Events bezogen.

## 5.2 Level 2: Order Service

Der Order Service ist der komplexeste Baustein, weil er den Checkout orchestriert:

- **Order API** – `POST /orders`, `GET /orders`, `GET /orders/{id}`, `POST /orders/{id}/cancel`
- **Order Application Service** – Validierung, Idempotency-Key, Produkt-Snapshots
- **Saga Orchestrator** – Zustandsmaschine `PENDING → CONFIRMED | CANCELLED`
- **Payment Adapter** – Aufruf des externen Payment Providers
- **Outbox Relay** – publiziert `OrderCreated`, `OrderConfirmed`, `OrderCancelled`
- **Repository** – ausschließlich `order_db`

**Checkout-Kurzablauf:** Order anlegen (`PENDING`) → `OrderCreated` → Product reserviert Bestand (`StockReserved` / `StockReservationFailed`) → Zahlung autorisieren → `OrderConfirmed` oder Kompensation (`ReleaseStock`, `CANCELLED`).

## 5.3 Wichtige Interfaces

| Interface | Technologie | Beschreibung | Begründung |
|---|---|---|---|
| Public API | REST/JSON, OpenAPI 3.1 | `/api/v1/users`, `/api/v1/products`, `/api/v1/orders` | Browserfreundlich und mit explizitem, testbarem Vertrag. |
| Interne API | REST/JSON | Produkt-Snapshot und Bestandsabfrage für Order | Liefert sofort benötigte Daten ohne fremden DB-Zugriff. |
| Events | Event Bus, JSON Schema | `OrderCreated`, `StockReserved`, `StockReservationFailed`, `OrderConfirmed`, `OrderCancelled` | Entkoppelt Zustandsänderungen und ermöglicht Wiederholungen bei Ausfällen. |
| Auth | OAuth2/OIDC, Bearer JWT | Scopes: `customer`, `admin`, `service` | Standardisierte Identität und lokal prüfbare Zugriffsrechte. |
| Fehlerformat | RFC 7807 | einheitliche Problem Details | Clients können Fehler aller Services einheitlich verarbeiten. |

---

# 9. Architecture Decisions

| ID | Kontext | Entscheidung | Begründung | Alternativen | Konsequenzen |
|---|---|---|---|---|---|
| **AD-1** | Drei fachliche Module in einem Monolithen, ein kleines Team, geforderte unabhängige Deploybarkeit. | Zerlegung nach Geschäftsfähigkeiten in User, Product, Order | Klare fachliche Grenzen, unabhängige Teams und Deployments | Schichten-Split, Service pro Entität | Verteilte Transaktionen nötig |
| **AD-2** | Gemeinsame MySQL-DB im Monolithen; Datenhoheit und getrennte Migrationen werden gebraucht. | Database per Service (MySQL 8.0) | Datenhoheit, unabhängige Deployments, geringstes Migrationsrisiko | Gemeinsame DB, PostgreSQL, DynamoDB | Mehr DB-Instanzen und Betriebsaufwand |
| **AD-3** | UI erwartet sofortige Antworten; Seiteneffekte sollen entkoppelt sein, 2PC ist ausgeschlossen. | Synchron per REST, asynchron per Events | Sofortantwort für die UI, Entkopplung bei Seiteneffekten | Nur REST, nur Events | At-least-once und Idempotenz beachten |
| **AD-4** | Checkout berührt Order, Product und einen externen PSP; Retries und Doppelklicks sind zu erwarten. | Checkout als Saga mit Outbox und Idempotency-Key | Kein 2PC, keine verlorenen Events, keine Doppelbestellungen | Synchroner Checkout, Choreography | Bestellung kurzzeitig `PENDING`, DLQ-Monitoring |
| **AD-5** | Ein Web-Client, zentrale Auth nötig; ein eigener Passwort-Store soll vermieden werden. | API Gateway + managed OIDC-Provider | Zentrale Sicherheit, weniger Angriffsfläche, kein eigener Passwort-Store | Auth im User Service, direkter Service-Zugriff | Zusätzliche Infrastruktur, lokaler Keycloak |
| **AD-6** | SERVL-/Semesterkontext, unregelmäßige Last, kleines Budget und kein Betriebsteam. | Serverless auf AWS | Passt zum SERVL-Kontext, Scale-to-zero, pay-per-use | ECS/Kubernetes, EC2 | RDS Proxy, Cold Starts |
| **AD-7** | Kleines Team; Payment, Inventory und Cart liegen fachlich nah am jeweiligen Kernservice. | Keine weiteren Nano-Services in v1 | Payment, Inventory und Cart bleiben Module; verhindert verteilten Monolithen | Payment-/Inventory-Service sofort | Spätere Abspaltung möglich |
| **AD-8** | Laufender Shop, unbekannte Altlasten, kein Ausfall und Rollback pro Modul erforderlich. | Migration per Strangler Fig | Kein Big-Bang-Risiko, Rollback pro Modul | Komplett-Neubau | Übergangsphase mit zwei Systemen |
| **AD-9** | Fünf-Personen-Team, viele serviceübergreifende Änderungen an Contracts; Polyrepo-Overhead vermeiden. | Monorepo mit unabhängigen Pipelines | Atomare Änderungen im kleinen Team, trotzdem getrennte Deployments | Polyrepo | Disziplin bei Modulgrenzen nötig |
