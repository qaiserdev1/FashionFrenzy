# FashionFrenzy

Multi-role fashion e-commerce platform: a Flask API on Supabase with three
Angular frontends for customers, retailers and administrators.

## Apps

| Folder | Port | Role |
|---|---|---|
| `admin` | 3000 | Platform administration |
| `user` | 3001 | Customer storefront |
| `retailer` | 3002 | Retailer dashboard |

## Stack

- **API** — Flask, Flask-Mail, Flask-Bcrypt
- **Database, storage and auth** — Supabase
- **Frontends** — Angular 21, TypeScript
- **Email** — SMTP for address verification, password reset and order updates

## Running the API

```bash
cd Server
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

The API runs on `http://localhost:5000`.

## Running a frontend

```bash
cd user        # or retailer / admin
npm install
npm start
```

## Configuration

Create `Server/.env`:

```ini
SUPABASE_URL=
SUPABASE_KEY=
SECRET_KEY=

MAIL_SERVER=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_USE_TLS=True
MAIL_USE_SSL=False

WEB_URL1=http://localhost:3000
WEB_URL2=http://localhost:3001
WEB_URL3=http://localhost:3002
```

The API accepts the three local origins above plus the deployed URLs in
`WEB_URL1`–`WEB_URL3`. Never commit `.env`.
