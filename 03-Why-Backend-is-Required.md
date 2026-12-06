# 03 — Why Do We Need Backends?

Imagine a banking app **without** a backend. If everything lived in the frontend, serious problems would appear.

## A. Centralized data management

A customer may access their account through:

- Android app
- iOS app
- Internet banking website
- ATM
- Branch banking system

All channels need **consistent** account data. The backend provides one centralized way to process requests and access authoritative data.

## B. Security

Suppose the frontend contains:

```javascript
if (account_balance >= transfer_amount) {
    transfer_money();
}
```

A malicious user can modify frontend code, change the displayed balance, or bypass the check.
➡️ **Critical checks must happen on the trusted server side.**

## C. Business logic

Banks have complex rules:

- Daily transfer limits
- Minimum balance requirements
- Account restrictions
- Beneficiary cooling periods
- Fraud detection
- Transaction authorization

These must be enforced by backend systems.

## D. Data persistence

Transfer ₹5,000 → close the browser → reopen the app. The transaction **must still exist**.
That's the job of **persistent backend storage**, not temporary frontend state.

## E. Integration

Banking systems communicate with:

- Payment gateways
- Core banking systems
- KYC services
- Fraud detection platforms
- Notification services
- External payment networks

The backend **coordinates** these interactions.

## 🧪 SDET takeaway

Don't only test whether a page displays correct information. Test whether the information is **correctly processed, persisted and shared across systems**.
