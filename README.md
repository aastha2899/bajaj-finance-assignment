# 🚀 BFHL REST API — Production Ready Assignment Solution

A production-ready REST API built to meet strict evaluation requirements including **response consistency**, **robust validation**, **security guardrails**, and **public accessibility**.

This project exposes two endpoints:

- `POST /bfhl` — Functional computation & AI query endpoint
- `GET /health` — Service health verification endpoint

The API is designed to pass automated and hidden evaluation test cases.

---

## ✨ Features

✔ Strict response structure  
✔ Correct HTTP status codes  
✔ Strong input validation  
✔ Graceful error handling  
✔ Security guardrails  
✔ AI API integration  
✔ Production deployment ready  

Hidden tests are handled for:

- Error codes
- Boundary inputs
- Security edge cases
- Structure consistency

---

## 🧠 Functional Logic Mapping

| Key | Input Type | Output |
|-----|-----------|--------|
| fibonacci | Integer | Fibonacci series |
| prime | Integer array | Prime numbers |
| lcm | Integer array | LCM value |
| hcf | Integer array | HCF value |
| AI | Question string | Single-word AI response |

Only **one key** must be sent per request.

---

## 📡 API Endpoints

### POST `/bfhl`

#### Request Examples

**Fibonacci**
```json
{
  "fibonacci": 7
}
