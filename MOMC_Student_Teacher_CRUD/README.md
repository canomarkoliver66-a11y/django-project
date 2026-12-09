# MOMC Student & Teacher CRUD

A responsive Django CRUD application for Students and Teachers. No login is required.

## Features
- Dashboard with student and teacher totals
- Create, view, edit, search, and delete student records
- Create, view, edit, search, and delete teacher records
- Responsive sidebar/dashboard design
- SQLite database by default; no external database setup needed

## Run on Windows (VS Code)
1. Extract the ZIP.
2. Open the `MOMC_Student_Teacher_CRUD` folder in VS Code.
3. Open Terminal in VS Code.
4. Run:

```bash
py -m venv venv
venv\\Scripts\\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

5. Open http://127.0.0.1:8000/

## Important
This project intentionally has no login. Anyone who can reach the website can add, edit, or delete records. Do not deploy it publicly with real student/teacher personal information unless access protection is added.
