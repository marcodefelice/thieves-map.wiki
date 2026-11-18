# Deployment and contributing

## Run locally with Docker

From the project directory:

```sh
docker compose up --build -d
```

Open <http://localhost:3000>. Docker stores SQLite data in the `reports_data` volume. Local development without Docker uses `npm ci && npm run dev` and creates a database under `data`.

## Deploy on Vercel with Turso

Vercel's local filesystem is ephemeral, so configure Turso/libSQL for persistent reports. Add both `TURSO_DATABASE_URL` and `TURSO_AUTH_TOKEN` to the Vercel environment. Keep the Production URL pointed at one persistent production database. Do not point Production at a temporary deployment branch; branches are separate databases and their reports are not automatically combined.

After changing environment variables, redeploy so the server functions use the updated configuration. Back up the database before migrations or data movement. The application does not automatically copy reports from one database or branch to another.

For the full setup, VAPID keys, and migration precautions, see the [README](https://github.com/marcodefelice/thieves-map#readme).

## Contribute

The project is free and open source. You can report a bug, request a feature, or propose a documentation change through [GitHub Issues](https://github.com/marcodefelice/thieves-map/issues). Pull requests with focused changes are welcome.

When reporting an issue, include the steps to reproduce and relevant error messages. Never include Turso tokens, VAPID private keys, private addresses, report notes, or other sensitive data in a public issue.
