# IVY PRO — Render + External MySQL Deployment

This project uses Flask + Flask-SQLAlchemy + PyMySQL. The Flask app is `app:app` in `app.py`.

## 1. Push this project to GitHub

Run these commands in the project root (the folder containing `app.py`):

```powershell
git add .
git commit -m "Prepare IVY PRO for Render deployment"
git push origin main
```

Check that `app.py`, `config.py`, `requirements.txt`, `models/`, `routes/`, `templates/`, and `static/` are visible at the repository root.

Do not commit `.env`, local database files, passwords, or private keys. The `.gitignore` excludes `.env` and `instance/`.

## 2. Create an external MySQL database

One possible provider is Railway:

1. Create a Railway project and add a MySQL service.
2. Open the MySQL service's Variables tab. Note `MYSQLUSER`, `MYSQLPASSWORD`, and `MYSQLDATABASE`.
3. Open Settings → Networking and enable Public Networking / TCP Proxy for the MySQL service.
4. Note the public hostname and public port (or the generated `MYSQL_PUBLIC_URL`).

The database must allow external TCP connections. Keep the generated password private.

## 3. Build the SQLAlchemy connection URL

In Render, set `DATABASE_URL` using this format:

```text
mysql+pymysql://MYSQLUSER:MYSQLPASSWORD@PUBLIC_HOST:PUBLIC_PORT/MYSQLDATABASE
```

Replace every placeholder with the actual Railway value. If using Railway's generated `MYSQL_PUBLIC_URL` that begins with `mysql://`, change only its scheme to `mysql+pymysql://` for this project's PyMySQL driver. URL-encode special characters in the username or password if they appear in the URL.

## 4. Create the Render Web Service

1. In Render, choose New → Web Service.
2. Connect the GitHub repository containing this project.
3. Select branch `main`.
4. Use these settings:
   - Language: Python 3
   - Root Directory: leave blank if `app.py` is at repository root
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app`
   - Instance Type: Free for testing, or a paid plan for production requirements
5. Before deploying, add these Environment Variables:
   - `SECRET_KEY`: a long random secret value
   - `DATABASE_URL`: the external MySQL URL from step 3
6. Deploy the service and inspect its logs.

## 5. Database initialization and data

When the app starts successfully and connects to the configured MySQL database, `db.create_all()` in `app.py` creates the model tables if they do not exist. It does not import records from your local XAMPP server or from the bundled SQLite file. Export/import existing records separately if needed.

## Notes

- Render's free web services spin down after 15 minutes without inbound traffic and may take about a minute to wake up.
- Free Render filesystems are ephemeral. Keep important user data in the external MySQL database, not in local files or SQLite.
- Never put database credentials in source code or commit them to GitHub.
