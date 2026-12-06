# Backend Fundamentals — Banking & FinTech SDET Notes

> Learning notes for a **Senior SDET testing a real banking application**.
> Stack: Python · Playwright · API Testing · SQL (PostgreSQL)

## 🎯 Goals

By the end of these notes I should be able to explain:

1. What a backend actually is
2. How a request travels from the browser to the backend and back
3. Why applications need backends
4. How frontends work
5. Why sensitive business logic must **never** live in the frontend
6. How to test every layer (UI, API, DB, business logic)

## 📂 Structure

```
Backend-Fundamentals/
├── README.md
├── 01-What-is-Backend.md
├── 02-How-Backend-Works.md
├── 03-Why-Backend-is-Required.md
├── 04-How-Frontend-Works.md
├── 05-Frontend-vs-Backend.md
├── 06-Testing-as-an-SDET.md
├── 07-Interview-Quiz.md
└── Banking-Examples/
    ├── Login-Request.md
    ├── Fund-Transfer-Flow.md
    └── Backend-Testing-Scenarios.md
```

## 🧠 5 Concepts to Remember

| Concept | Remember this |
|---|---|
| Backend | Processes requests and executes business logic |
| Frontend | Interface customers interact with |
| API | Communication interface between systems |
| Database | Persists application data |
| Request-response lifecycle | How a request travels to the server and the response returns |

## ⭐ Golden Rule

> **Never trust the frontend to enforce financial business rules. Validate them independently on the backend.**

## ✅ Practical Assignment

Draw the request lifecycle for a **₹5,000 fund transfer**: from clicking **Transfer** → to the database transaction → to the frontend confirmation.
Don't move on until I can explain it **without looking at my notes**.

## ➡️ Next Topics

HTTP · Routing · Serialization · Authentication · Middleware
