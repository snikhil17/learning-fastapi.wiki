# Path Parameters 🛣️

Path parameters are dynamic pieces of a URL that identify *which* resource you want.

Example:
- GET /users/42
Here `42` is a path parameter telling the server to fetch user #42.

### FastAPI flavor

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/users/{user_id}")
def read_user(user_id: int):
    return {"user_id": user_id}

- Declare the variable in the path ({user_id})
- Add it as a function argument (user_id: int)
- FastAPI validates & converts it automatically.
