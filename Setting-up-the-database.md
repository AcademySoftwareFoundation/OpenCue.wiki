This page describes how to install and set up a
[PostgreSQL](https://www.postgresql.org/) database for use with OpenCue.

## Before you begin

To follow the instructions in this guide, you'll need the following macOS
software:

*   [Homebrew](https://brew.sh/)
*   [Python](https://www.python.org/)
*   [pip](https://pypi.org/project/pip/) Python package manager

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

1.  Create the database and user that Cuebot will use to connect to it:

    ```shell
    createdb $DB_NAME
    createuser $DB_USER --pwprompt
    # Enter the password stored in DB_PASS when prompted
    psql -c "ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT ALL PRIVILEGES ON TABLES TO $DB_USER" $DB_NAME
    ```

## Populate the database

### Option 1: Download the published schema

Visit https://github.com/imageworks/OpenCue/releases and download the SQL files
from the latest release's Assets. There should be two - a `schema` file and a
`demo_data` file.

To populate the database:

1.  To populate the database schema and some initial data, run the `psql`
    command:

    ```shell
    psql -f <path to schema SQL file> $DB_NAME
    ```

    To see a list of flags for the `psql` tool, run the `psql --help` command.
    For example, if your database is running on a remote host, specify the `-h`
    flag. If you need to specify a different username, specify the `-U` flag.

1.  The `demo_data` SQL file contains a series of SQL commands to insert some
    sample data into the Cuebot database, which helps demonstrate various
    features of the software. To execute the SQL statements, run the `psql`
    command:

    ```shell
    psql -f <path to demo_data SQL file> $DB_NAME
    ```

### Option 2: Apply migrations from source

The OpenCue source code stores its database schema as *migrations*, which are a
sequence of SQL files which the database administrator can apply incrementally
to construct the full database schema.

While not necessary for a demo environment, we recommend this method for most
production deployments of OpenCue use. Any future changes to the PostgreSQL
schema will be published as new migrations, which allows your database
administrator to safely apply the schema changes without needing to do a full
rebuild of the database.

You will need to
[check out the source code](Checking-out-the-source-code).
The rest of this section assumes your current directory is the root of the
checked out source.

Migrations are published as raw SQL, so it should be possible to use your
database management tool of choice for applying the migrations. This example
uses [Flyway](https://flywaydb.org/).

To apply the migrations:

1.  On macOS, the easiest way to install Flyway is via Homebrew:

    ```shell
    brew install flyway
    ```

1.  Use the `flyway` command to execute the migrations:

    ```shell
    flyway -url=jdbc:postgresql://$DB_HOST/$DB_NAME -user=$USER -n -locations=filesystem:cuebot/src/main/resources/conf/ddl/postgres/migrations migrate
    ```

1.  The OpenCue repository also includes the PostgreSQL `demo_data.sql` file.
    This file contains a series of SQL commands to insert some sample data into
    the Cuebot database, which helps demonstrate various features of the
    software. To execute the SQL statements, run the `psql` command:

    ```shell
    psql -f cuebot/src/main/resources/conf/ddl/postgres/demo_data.sql $DB_NAME
    ```

    To see a list of flags for the `psql` tool, run the `psql --help` command.
    For example, if your database is running on a remote host, specify the `-h`
    flag. If you need to specify a different username, specify the `-U` flag.

## What's next?

*   [Deploying Cuebot](Deploying-Cuebot)

--------------------------------------------------------------------------------

Copyright &copy; 2019 The OpenCue Project Authors | Documentation Distributed
under CC BY 4.0
