# Learning FastAPI 📚🚀

Welcome to the **Learning FastAPI** wiki — a living notebook of everything I'm discovering while building and dismantling FastAPI apps.

## Table of Contents
1. [[HTTP Basics]]
2. [[Path Parameters]]
3. [[Request & Response Bodies]] _(coming soon)_
4. [[Dependency Injection]] _(coming soon)_
5. [[Security – OAuth2 / JWT]] _(coming soon)_

---

## Why FastAPI *feels* fast

| Reason | What it means |
|--------|---------------|
| **Automatic validation** | Declare a Pydantic model once and FastAPI takes care of type-checking every request & response. |
| **Built-in docs** | Swagger UI & ReDoc are generated automatically via OpenAPI. |
| **Modern ecosystem** | Plays nicely with ML/DL libs, SQLAlchemy, Docker, K8s, etc. |

> **Run the examples locally**

```bash
git clone https://github.com/snikhil17/learning-fastapi.git
cd learning-fastapi
pip install -r requirements.txt
uvicorn app.main:app --reload
