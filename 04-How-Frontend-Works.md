# 04 — How Do Frontends Work?

The **frontend** is the client-side part of the application — what users see and interact with.

## Typical technologies

| Technology | Purpose |
|---|---|
| HTML | Structure of the page |
| CSS | Styling and layout |
| JavaScript | Behaviour and interactions |
| React | Frontend UI library |
| Angular | Frontend framework |
| Vue | Frontend framework |

## Example: Login page

User enters **username** and **password**, then clicks **Login**. The frontend:

1. Captures the input
2. Performs basic input checks
3. Constructs an API request
4. Sends it to the backend
5. Receives the response
6. Displays the result

```javascript
const response = await fetch("/api/login", {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        username: "customer01",
        password: "password123"
    })
});

const result = await response.json();
```

This JavaScript runs **in the browser**. The backend verifies the credentials and, if successful, returns an authentication result (session cookie or token, depending on architecture). The frontend then navigates to the dashboard.

## How Playwright fits in

Playwright UI tests interact with the frontend **like a real user**:

```python
from playwright.sync_api import expect

def test_login(page):
    page.goto("https://example-bank.com")
    page.get_by_label("Username").fill("customer01")
    page.get_by_label("Password").fill("password123")
    page.get_by_role("button", name="Login").click()
    expect(page.get_by_text("Account Dashboard")).to_be_visible()
```

You can also test the **API directly**:

```python
def test_login_api(request):
    response = request.post(
        "https://example-bank.com/api/login",
        data={
            "username": "customer01",
            "password": "password123"
        }
    )
    assert response.status == 200
```

| Test | What it checks |
|---|---|
| UI test | The user-facing login flow |
| API test | The backend login endpoint itself |

Both are useful — they test **different things**.
