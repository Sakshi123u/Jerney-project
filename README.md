
## 🔐 Authentication and Secret Handling

The current version does not include end-user login, sessions, or JWT authentication. The `author` field on posts/comments is client-supplied and must not be treated as a verified identity. See [Authentication and Secret-Handling Review](docs/AUTHENTICATION-AND-SECRETS.md) for the request flow, current credential handling, and recommended next steps.

### Docker Compose local setup

```bash
cp .env.example .env
# Edit .env and set a strong local POSTGRES_PASSWORD.
docker compose up --build
```

Do not commit the real `.env` file.