# Step by step guide:

## Update the package list
  `sudo apt update`

## Install postgreSQL
  `sudo apt install postgresql postgresql-contrib`

## Verify postgreSQL installation
  `sudo systemctl status postgresql`

## Switch to the PostgreSQL User
PostgreSQL creates a default user called postgres. To manage PostgreSQL, switch to this user:
 `sudo -i -u postgres`

## Access to the PostgreSQL CLI
 Run the following command: `psql`

## Create and configure the Database:
Enter the PostgreSQL shell as the postgres user and execute the following SQL commands:
```sql
CREATE DATABASE project_db;
CREATE USER project_user WITH ENCRYPTED PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE project_db TO project_user;
ALTER ROLE project_user SET client_encoding TO 'utf8';
ALTER ROLE project_user SET default_transaction_isolation TO 'read committed';
ALTER ROLE project_user SET timezone TO 'UTC';


