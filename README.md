# Car-Wash-Booking-System

## Database configuration

Install the project dependencies:

```powershell
python -m pip install -r requirements.txt
```

Set `DATABASE_URL` to use PostgreSQL. For example, in PowerShell:

```powershell
$env:DATABASE_URL = "postgresql+psycopg://postgres:YOUR_PASSWORD@localhost:5432/car_wash"
```

Replace `YOUR_PASSWORD` with your PostgreSQL password and create the `car_wash`
database first. If `DATABASE_URL` is unset, the app uses SQLite in its instance
folder. The Flask-SQLAlchemy extension is available as `db` from `flaskr`.