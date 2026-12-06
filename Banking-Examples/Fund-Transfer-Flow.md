# Example — ₹5,000 Fund Transfer Flow

## Request

```http
POST /api/v1/transfers
Content-Type: application/json
Authorization: Bearer <token>
```

```json
{ "from_account": "A", "to_account": "B", "amount": 5000 }
```

## Lifecycle

| # | Step | Where |
|---|---|---|
| 1 | User fills form, clicks Transfer | Frontend |
| 2 | Frontend builds HTTP request | Frontend |
| 3 | Request travels (DNS / TCP / TLS) | Network |
| 4 | Endpoint + method identified | Backend API |
| 5 | Authentication & authorization | Backend |
| 6 | Validation (amount, accounts, balance) | Backend |
| 7 | Business logic executes | Transaction service |
| 8 | Debit + credit + balance update in a transaction | Database |
| 9 | Response generated | Backend |
| 10 | Confirmation shown | Frontend |

## Success response

```json
{ "transaction_id": "TXN10001", "status": "SUCCESS", "amount": 5000 }
```

## Failure response (balance ₹2,000)

```json
{ "error_code": "INSUFFICIENT_FUNDS", "message": "Insufficient account balance" }
```

## Backend must check

1. Authenticated user owns the source account
2. Source account is active
3. Amount is valid
4. Balance is sufficient
5. Within applicable limits
6. Not a duplicate request
7. All authorization rules satisfied

## DB validation (A: ₹10,000, B: ₹5,000, transfer ₹3,000)

| Account | Before | After |
|---|---|---|
| A | ₹10,000 | ₹7,000 |
| B | ₹5,000 | ₹8,000 |

```sql
SELECT account_id, balance FROM accounts WHERE account_id IN ('A', 'B');
SELECT * FROM transactions WHERE transaction_id = 'TXN10001';
```

## ✍️ My assignment

Draw this lifecycle by hand (Transfer click → DB → confirmation) and explain it without notes.
