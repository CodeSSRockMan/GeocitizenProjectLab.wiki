# Step by step guide:

## Update the package list
  `sudo apt update`
This command updates the list of available packages from the configured repositories. It's recommended to run it before installing any new software to ensure you get the latest versions.

## Install postgreSQL
  `sudo apt install postgresql postgresql-contrib`
This command installs PostgreSQL along with additional packages that provide extra functionalities. PostgreSQL is an open-source relational database management system.

## Verify postgreSQL installation
  `sudo systemctl status postgresql`
This command checks the status of the PostgreSQL service. Ensure the service is active and running. If it's not, you can start it with `sudo systemctl start postgresql`.

## Switch to the PostgreSQL User
PostgreSQL creates a default user called postgres. To manage PostgreSQL, switch to this user:
 `sudo -i -u postgres`
 This command switches to the postgres user, which is the default user created during PostgreSQL installation. From this user, you can access the PostgreSQL console with the psql command.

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


