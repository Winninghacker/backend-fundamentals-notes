# 01 — What is a Backend?

## The question

You open your banking app and see:

- Account balance: ₹85,000
- Savings account
- Recent transactions
- Transfer money button
- Beneficiary details

**Where does the ₹85,000 actually come from?**
Does the frontend *know* your real balance? **No.** The frontend only *displays* it. The authoritative data lives in backend systems.

## Definition

The **backend** is the server-side part of an application responsible for:

- Processing business logic
- Receiving and handling requests
- Authenticating users
- Authorizing access
- Reading and writing data
- Communicating with other services
- Returning responses to the frontend

## 🍽️ Restaurant analogy

| Restaurant | Banking application |
|---|---|
| Customer | Bank customer |
| Menu | Frontend UI |
| Waiter | API / request handling |
| Kitchen | Backend |
| Recipe and rules | Business logic |
| Inventory records | Database |
| Prepared food | API response |

The customer never enters the kitchen. Similarly, a customer never directly manipulates the bank's database. They use the frontend; the backend does the real processing.

## Backend components (logical layers)

| Layer | Responsibility |
|---|---|
| **API / Request Handling** | Receives incoming HTTP requests |
| **Business Logic Layer** | Applies banking rules and validations |
| **Data Access Layer** | Reads and writes application data |
| **Database** | Stores accounts, balances and transactions |

> ⚠️ These are *logical* layers. In real banking systems they may be spread across several **microservices**, not one application.

```mermaid
flowchart TD
    A[API / Request Handling] --> B[Business Logic Layer]
    B --> C[Data Access Layer]
    C --> D[(Database)]
```

## Example: Customer checks account balance

1. Backend receives the balance request
2. Verifies the customer's authentication
3. Checks whether the customer can access that account
4. Retrieves account information
5. Returns the balance in **JSON**

The frontend then displays that response.

> 💡 **Important:** The frontend may *cache* or temporarily display a balance, but the **backend/database is always the authoritative source**.
