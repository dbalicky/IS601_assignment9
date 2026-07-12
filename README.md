# Setup

## Set python version to 3.10.11

```bash
pyenv local 3.10.11
```
## Create and activate venv

```bash
python3 -m venv venv
source venv/bin/activate
```

## Install dependencies from requirements.txt

```bash
pip install -r requirements.txt
```

## Initialize and connect to GitHub repository

```bash
git init
```

```bash
git remote set-url origin git@github.com:dbalicky/IS601_assignment9.git
```

## Build docker compose file

Open docker desktop app

```bash
docker compose up --build
```

## Accessing postgres admin

Make sure docker is running

```bash 
docker compose up --build
# or docker compose up
```

Go to localhost:5050

- Enter username: admin@example.com

- Enter password: admin

### Add new server

1. Click 'Add New Server'

2. Go to Connection tab

3. Enter name: db

4. Server: 5432

5. Enter Maintenance database: fastapi_db

6. Enter Username and Password: postgres

7. Save

### Add tables

1. Navigate to fastapi_db -> Schemas

2. Open Tools -> Query Editor

3. Enter SQL code and execute

## Delete everything in docker conatiner

```bash
docker compose down -v
```

# Issues

### Pytest AssertionErrors

```bash
FAILED tests/e2e/test_e2e.py::test_calculator_add - AssertionError: assert '' == 'Result: 15'
FAILED tests/e2e/test_e2e.py::test_calculator_divide_by_zero - AssertionError: assert '' == 'Error: Canno...vide by zero!'
```

   Replaced:

```bash
assert page.inner_text('#result') == 'Result: 15'
```
   With:

```bash
expect(page.locator("#result")).to_have_text("Result: 15")
```

   Replaced:

```bash
assert page.inner_text('#result') == 'Error: Cannot divide by zero!'
```
   With:

```bash
expect(page.locator("#result")).to_have_text("Error: Cannot divide by zero!")
```

### Docker compose build error

```bash
Error response from daemon: Conflict. The container name "/fastapi_calculator" is already in use by container "8e04196be7d93196b5f399c58b914ffb67d13d41d65644a94e4e4e06194276c8". You have to remove (or rename) that container to be able to reuse that name.
```

Removed old Compose container by running:

```bash
docker compose down
docker rm -f fastapi_calculator
```
### Postgres db failed to start

```bash
Container postgres_db Error dependency db failed to start
```

Replaced:

```bash
image: postgres
```

With:

```bash
image: postgres:17
```