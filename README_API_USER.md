# User CRUD API

Simple Node + Express CRUD API for a `users` resource.

Start:

```bash
npm install
npm start
```

Endpoints:
- `GET /users` - list users
- `GET /users/:id` - get user
- `POST /users` - create user (json: { name, email })
- `PUT /users/:id` - update user
- `DELETE /users/:id` - delete user

Data is stored in `data/users.json`.
