# Express REST API

A simple REST API built with Express.js that manages a list of users.

## Getting Started

**Install dependencies:**
```bash
npm install
```

**Start the server:**
```bash
node index.js
```

The server runs on port `3000` by default. Set the `PORT` environment variable to override.

## API Routes

### `GET /health`
Returns the server status and current timestamp.

**Response:**
```json
{ "status": "ok", "timestamp": "2026-06-21T00:00:00.000Z" }
```

---

### `GET /users`
Returns the list of all users.

**Response:**
```json
[
  { "id": 1, "name": "Alice", "email": "alice@example.com" }
]
```

---

### `POST /users`
Creates a new user.

**Request body:**
```json
{ "name": "Charlie", "email": "charlie@example.com" }
```

**Response (201):**
```json
{ "id": 3, "name": "Charlie", "email": "charlie@example.com" }
```

Both `name` and `email` fields are required. Missing either returns a `400` error.
