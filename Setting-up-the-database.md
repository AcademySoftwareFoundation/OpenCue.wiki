This page describes how to install and set up a
[PostgreSQL](https://www.postgresql.org/) database for use with OpenCue.

TODO: Review the context about the topics covered by this page after we've
finalized which sections are staying and which are moving to other pages.

## Before you begin

To follow the instructions in this guide, you'll need the following macOS
software:

*   [Homebrew](https://brew.sh/)
*   [Python](https://www.python.org/)
*   [pip](https://pypi.org/project/pip/) Python package manager

You also need to [check out the source code](Checking-out-the-source-code). The
rest of this guide assumes your current directory is the root of the checked out
source.

## Installing on macOS

Before you set up the database, make sure you complete the steps to install
PostgreSQL. For macOS, the easiest way to install PostgreSQL, is to use
[Homebrew](https://brew.sh/).

To install the database:

1.  First, run the following command to check your Homebrew installation:

    ```shell
    brew doctor
    ```

1.  Update Homebrew to the latest version:

    ```shell
    brew update
    ```

1.  Next, install PostgreSQL:

    ```shell
    brew install postgresql
    ```

1.  You also need to install the `flyway` command to perform database
    migrations:

    ```shell
    brew install flyway
    ```

1.  Finally, start the PostgreSQL software:

    ```shell
    brew services start postgres
    ```

## Creating the database

After you've installed PostgreSQL, you must create a database.

This assumes your current OS user ($USER) is a db superuser of the same name,
and that you are able to log in without a password.

To create a database:

1.  Define and export the following shell variables for a database named
    `cuebot_local`:

    ```shell
    export DB_HOST=localhost
    export DB_NAME=cuebot_local
    export DB_USER=cuebot
    export DB_PASS=changeme
    ```

1.  Create the database:

    ```shell
    createdb $DB_NAME
    createuser $DB_USER --pwprompt
    # Enter the password stored in DB_PASS when prompted
    psql -c "ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO $DB_USER" $DB_NAME
    ```

1.  To populate the database schema and some initial data, you apply database
    migrations. Run the `flyway` command to execute the migrations:

    ```shell
    flyway -url=jdbc:postgresql://$DB_HOST/$DB_NAME -user=$USER -n -locations=filesystem:cuebot/src/main/resources/conf/ddl/postgres/migrations migrate
    ```

1.  The OpenCue repository includes the PostgreSQL `demo_data.sql` file. This
    file contains a series of SQL commands to insert some sample data into the
    Cuebot database, which helps demonstrate various features of the software.
    To execute the SQL statements, run the `psql` command:

    ```shell
    psql -f cuebot/src/test/resources/conf/ddl/postgres/demo_data.sql $DB_NAME
    ```

## What's next?

*   [Deploying Cuebot](Deploying-Cuebot)

--------------------------------------------------------------------------------

Copyright &copy; 2019 The OpenCue Project Authors | Documentation Distributed
under CC BY 4.0
