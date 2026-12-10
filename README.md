# AquaSupply

A server-backed aquaculture feed-matching app with separate sign-in workspaces for farmers, feed vendors, management, the analysis team, and administrators.

## Live app

[Open AquaSupply](https://aquaculture-glamet.vercel.app/)

## Run locally

From this folder in PowerShell:

```powershell
python -m pip install -r requirements.txt
$env:AQUASUPPLY_SECRET_KEY = (python -c "import secrets; print(secrets.token_hex(32))")
python app.py
```

Open `http://127.0.0.1:5000` and select **Set up admin** to create the first administrator. Setup is allowed only once, while no administrator account exists. Use a password with at least 12 characters. Alternatively, create the first administrator from the terminal with `python app.py create-admin`.

## Deploy to Render

The Render Blueprint in `render.yaml` configures one Waitress web service in Singapore, an HTTPS-only session cookie, generated app and first-admin setup secrets, and a 1 GB persistent disk for the SQLite database. This avoids losing user accounts and farm data on redeploy. The disk requires a paid web service. At current listed rates, the smallest service plus this disk is approximately **US$7.25/month** (US$7 compute + US$0.25 disk), before taxes or additional usage. Review the live [Render web-service pricing](https://render.com/pricing#compute) and [persistent disk pricing](https://render.com/docs/disks), and approve the exact charges in Render before creating resources. Render also requires payment information on file.

1. Push `main` to GitHub, sign in to [Render](https://dashboard.render.com), choose **New → Blueprint**, connect `thejendramallu1/Aquaculture`, and select `main`.
2. Review the selected plan, disk, region, and monthly charge; deploy only if you accept the current cost.
3. After the health check passes, open the generated `onrender.com` address. Select **Set up admin**, copy `AQUASUPPLY_SETUP_TOKEN` from the service's **Environment** settings, and enter it along with your administrator details. Render generates both secrets; keep them private.
4. Once an administrator is created, first-time setup is permanently disabled. Create management and analysis accounts from **Team accounts**.

The persistent SQLite disk requires a single service instance, so this setup is intended for a small deployment and cannot be horizontally scaled. Back up the disk regularly. For multiple instances or higher availability, migrate to a managed PostgreSQL database before scaling.

## Deploy to Vercel

Vercel runs Flask as serverless functions, so its local filesystem cannot safely store this app's SQLite database. Vercel deployments require a managed PostgreSQL database; the app creates its tables automatically on first startup.

1. Create a PostgreSQL database with a provider such as Neon or Supabase, and copy its connection string. Use the provider's pooled connection string when available.
2. Import `thejendramallu1/Aquaculture` into Vercel and add these Production environment variables before deploying:
   - `DATABASE_URL`: the PostgreSQL connection string.
   - `AQUASUPPLY_SECRET_KEY`: a long, random secret.
   - `AQUASUPPLY_SETUP_TOKEN`: a separate, long, random one-time administrator setup token.
   - `AQUASUPPLY_COOKIE_SECURE`: `true`.
3. Deploy the project. Open its Vercel URL, choose **Set up admin**, and enter the setup token configured in Vercel. Keep both secrets private.
4. After the administrator is created, first-time setup is permanently disabled. Create Management and Analysis accounts from **Team accounts**.

Set the same variables for Preview deployments only if they should connect to a separate, non-production database. Do not use a local SQLite file or share the production database with previews.

## Account setup and workflow

1. Sign in as the administrator and create Management and Analysis team accounts from **Team accounts**.
2. Farmers and feed vendors register from their own sign-in pages. Their accounts remain pending until Management approves them.
3. Farmers submit farm requirements; vendors submit feed stock. Management reviews both before they can be used.
4. The Analysis team prepares a match from approved requests and stock. An administrator reviews and publishes it to the farmer.

Passwords are hashed on the server. Sessions use HTTP-only, same-site cookies. Local development stores data in SQLite at `instance/aquasupply.sqlite3`; Vercel stores it in the configured PostgreSQL database. Set `AQUASUPPLY_SECRET_KEY` to a long random value before starting the server so sessions survive restarts. The local app binds to localhost by default.

## Tests

```powershell
python -m unittest discover -s tests
```

The local Flask server is for development. For Render, use the configured production WSGI server; for Vercel, use the managed PostgreSQL configuration above. Always use HTTPS and a persistent secret key, and set `AQUASUPPLY_COOKIE_SECURE=true`. Do not expose the development server directly to the internet.

The recommendation score is a transparent hand-weighted baseline, not a trained or validated Linear Discriminant Analysis model or nutritional advice. Validate feed suitability and local requirements with a qualified aquaculture professional.
