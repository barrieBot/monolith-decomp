# Product Service – Zerlegung in Catalog & Inventory

---

# 4. Solution Strategy

**Schnitt:** Der Product Service wird fachlich in zwei Services geteilt:

| Service | Verantwortung | Eigene DB | Kommunikation |
|---|---|---|---|
| **Catalog Service** | Produktstammdaten, Kategorien, Preise, Medien, Veröffentlichungsstatus | `catalog_db` | REST (public + internal), Events |
| **Inventory Service** | Lagerbestand, Reservierungen, Freigabe, Verfall | `inventory_db` | REST (internal), Events |

**Warum dieser Schnitt?**

- Catalog ist **leselastig** und gut cachebar; Inventory ist **schreiblastig** und braucht atomare Bestandsänderungen.
- Bestandsreservierungen haben andere Konsistenz- und Concurrency-Anforderungen als Produktdaten.
- Beide Services können unabhängig skalieren und deployt werden.
- Preis bleibt bewusst im Catalog: Preis ist Produktstammdatum, kein eigener Service. Ein Pricing-Service wäre für diesen Scope Over-Engineering.

**Nicht als eigener Service:** Pricing, Suche, Medien. Suche ist ein Read Model/Cache, Medien liegen in S3 (DB speichert nur den Key).

**Kommunikation:** Catalog wird synchron gelesen (Produktdetail, Preis-Snapshot). Inventory wird über Events gesteuert (`OrderCreated`, `OrderConfirmed`, `OrderCancelled`) und antwortet mit Events (`StockReserved`, `StockReservationFailed`). Die Bestandsabfrage für die Produktseite läuft über eine interne/public REST-Route.

**Konsistenz:** Bestandsreservierung passiert atomar in einer lokalen DB-Transaktion. Reservierungen haben eine TTL (15 Minuten) und sind idempotent. Kein 2PC, keine gemeinsame DB.

**Migration:** Catalog und Inventory werden per CDC aus dem Monolithen befüllt, dann per Feature Flag und Gateway-Routing schrittweise umgestellt. Keine Dual Writes.

---

# 5. Building Block View

## 5.1 Whitebox Overall System

```mermaid
flowchart LR
    buyer([Buyer]) --> gw["API Gateway"]
    admin([Admin]) --> gw

    gw --> cat["Catalog Service<br/>Produkte, Preise, Kategorien"]
    gw --> inv["Inventory Service<br/>Bestand, Reservierungen"]
    gw --> ord["Order Service"]

    cat --> cdb[("catalog_db")]
    inv --> idb[("inventory_db")]

    cat -.->|ProductCreated / Updated / Archived| bus{{"Event Bus"}}
    ord -.->|OrderCreated / Confirmed / Cancelled| bus
    inv -.->|StockReserved / Failed / Released| bus
    bus -.-> inv
    bus -.-> ord
```

## 5.2 Catalog Service (Whitebox)

**Interne Bausteine:**

- **Product API** – öffentliche Reads, Admin-CRUD
- **Category API** – Kategorienbaum
- **Product Application Service** – Validierung, Statuswechsel, Preisänderungen
- **Media Adapter** – S3-Upload, speichert nur den Object-Key
- **Outbox Relay** – publiziert Produkt-Events
- **Repository** – ausschließlich `catalog_db`

**Datenmodell (`catalog_db`):**

```sql
products(id UUID PK, sku VARCHAR UNIQUE, name, description,
         price_cents BIGINT, currency CHAR(3), status,
         category_id UUID, version BIGINT, created_at, updated_at)

categories(id UUID PK, parent_id UUID NULL, name, slug UNIQUE)

product_media(id UUID PK, product_id UUID FK, s3_key, alt_text, sort_order)

outbox(id UUID PK, event_type, aggregate_id, payload JSON, published_at NULL)
```

**API:**

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/v1/products` | Liste, Cursor-Pagination, Filter nach Kategorie |
| GET | `/api/v1/products/{id}` | Produktdetail |
| POST/PATCH/DELETE | `/api/v1/products/{id}` | Admin-CRUD |
| POST | `/api/v1/categories` | Admin: Kategorie anlegen |
| GET | `/internal/products/{id}/snapshot` | Preis/Name für Order-Snapshot |

**Events:** `ProductCreated`, `ProductUpdated`, `ProductArchived`, `PriceChanged`

## 5.3 Inventory Service (Whitebox)

**Interne Bausteine:**

- **Reservation Consumer** – konsumiert `OrderCreated`, `OrderConfirmed`, `OrderCancelled`
- **Stock Domain Service** – atomare Reservierung, Freigabe, Bestätigung
- **Expiry Job** – gibt abgelaufene Reservierungen frei
- **Availability API** – Bestandsabfrage für die Produktseite
- **Admin API** – Bestand manuell korrigieren
- **Outbox Relay** – publiziert Bestands-Events
- **Repository** – ausschließlich `inventory_db`

**Datenmodell (`inventory_db`):**

```sql
stock(product_id UUID PK, sku VARCHAR, available INT, reserved INT,
      version BIGINT, updated_at)

reservations(id UUID PK, order_id UUID UNIQUE, status,
             expires_at TIMESTAMP, idempotency_key VARCHAR UNIQUE, created_at)

reservation_items(reservation_id UUID FK, product_id UUID, quantity INT)

outbox(id UUID PK, event_type, aggregate_id, payload JSON, published_at NULL)
processed_events(event_id UUID PK, consumer VARCHAR)
```

**Reservierungslogik (eine lokale Transaktion):**

```sql
UPDATE stock
SET available = available - :qty,
    reserved  = reserved + :qty,
    version   = version + 1
WHERE product_id = :id AND available >= :qty;
```

- Betroffene Zeilen = 0 → Reservierung scheitert, gesamte Transaktion rollback.
- Idempotency-Key verhindert doppelte Reservierungen bei Retries.
- Statusmaschine: `ACTIVE → CONFIRMED | RELEASED | EXPIRED`
- TTL 15 Minuten; der Expiry Job gibt `available` zurück und publiziert `StockExpired`.

**API:**

| Methode | Pfad | Zweck |
|---|---|---|
| GET | `/api/v1/inventory/{productId}` | Verfügbarkeit für Produktseite |
| PUT | `/api/v1/inventory/{productId}` | Admin: Bestand setzen |
| GET | `/internal/inventory/{productId}` | Interner Bestand |

**Events:** `StockReserved`, `StockReservationFailed`, `StockReleased`, `StockExpired`, `StockAdjusted`

## 5.4 Checkout-Interaktion

1. Order holt Preis/Name über `GET /internal/products/{id}/snapshot` (Catalog).
2. Order legt Bestellung `PENDING` an und publiziert `OrderCreated`.
3. Inventory reserviert atomar und publiziert `StockReserved` oder `StockReservationFailed`.
4. Order autorisiert die Zahlung und publiziert `OrderConfirmed` oder `OrderCancelled`.
5. Inventory bestätigt (`reserved -= qty`) oder gibt frei (`available += qty`).
6. Abgelaufene Reservierungen werden vom Expiry Job freigegeben.

---

# 9. Architecture Decisions

| ID | Kontext | Entscheidung | Begründung | Alternativen | Konsequenzen |
|---|---|---|---|---|---|
| **AD-1** | Ein Product Service soll Katalog und Bestand tragen; Katalog ist leselastig, Reservierungen sind schreib- und concurrency-lastig. | Product in Catalog und Inventory splitten | Unterschiedliche Lastprofile und Konsistenzanforderungen | Ein Product Service | Zwei DBs, zwei Deployments, Events nötig |
| **AD-2** | Preis ist ein stabiles Produktstammdatum; Order braucht ihn sofort, ein eigener Pricing-Service wäre für den Scope zu groß. | Preis bleibt im Catalog | Preis ist Produktstammdatum | Eigener Pricing-Service | Order speichert Preis-Snapshot |
| **AD-3** | Bestandsänderungen müssen bei parallelen Checkouts atomar sein; eine serviceübergreifende Transaktion ist nicht verfügbar. | Inventory besitzt Bestand und Reservierungen | Concurrency und atomare Updates gehören in eine DB | Bestand im Catalog | Bestand nur über Inventory-API/-Events |
| **AD-4** | Checkout kann abbrechen oder wiederholt werden; ohne Freigabe bliebe Bestand dauerhaft gesperrt. | Reservierungen mit TTL und Idempotency-Key | Verhindert hängenden Bestand und Doppelreservierungen | Keine TTL | Expiry Job, 409 bei fehlendem Bestand |
| **AD-5** | Produktbilder sind groß und werden häufig ausgeliefert; die DB soll schlank und günstig im Backup bleiben. | Medien in S3, DB nur Object-Key | Skalierbar und günstig | BLOB in der DB | S3-Bucket, CloudFront |
| **AD-6** | Der Kategoriebaum ist flach und überschaubar; aufwendige Baumstrukturen bringen hier keinen Nutzen. | Kategorien als Adjacency List (`parent_id`) | Einfach und für flache Bäume ausreichend | Closure Table, Nested Sets | Rekursive CTE für Baumabfragen |
| **AD-7** | Checkout braucht Preis und Name sofort; die Bestandsanzeige darf kurzzeitig veraltet sein. | Lifecycle über Events, Preis-Snapshot synchron | Entkopplung, aber sofortiger Preis für Checkout | Alles synchron / alles asynchron | Eventual Consistency bei Bestandsanzeige |
| **AD-8** | Der Katalog ist klein genug für DB-Suche; ein Search-Cluster würde Betriebskosten und Komplexität erhöhen. | Kein separater Search-Service | Für den Scope reicht DB-Suche + Cache | OpenSearch | Später ergänzbar |
| **AD-9** | Der Monolith bleibt zunächst Source of Truth; ein Cutover muss ohne Datenverlust und mit Rollback möglich sein. | Migration per CDC und Feature Flags | Sicherer Cutover, kein Datenverlust | Big Bang | Übergangsphase mit zwei Systemen |
