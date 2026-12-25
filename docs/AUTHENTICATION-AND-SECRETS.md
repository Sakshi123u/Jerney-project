# Authentication and Secret-Handling Review

## Current application authentication status

The current application does not implement end-user authentication. There are no signup or login endpoints, password-hashing flow, session cookies, JWT access or refresh tokens, authentication middleware, role checks, or ownership checks in the posts and comments routes.

The React client calls the Express API through the Axios client in `frontend/src/api.js`. The client does not attach an `Authorization` header or maintain a login session. Nginx proxies `/api/` requests to the backend; Express parses JSON and routes requests to the posts and comments handlers; those handlers use the PostgreSQL connection pool.

The `author` value accepted by post and comment creation is request data supplied by the client. It is a display label, not proof of identity. Until authentication and authorization are implemented, API write and delete routes must be treated as accessible to any caller who can reach the API.

## Request path

```text
React UI
  -> Axios client (frontend/src/api.js)
  -> Nginx reverse proxy (/api/)
  -> Express app (backend/src/index.js)
  -> posts/comments route handlers
  -> PostgreSQL connection pool (backend/src/db.js)
```

## Credential and token handling

- Docker Compose reads the PostgreSQL username, password, and database name from a root `.env` file rather than embedding a reusable password in YAML.
- `.env.example` contains placeholders only. Copy it to `.env` and replace the password with a strong random value for local use.
- The root `.env` file is ignored by Git. Never commit real credentials, tokens, private keys, or production secrets.
- The database host port is bound to `127.0.0.1` so it is not exposed on every host network interface by default. Containers still communicate over the Compose network.
- The Kubernetes manifest has used Kubernetes Secret data. Base64 encoding is not encryption; restrict cluster access and use an external secret manager or sealed/external-secret workflow for production.
- GitHub Actions `GITHUB_TOKEN` is a workflow identity for repository/package operations. It is not an application-user token.
- EKS IAM/API access controls who can administer the Kubernetes cluster. It is separate from authentication for blog users.

## Recommended next security work

1. Add signup/login endpoints and hash passwords with Argon2id or bcrypt.
2. Choose a secure session design (prefer HttpOnly, Secure, SameSite cookies for a browser app) or carefully managed short-lived access tokens with refresh-token rotation.
3. Add authentication middleware and enforce post/comment ownership and role checks on every write/delete route.
4. Restrict CORS to the deployed frontend origin, add request rate limits, and validate request bodies.
5. Add automated tests proving anonymous callers cannot perform protected actions and users cannot modify another user's content.

These are recommendations, not features currently implemented by this repository.