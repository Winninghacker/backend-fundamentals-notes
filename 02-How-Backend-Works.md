# 02 — How Does a Backend Work?

> The most important concept in the whole video: the **request-response lifecycle**.

## Scenario

A customer transfers **₹5,000** from **Account A** to **Account B**.

## Step-by-step request lifecycle

### Step 1 — User interacts with the frontend
Customer enters:
- From account: `A`
- To account: `B`
- Amount: `₹5,000`

Clicks **Transfer**.

### Step 2 — Frontend creates an HTTP request

```http
POST /api/v1/transfers
Content-Type: application/json
Authorization: Bearer <token>
```

Request body:

```json
{
  "from_account": "A",
  "to_account": "B",
  "amount": 5000
}
```

### Step 3 — Request travels over the network
The browser sends the HTTP request to the bank's server.
DNS, TCP and TLS may be involved in establishing the connection, depending on the protocol and any connection already in use.

### Step 4 — Backend receives the request
The API layer identifies the **endpoint** and **HTTP method**: `POST /api/v1/transfers`

### Step 5 — Authentication & Authorization
- Is the token valid?
- Has it expired?
- Is this customer allowed to access Account A?

### Step 6 — Validation
- Is the amount greater than zero?
- Does Account A exist? Does Account B exist?
- Is Account A active?
- Is sufficient balance available?

### Step 7 — Business logic executes
The transaction service processes the transfer according to banking rules.

### Step 8 — Database operations
The system records the **debit and credit entries** and updates the account balances **within an appropriate transaction boundary**.

### Step 9 — Backend generates a response

```json
{
  "transaction_id": "TXN10001",
  "status": "SUCCESS",
  "amount": 5000
}
```

### Step 10 — Frontend displays the result

```
Transfer successful
Transaction ID: TXN10001
```

## Sequence diagram

```mermaid
sequenceDiagram
    participant U as Customer
    participant F as Frontend
    participant B as Backend API
    participant S as Transaction Service
    participant D as Database

    U->>F: Click Transfer (A → B, ₹5,000)
    F->>B: POST /api/v1/transfers + token
    B->>B: Authenticate & authorize
    B->>B: Validate request
    B->>S: Execute transfer
    S->>D: Debit A, credit B, insert ledger entries
    D-->>S: Committed
    S-->>B: Result
    B-->>F: 200 {transaction_id, status: SUCCESS}
    F-->>U: "Transfer successful"
```

## What if something goes wrong?

Customer has only **₹2,000** and tries to send ₹5,000. Backend rejects:

```json
{
  "error_code": "INSUFFICIENT_FUNDS",
  "message": "Insufficient account balance"
}
```

> 💡 The frontend does **not** decide whether the customer has enough money. The **backend** decides, using trusted account data. That's why backend testing is so critical in financial apps.
