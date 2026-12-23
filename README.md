# Bazaar

Bazaar is a marketplace I'm building to practice system design while reading
*Designing Data-Intensive Applications* (2nd edition). It is at an early stage.

**Tech stack:** ASP.NET Core (.NET), PostgreSQL, Docker

## Current state

This is milestone M2.1, a minimal vertical slice on one PostgreSQL node:

- sign up and log in
- create and view a listing
- follow a seller
- a home feed of followed sellers' new listings, computed at read time

This version is minimal on purpose. For example, there is no unfollow yet.
The planned next steps include checkout with an internal wallet.

## Run

You need Docker.

```bash
docker compose up --build -d
```

Without a `.env` file, Docker Compose uses default values that are only for
local development. To use your own values, copy `.env.example` to `.env` and
change them.

The API runs on `http://localhost:8080`. The database migrations run when the
API starts.

## Endpoints

| Method | Path | Login |
|---|---|---|
| POST | `/signup` | no |
| POST | `/login` | no |
| GET | `/me` | yes |
| POST | `/listings` | yes |
| GET | `/listings/{id}` | no |
| POST | `/users/{id}/follow` | yes |
| GET | `/feeds` | yes |

For endpoints with login, send the token from `/login` in the header
`Authorization: Bearer <token>`.

## Docs

- `docs/product-brief.md`
- `docs/invariants.md`
- `docs/adr/`
