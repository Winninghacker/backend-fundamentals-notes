# 07 — Interview Preparation: Test Your Understanding

Try answering **before** opening the answers.

### 1. A customer changes their displayed balance using browser dev tools. Can they actually increase their bank balance?
- A) Yes, because the frontend controls the balance
- B) No, because the backend maintains and validates authoritative account data
- C) Yes, if they refresh the page

<details><summary>Answer</summary>

**B** — The frontend only displays data; the backend/database is the source of truth.
</details>

### 2. A frontend blocks negative transfer amounts. Is backend validation still necessary?
- A) No, frontend validation is sufficient
- B) Yes, because API requests can bypass frontend checks
- C) Only for mobile applications

<details><summary>Answer</summary>

**B** — Anyone can call the API directly (Postman, curl, scripts).
</details>

### 3. Which component should verify whether a customer owns the source bank account?
- A) Frontend button
- B) CSS validation
- C) Backend authorization logic

<details><summary>Answer</summary>

**C** — Authorization must be enforced on the trusted server side.
</details>

### 4. Which test verifies that a successful transfer was actually persisted?
- A) Check the success notification only
- B) Verify the transaction and account records in the database
- C) Check whether the button became disabled

<details><summary>Answer</summary>

**B** — UI messages don't prove persistence; DB records do.
</details>

### 5. What happens when a browser sends a POST request to a banking API?
- A) The request goes directly into the database
- B) The backend receives and processes the request
- C) The browser automatically updates the ledger

<details><summary>Answer</summary>

**B** — The backend authenticates, validates, runs business logic, then touches the DB.
</details>
