# Example — Backend Testing Scenarios

## API scenarios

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

## Business logic scenarios

| Scenario | What to validate |
|---|---|
| Two simultaneous withdrawals | No overdrawing (race condition) |
| Duplicate API request | No duplicate debit |
| Backend timeout | Correct transaction recovery |
| Payment service unavailable | Proper failure handling |
| Invalid account ownership | Authorization enforcement |
| Database failure | No partial financial transaction |

## Database checks

- [ ] Source account debited correctly
- [ ] Destination account credited correctly
- [ ] Transaction record created
- [ ] Debit and credit entries balance
- [ ] No duplicate transaction

## Concurrency example

Balance ₹10,000. Two parallel requests each withdraw ₹7,000.
**Expected:** only one succeeds; balance never goes negative.

## Tampering examples

- Edit `amount` in the request → backend must still validate
- Edit `from_account` to someone else's → backend must return Forbidden
- Edit the displayed balance in DevTools → no effect on real balance
