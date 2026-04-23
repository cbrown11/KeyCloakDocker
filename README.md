# Keycloak Configuration (Local Dev)

This project provides a local Keycloak setup using Docker Compose, with configuration driven by environment variables and realm JSON files.

It runs as a standalone identity service and can be used alongside other projects (e.g. readmodel, APIs, UI).

It is designed to run primarily with **Podman**, but can also be used with **Docker** if preferred.

---

## Features

- Keycloak (v26) in dev mode
- Dedicated PostgreSQL database
- Environment-variable driven configuration
- Automatic realm import on startup
- Isolated from other services

---

## Project Structure
keycloak-config/
├── docker-compose.yml
├── .env
├── realms/
│ └── sds-realm.json
└── README.md


---

## Configuration

All configuration is defined in .env:

```
KEYCLOAK_POSTGRES_USER=keycloak_user
KEYCLOAK_POSTGRES_PASSWORD=keycloak_password
KEYCLOAK_POSTGRES_DB=keycloak
KEYCLOAK_POSTGRES_PORT=5433

KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=admin
```

## Running (Podman)

Start Podman machine (first time only):

podman machine start

Run the stack:

```
podman compose up -d
```

View logs:

```
podman compose logs -f keycloak
```

## Running (Docker - optional)

If using Docker Desktop:

```
docker compose up -d
```

## Access Keycloak at:
Keycloak Admin Console: http://localhost:8080/admin

Login credentials: admin / admin

Note:
The root URL `http://localhost:8080` may not display the admin console directly.
Use `/admin` for the Keycloak Admin 

## Database
- Runs in a separate container (postgres)
- Exposed on host port defined by:

KEYCLOAK_POSTGRES_PORT=5433

⚠️ Use a different port than other projects (e.g. readmodel) to avoid conflicts.

Inside Docker, Keycloak connects via: postgres:5432



## Realm Import

Realms are automatically imported from:

./realms/

Make sure you have a file like:

realms/sds-realm.json

Startup command:

```
command: start-dev --import-realm
```

## Resetting the Environment

To fully reset (including DB):

```
docker compose down -v
docker compose up -d
```

(or use docker compose if using Docker)

## How It Fits the Architecture

This setup aligns with a centralised IAM model:

- UI → authenticates via Keycloak
- API (GraphQL) → validates JWT tokens
- Services → enforce authorization using token claims

Keycloak acts as:

- Identity Provider (IdP)
- Token issuer (OAuth2 / OIDC)
- SSO / MFA entry point


## Notes
- This setup uses start-dev → not for production
- For production:
    - use start instead
    - configure HTTPS
    - externalise secrets
    - use managed database


# Troubleshooting
Port already in use

If 5433 or 8080 is in use:

KEYCLOAK_POSTGRES_PORT=5434

or change Keycloak port in compose:

ports:
  - "8081:8080"


# Next Steps
- Connect your UI (sds-ui) to Keycloak
- Configure clients and roles in sds-realm.json
- Add tenant-specific claims for multi-tenant support
- Integrate JWT validation in your API layer


