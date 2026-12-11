# FARM Stack To-Do App

A to-do list app built on the **FARM** stack: **F**astAPI, **R**eact and
**M**ongoDB. You can keep several named lists, add items to each one and tick
them off.

Only the **backend** is in this repository so far. The React frontend is not yet
pushed.

## Backend

An async REST API in [backend/src/server.py](backend/src/server.py). It talks to
MongoDB through Motor, using a small data-access layer in
[backend/src/dal.py](backend/src/dal.py). The data-access layer returns Pydantic
models, so the API responses are typed.

| Method | Path | What it does |
|---|---|---|
| GET | `/api/lists` | List all to-do lists, with item counts |
| POST | `/api/lists` | Create a list |
| GET | `/api/lists/{list_id}` | Get one list with its items |
| DELETE | `/api/lists/{list_id}` | Delete a list |
| POST | `/api/lists/{list_id}/items` | Add an item to a list |
| PATCH | `/api/lists/{list_id}/checked_state` | Tick or untick an item |
| GET | `/api/dummy` | Health check that returns a new id and the time |

FastAPI also serves interactive docs at `/docs`.

## Run the backend

You need Python 3.12 and a MongoDB connection string that includes a database
name, for example from a free MongoDB Atlas cluster.

```bash
cd backend
pip install -r requirements.txt
export MONGODB_URI="mongodb+srv://<user>:<password>@<cluster>/<database>"
export DEBUG=1          # optional: auto-reload
python src/server.py
```

The API runs on http://localhost:3001, and the docs are at http://localhost:3001/docs.

### With Docker

```bash
cd backend
docker build -t farm-todo-backend .
docker run -p 3001:3001 -e MONGODB_URI="..." farm-todo-backend
```

## Still to do

- Push the React frontend.
- Add an API route for deleting a single item. The data-access layer already supports it.
