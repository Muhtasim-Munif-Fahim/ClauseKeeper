# Deploy ClauseKeeper to Fly.io

ClauseKeeper runs as a Docker container and can be deployed to [Fly.io](https://fly.io) in a few minutes.

## Prerequisites

- A [Fly.io](https://fly.io) account
- [flyctl](https://fly.io/docs/flyctl/install/) CLI installed and authenticated

## Step-by-step

1. Launch the app:

   ```bash
   flyctl launch
   ```

   When prompted:
   - Choose a region close to your users
   - Launch not deploy? **Yes** — this creates `fly.toml` without deploying yet
   - Set up a Postgres database? **No** — ClauseKeeper uses SQLite
   - Deploy now? **No**

2. Set required environment secrets:

   ```bash
   flyctl secrets set APP_SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
   ```

   Set a persistent SQLite path so data survives restarts:

   ```bash
   flyctl secrets set CLAUSEKEEPER_DB=/data/clausekeeper.db
   ```

3. Allocate a persistent volume for the SQLite database:

   ```bash
   flyctl volumes create clausekeeper_data --region <your-region> --size 1
   ```

4. Mount the volume in `fly.toml` by adding:

   ```toml
   [mounts]
     source = "clausekeeper_data"
     destination = "/data"
   ```

5. Your `fly.toml` should look like:

   ```toml
   app = "clausekeeper"
   primary_region = "iad"

   [build]
     dockerfile = "Dockerfile"

   [http_service]
     internal_port = 8000
     force_https = true

   [mounts]
     source = "clausekeeper_data"
     destination = "/data"
   ```

6. Deploy:

   ```bash
   flyctl deploy
   ```

7. Open the app:

   ```bash
   flyctl open
   ```

## Health check

After deploying, verify the app is running:

```bash
curl https://your-app-name.fly.dev/health
```

Expected response:

```json
{"status":"ok","stripe_enabled":false}
```

## Updating

Push changes to your repo, then:

```bash
flyctl deploy
```

## See also

- [Self-hosting guide](SELF_HOSTING.md) — Docker Compose, local setup, and environment variables
