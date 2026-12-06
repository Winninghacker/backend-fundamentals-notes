# 06 — Testing a Banking App as an SDET

A developer says: *"Transfer is working. UI development is complete."*
As an SDET, don't just click Transfer and check for a success message. **Test multiple layers.**

```mermaid
flowchart TD
    UI[Layer 1: Frontend — Playwright UI] --> API[Layer 2: API — Playwright API / Requests]
    API --> DB[Layer 3: Database — SQL + PostgreSQL]
    DB --> BL[Layer 4: Business logic — concurrency, idempotency, failures]
```

## Layer 1 — Frontend testing (Playwright UI)

Validate:

- Is the transfer form displayed?
- Are mandatory fields validated?
- Does the button work?
- Are incorrect inputs handled?
- Is the success message displayed?
- Does transaction history update?

```python
from playwright.sync_api import expect

def test_transfer_form(page):
    page.goto("/transfer")
    page.get_by_label("Amount").fill("-5000")
    page.get_by_role("button", name="Transfer").click()
    expect(page.get_by_text("Enter a valid amount")).to_be_visible()
```

## Layer 2 — API testing (Playwright API / Requests)

Bypass the frontend and hit the backend directly.

| Scenario | Expected result |
|---|---|
| Valid transfer | Accepted |
| Negative amount | Rejected |
| Zero amount | Rejected |
| Missing account | Rejected |
| Invalid token | Unauthorized |
| Expired token | Unauthorized |
| Unauthorized account access | Forbidden |
| Insufficient balance | Rejected |

> Why? Because a user can bypass frontend validations and call APIs directly.

## Layer 3 — Database testing (SQL + PostgreSQL)

Account A = ₹10,000, Account B = ₹5,000. Transfer ₹3,000.

| Account | Before | After |
|---|---|---|
| A | ₹10,000 | ₹7,000 |
| B | ₹5,000 | ₹8,000 |

Validate:

- Account A was debited ₹3,000
- Account B was credited ₹3,000
- Transaction record was created
- Debit and credit entries balance
- No duplicate transaction exists

```sql
SELECT account_id, balance
FROM accounts
WHERE account_id IN ('A', 'B');
```

```sql
SELECT *
FROM transactions
WHERE transaction_id = 'TXN10001';
```

## Layer 4 — Backend business logic testing

| Scenario | What you validate |
|---|---|
| Two simultaneous withdrawals | No overdrawing due to race conditions |
| Duplicate API request | No duplicate debit |
| Backend timeout | Correct transaction recovery |
| Payment service unavailable | Proper failure handling |
| Invalid account ownership | Authorization enforcement |
| Database failure | No partial financial transaction |

Example: customer has ₹10,000; two simultaneous requests each withdraw ₹7,000. **Both must not succeed.**

> This is what separates ordinary UI automation from serious **financial-system quality engineering**.

## Complete architecture

```mermaid
flowchart TD
    FE["Frontend<br/>React / Angular / HTML / CSS / JS"] -->|HTTP/HTTPS + REST| GW["API Gateway / Backend API<br/>routing, auth, middleware, validation"]
    GW --> ACC[Account Service<br/>balances, accounts]
    GW --> TXN[Transaction Service<br/>transfers, reversals]
    GW --> CUS[Customer Service<br/>customer info]
    GW --> PAY[Payment Service<br/>payment processing]
    ACC --> DB[(PostgreSQL<br/>accounts, balances, transactions, ledger)]
    TXN --> DB
    CUS --> DB
    PAY --> DB
```

| My testing layer | Covers |
|---|---|
| Playwright UI | Frontend |
| API automation | Backend API |
| SQL | Database validation |
| Performance | Load and concurrency |

> ⚠️ Simplified view. Real banks add more gateways, event brokers, ledger services, external payment networks and security layers.
