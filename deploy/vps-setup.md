# Ubuntu VPS deployment

This deploys the React app and Django API on `itstore.tgc.ac.tz` without Docker. Nginx serves the frontend from `/var/www/html/itstore-frontend-production` and proxies `/api/` to Gunicorn on `127.0.0.1:8001`. PostgreSQL stores application data. GitHub Actions deploys each repository after its checks pass.

## One-time VPS setup

Connect as `madini01` over SSH on port `1022`. Install the server packages:

```bash
sudo apt update
sudo apt install -y git nginx postgresql postgresql-contrib certbot python3-certbot-nginx rsync
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Prepare the application directory. It must be writable by `madini01` so GitHub Actions can upload updates there:

```bash
sudo install -d -o madini01 -g madini01 -m 755 /opt/itstore-backend
```

Clone the backend into this empty directory if it does not already contain the checkout:

```bash
git clone https://github.com/TGCTZ/itstore-backend.git /opt/itstore-backend
```

Create a PostgreSQL database and account. Replace the example password with a long generated value and keep it for the backend environment file:

```bash
sudo -u postgres psql
```

At the `psql` prompt:

```sql
CREATE USER itstore WITH PASSWORD 'REPLACE_WITH_A_LONG_RANDOM_PASSWORD';
CREATE DATABASE itstore OWNER itstore;
\q
```

Prepare the app directories and install the service and Nginx site from the backend checkout after it is uploaded once:

```bash
sudo install -d -o madini01 -g www-data -m 2755 /var/www/html/itstore-frontend-production
sudo install -m 644 /opt/itstore-backend/deploy/itstore-gunicorn.service /etc/systemd/system/itstore-gunicorn.service
sudo install -m 644 /opt/itstore-backend/deploy/nginx-itstore.conf /etc/nginx/sites-available/itstore
sudo ln -sfn /etc/nginx/sites-available/itstore /etc/nginx/sites-enabled/itstore
sudo nginx -t
sudo systemctl reload nginx
```

Install the Nginx template before requesting the certificate. Certbot updates the site with HTTPS settings; do not overwrite that active site with the plain-HTTP template afterward.

Create `/opt/itstore-backend/.env` with production values. Do not commit this file:

```dotenv
SECRET_KEY=REPLACE_WITH_A_LONG_RANDOM_DJANGO_SECRET
DEBUG=False
DATABASE_URL=postgres://itstore:REPLACE_WITH_A_LONG_RANDOM_PASSWORD@127.0.0.1:5432/itstore
ALLOWED_HOSTS=itstore.tgc.ac.tz
CORS_ALLOWED_ORIGINS=https://itstore.tgc.ac.tz
TIME_ZONE=Africa/Dar_es_Salaam
```

Restrict access to the environment file after saving it: `chmod 600 /opt/itstore-backend/.env`.

Then install the initial application version and enable its service:

```bash
cd /opt/itstore-backend
~/.local/bin/uv sync --locked --no-dev
DJANGO_SETTINGS_MODULE=config.settings .venv/bin/python manage.py migrate
sudo systemctl daemon-reload
sudo systemctl enable --now itstore-gunicorn
```

Point the DNS `A` record for `itstore.tgc.ac.tz` at `41.59.229.28` and allow inbound ports 80 and 443 in the VPS firewall. Once DNS resolves to the VPS, issue the TLS certificate:

```bash
sudo certbot --nginx -d itstore.tgc.ac.tz
```

## Enable GitHub Actions deployment

Create a dedicated deploy key on a trusted workstation (leave the passphrase empty so Actions can use it):

```bash
ssh-keygen -t ed25519 -C github-itstore-deploy -f github-itstore-deploy
```

Append `github-itstore-deploy.pub` to `/home/madini01/.ssh/authorized_keys` on the VPS. Add these Actions secrets to **each** GitHub repository (`itstore-backend` and the frontend repository):

| Secret | Value |
| --- | --- |
| `VPS_HOST` | `41.59.229.28` |
| `VPS_USER` | `madini01` |
| `VPS_SSH_PORT` | `1022` |
| `VPS_SSH_KEY` | Contents of the private key `github-itstore-deploy` |
| `VPS_KNOWN_HOSTS` | Output of `ssh-keyscan -p 1022 41.59.229.28` after verifying the fingerprint with your VPS provider |

Add the repository variable `VPS_DEPLOY_ENABLED=true` in each repo after the VPS setup and secrets are ready. This keeps deployment disabled while CI can already run. Frontend deployment triggers on `main` or `master`; backend deployment triggers on `main`.

The backend Action also runs `sudo systemctl restart itstore-gunicorn`. Allow that exact command without a password by creating `/etc/sudoers.d/itstore-deploy` with:

```sudoers
madini01 ALL=(root) NOPASSWD: /usr/bin/systemctl restart itstore-gunicorn
```

Validate it with `sudo visudo -cf /etc/sudoers.d/itstore-deploy`. After setup, pushes to `main` deploy automatically; `workflow_dispatch` can deploy manually from the Actions tab.
