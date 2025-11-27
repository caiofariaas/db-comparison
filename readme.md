# Database Diff Generator with Migra

This project demonstrates how to set up a Python environment and use the **Migra** library to compare two databases and generate a SQL file containing the schema differences. ***only for postgres**
## 1. Create the virtual environment (venv)

On Windows, create the venv using:


```bash
py -m venv venv
```

## 2. Activate the virtual environment

```bash
.\venv\Scripts\activate
```

You should see `(venv)` at the beginning of your command line after activation.

## 3. Install the required libraries

```bash
pip install migra psycopg2-binary setuptools
```

### About each library

- **migra** -
  A tool used to compare the schemas of two PostgreSQL databases and generate a SQL script containing the necessary changes to synchronize them. 

- **psycopg2-binary** -
  The PostgreSQL driver for Python. Migra relies on it to establish connections with PostgreSQL databases.

- **setuptools** -
  A Python utility assisting with package installation and build processes. Some tools require it to function correctly. 

---
## 4. Generate the SQL diff between two PostgreSQL databases

Replace *username*, *password*, *host*, *port*, *old-db*, and *new-db* with your actual values:

```bash
migra postgresql://username:password@host:port/old-db postgresql://username:password@host:port/new-db --unsafe > diff.sql
```

The `diff.sql` file will contain the SQL commands required to transform **old-db** so that it matches **new-db**