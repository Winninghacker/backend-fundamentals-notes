# Example — Login Request

## Flow

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend (browser)
    participant B as Backend
    U->>F: Enter username + password, click Login
    F->>F: Basic input checks
    F->>B: POST /api/login {username, password}
    B->>B: Verify credentials
    B-->>F: Session cookie or token
    F-->>U: Navigate to dashboard
```

## Frontend code (runs in the browser)

```javascript
const response = await fetch("/api/login", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ username: "customer01", password: "password123" })
});
const result = await response.json();
```

## Tests

**UI (Playwright)**

```python
def test_login(page):
    page.goto("https://example-bank.com")
    page.get_by_label("Username").fill("customer01")
    page.get_by_label("Password").fill("password123")
    page.get_by_role("button", name="Login").click()
    expect(page.get_by_text("Account Dashboard")).to_be_visible()
```

**API**

```python
def test_login_api(request):
    response = request.post(
        "https://example-bank.com/api/login",
        data={"username": "customer01", "password": "password123"}
    )
    assert response.status == 200
```

## Extra scenarios to think about

- Wrong password → 401
- Empty fields → frontend message **and** backend rejection
- Locked account → proper error
- Token/cookie issued only on success
