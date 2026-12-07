# Multi-Agent System Reflection Report

## 1. Architecture & Workflow Diagram

### System Workflow Diagram

```mermaid
flowchart TD
    CUST(["Customer<br/>request text + request date"])
    REPLY(["Customer reply<br/>items, prices, discounts, delivery dates,<br/>reasons for unfulfilled lines"])

    subgraph ORCH["ORCHESTRATOR AGENT - Responsibility: parse the request, register items, delegate sequentially, compose final reply"]
        O["Orchestrator<br/>1. Extract items, quantities, deadline<br/>2. Register canonical items via register_requested_items<br/>3. Delegate in order: Inventory, Quoting, Ordering<br/>4. Compose customer-safe reply"]
        O1["register_requested_items<br/>Purpose: store canonical requested items and deadline in order_state<br/>Helpers: none, uses CATALOG and order_state"]
    end

    subgraph INV["INVENTORY AGENT - Responsibility: stock levels, catalog name matching, supplier lead times, reorders"]
        direction TB
        I1["find_catalog_items<br/>Purpose: map customer wording to catalog names<br/>Helpers: none, uses CATALOG list"]
        I2["check_all_inventory<br/>Purpose: list all stock and items at or below minimum<br/>Helpers: get_all_inventory"]
        I3["check_item_stock<br/>Purpose: stock level of one item<br/>Helpers: get_stock_level"]
        I4["check_item_availability<br/>Purpose: check orderability and earliest delivery date<br/>Helpers: get_stock_level, get_supplier_delivery_date"]
        I5["estimate_supplier_delivery<br/>Purpose: when a supplier order would arrive<br/>Helpers: get_supplier_delivery_date"]
        I6["reorder_stock<br/>Purpose: buy stock from supplier, log the cost<br/>Helpers: get_cash_balance, get_supplier_delivery_date, create_transaction"]
    end

    subgraph QUO["QUOTING AGENT - Responsibility: pricing, bulk discounts, earliest delivery per line. Never writes to the database"]
        direction TB
        Q1["find_catalog_items<br/>Purpose: validate item names before pricing<br/>Helpers: none, uses CATALOG list"]
        Q2["get_quote_history<br/>Purpose: look at similar past quotes to guide pricing<br/>Helpers: search_quote_history"]
        Q3["generate_quote<br/>Purpose: price lines with tiered discount, check stock and lead time<br/>Helpers: get_stock_level, get_supplier_delivery_date"]
    end

    subgraph ORD["ORDERING AGENT - Responsibility: finalize sales, restock if needed, record transactions, reject impossible lines with a reason"]
        direction TB
        R1["find_catalog_items<br/>Purpose: validate item names before ordering<br/>Helpers: none, uses CATALOG list"]
        R2["check_financial_health<br/>Purpose: internal cash and inventory check, never shown to customer<br/>Helpers: generate_financial_report, get_cash_balance"]
        R3["fulfill_order<br/>Purpose: per line, restock if short, check deadline, record the sale<br/>Helpers: get_stock_level, get_supplier_delivery_date, get_cash_balance, create_transaction"]
    end

    DB[("SQLite database munder_difflin.db<br/>tables: inventory, transactions, quotes, quote_requests")]

    CUST -->|"request + date"| O
    O --> O1
    O -->|"items, quantities, date"| INV
    INV -->|"catalog matches, orderability, earliest delivery"| O
    O -->|"items, quantities, date"| QUO
    QUO -->|"line items, total, earliest delivery"| O
    O -->|"request date"| ORD
    ORD -->|"fulfilled lines, unfulfilled lines with reasons, total charged"| O
    O --> REPLY

    I1 -.->|"item names"| I2
    I2 -->|"read stock"| DB
    I3 -->|"read stock"| DB
    I4 -->|"read stock & lead time"| DB
    I5 -->|"calculate supplier lead time"| DB
    I6 -->|"write stock_orders row"| DB
    Q2 -->|"read past quotes"| DB
    Q3 -->|"read stock & lead time"| DB
    R2 -->|"read cash, inventory value"| DB
    R3 -->|"read stock, write stock_orders and sales rows"| DB
```

### Agent Roles & Architectural Decision-Making
To maintain clear separation of concerns while adhering to the maximum limit of five agents, the system implements a **four-agent hierarchical orchestrator–worker architecture** using `smolagents` (`ToolCallingAgent`) and `OpenAIServerModel` (`gpt-4o-mini`):

1. **Orchestrator Agent (`orchestrator`)**
   * **Role:** Serves as the sole customer-facing coordinator. It parses incoming customer inquiries, standardizes unit conversions (e.g., 1 ream = 500 sheets, 1 box = 5,000 sheets), extracts required delivery dates, registers the canonical item list via `register_requested_items`, delegates sequentially (`max_tool_threads=1`) to worker agents, and returns the final sanitized response.
   * **Design Rationale:** Early prototypes showed that passing free-form JSON item lists across multiple LLM calls could cause dropped items, hallucinated SKUs, or double-billing on retries. Having the orchestrator register items once into `order_state` before delegating ensures every downstream agent operates against a single source of truth.

2. **Inventory Agent (`inventory_agent`)**
   * **Role:** Resolves free-text item descriptions to exact catalog SKUs (`find_catalog_items`), inspects current and low-stock inventory (`check_all_inventory`, `check_item_stock`), computes earliest fulfillment dates (`check_item_availability`, `estimate_supplier_delivery`), and handles explicit restock requests (`reorder_stock`).
   * **Design Rationale:** Separating read-only availability and lead-time checks from financial finalization prevents premature stock purchases on items that may fail deadline checks or belong to quote-only inquiries.

3. **Quoting Agent (`quoting_agent`)**
   * **Role:** Consults historical quote patterns (`get_quote_history` $\rightarrow$ `search_quote_history`) and calculates itemized pricing (`generate_quote`) with tiered volume discounts (3% for $\ge 100$ units, 7% for $\ge 500$, 10% for $\ge 1,000$, and 15% for $\ge 5,000$).
   * **Design Rationale:** Keeping the quoting agent strictly read-only guarantees that price estimation never mutates database balances or inventory counts.

4. **Ordering Agent (`ordering_agent`)**
   * **Role:** Evaluates internal liquidity (`check_financial_health` $\rightarrow$ `generate_financial_report`, `get_cash_balance`) and executes transaction settlement (`fulfill_order` $\rightarrow$ `get_stock_level`, `get_supplier_delivery_date`, `get_cash_balance`, `create_transaction`). When on-hand stock is below the requested quantity, it verifies that delivery meets the customer's deadline, places a buffered supplier restock (`RESTOCK_BUFFER = 1.2`) to prevent repeated reorders, logs the customer sale, and builds an auditable customer summary.
   * **Design Rationale:** Centralizing all database writes inside `fulfill_order` under a re-entrant thread lock (`threading.RLock`) with idempotent `order_state` tracking eliminates SQLite concurrency errors and guarantees that retries never double-charge a customer.

---

## 2. Evaluation Results & System Strengths (`test_results.csv`)

The multi-agent system was evaluated across all 20 chronological requests in `quote_requests_sample.csv` (spanning April 1, 2025 to April 17, 2025), with full results documented in `test_results.csv`.

### Quantitative Performance Summary
* **Cash Balance Progression:** Across the 20 test scenarios, **10 evaluation snapshots** (`request_id`s 4, 5, 7, 9, 14, 15, 16, 17, 18, and 20) reflected direct changes in `cash_balance`, moving from an initial balance of `$45,122.75` on April 1, 2025 to `$45,496.19` by April 17, 2025.
* **Order Fulfillment & Selective Rejection:** Out of 20 requests, **18 requests** resulted in fully or partially fulfilled orders with recorded sales transactions, while **10 requests** included unfulfilled or partially unfulfilled line items with explicit customer-facing justifications.

### Key Strengths Identified in Evaluation
1. **Accurate Temporal Accounting & Lead-Time Modeling:**
   * Orders satisfied from existing stock (such as `request_id` 4 and `request_id` 5 on `2025-04-05`) settled on the request date and immediately increased `cash_balance` (`$45,122.75` $\rightarrow$ `$45,565.75` $\rightarrow$ `$45,738.30`).
   * Orders requiring supplier replenishment (such as `request_id` 1 and `request_id` 6) accurately scheduled both `stock_orders` and `sales` transactions on the calculated future `delivery_date` (`get_supplier_delivery_date`), so snapshots taken `as_of_date = request_date` remained consistent until the delivery date arrived.
2. **Line-Level Resilience & Helpful Catalog Guidance:**
   * Rather than failing an entire multi-item request when one item was unavailable, the system fulfilled valid lines and explained unfulfilled lines individually. For example, in `request_id` 2, `A4 paper` and `Cardstock` were fulfilled with bulk discounts applied, while `balloons` was clearly flagged as outside the product catalog. Similarly, in `request_id` 9, when `kraft paper envelopes` could not be matched unambiguously, the system suggested close catalog alternatives (`Recycled paper`, `Kraft paper`, `Envelopes`).
3. **Strict Deadline Enforcement:**
   * When supplier lead times pushed delivery past a customer's stated deadline—such as `request_id` 13 (requiring delivery by `2025-04-10` when restock delivery was `2025-04-12`) or `request_id` 15—the system declined the delayed items with clear delivery-date explanations and assessed `$0.00` when no items could meet the deadline.
4. **Transparent, Customer-Safe Communication:**
   * Every finalized response itemized quantities, unit prices, applied bulk discount percentages, line totals, and delivery dates. Combining deterministic summary generation (`_compose_reply`) with regex output sanitization (`_sanitize_reply`) ensured zero leakage of internal cash balances, supplier purchase costs, or system tracebacks.

---

## 3. Suggested Improvements

1. **Explicit Quote-Only vs. Confirmed-Order State Machine:**
   * *Observed Limitation:* Currently, the orchestrator defaults to treating nearly all customer messages as immediate orders unless the customer explicitly states they only want a price, and free-text fallback responses (such as `request_id` 3) bypass the structured `_compose_reply()` template.
   * *Proposed Enhancement:* Introduce a dedicated quote persistence workflow that writes prospective quotes to the `quotes` table with a unique `quote_id` and expiration date without committing inventory or revenue until a confirmation step occurs, while enforcing a unified structured response formatter across both quote-only and finalized-order paths.

2. **Dimension-Aware & Embedding-Based Catalog Resolution:**
   * *Observed Limitation:* Catalog resolution currently relies on regex normalization and `difflib` character similarity, which strips paper size prefixes (e.g., mapping `"A3 glossy paper"` in `request_id` 11 to `"Glossy paper"`) without verifying whether the catalog supports specific sheet dimensions, and can miss semantic synonyms not hardcoded in `SYNONYMS`.
   * *Proposed Enhancement:* Augment `_resolve_item` with structured product attributes (dimensions, GSM/lb weight, finish, pack size) and lightweight vector embeddings so the inventory agent can distinguish exact dimension requirements from substitute finishes and proactively confirm size compatibility with customers before finalizing orders.