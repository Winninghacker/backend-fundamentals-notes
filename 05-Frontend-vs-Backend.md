# 05 — Why Can't We Write Backend Logic in the Frontend?

> The most important architectural principle from the video.

## Example

Account has **₹10,000**, user wants to transfer **₹8,000**. A developer writes in the frontend:

```javascript
const balance = 10000;
const transferAmount = 8000;

if (balance >= transferAmount) {
    console.log("Transfer successful");
}
```

It works — but there's a serious problem:

> **The customer controls the environment in which this JavaScript runs.**

They can inspect the browser, modify variables, manipulate requests and change client-side behaviour.

## A. Frontend code is accessible to users

Press **F12** in the browser. You can inspect:

- HTML elements
- JavaScript files
- Network requests
- API responses
- Browser storage
- Cookies
- Frontend variables

If the frontend has `let balance = 10000;`, a user can change it in DevTools:

```javascript
balance = 10000000;
```

The frontend now *believes* the user has ₹1 crore. But the **actual** balance must be verified using trusted backend data.

## B. What if someone manipulates the API request?

Original request:

```json
{ "from_account": "ACC001", "to_account": "ACC002", "amount": 8000 }
```

Tampered request:

```json
{ "from_account": "ACC001", "to_account": "ACC002", "amount": 1000000 }
```

The backend must **independently** check:

1. Does the authenticated user own `ACC001`?
2. Is `ACC001` active?
3. Is the requested amount valid?
4. Is the available balance sufficient?
5. Is the transfer within applicable limits?
6. Is the request a duplicate?
7. Does the transaction satisfy all authorization rules?

> Frontend validation = **user experience**.
> Backend validation = **security and correctness**.

## C. Frontend vs Backend responsibilities

| Responsibility | Frontend | Backend |
|---|---|---|
| Display account balance | Yes | Supplies authoritative data |
| Validate empty input | Yes | Yes |
| Validate positive amount | Yes | Yes |
| Verify available balance | Display/check provisionally | **Yes, authoritative** |
| Authenticate user | Collect credentials | Verify identity |
| Authorize account access | No trusted enforcement | **Yes** |
| Process transactions | Initiates request | Executes business logic |
| Store transaction records | No | **Yes** |
| Enforce daily transfer limits | May display limits | **Yes** |
| Maintain account ledger | No | **Yes** |

> 📝 Subtle point: the frontend *can* do preliminary checks and calculations. The backend must **independently enforce all security-critical and business-critical rules.**
