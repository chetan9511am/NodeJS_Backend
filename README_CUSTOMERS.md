# Customers CRUD API

This project includes a file-backed Customers CRUD API using Express and CommonJS.

## Endpoints

- `GET /customers` - list all customers
- `GET /customers/:id` - get a customer by ID
- `POST /customers` - create a customer
- `PUT /customers/:id` - update a customer
- `DELETE /customers/:id` - remove a customer

## Request body

For create and update, supply JSON with:

- `name` (string)
- `email` (string)

Example:

```json
{
  "name": "Alice",
  "email": "alice@example.com"
}
```

## Data storage

Customer records are stored in `data/customers.json`.

## Run

```bash
npm install
npm start
```
