## Install PostgreSQL

### OS X

The easiest way to do this on OS X is via Homebrew.

```
brew doctor
brew update
brew install postgresql
brew install flyway
brew services start postgres
```

## Create Database

Here we use `flyway` to apply database migrations to populate the database schema and some initial data.

```
export DB_NAME=cuebot_local
createdb $DB_NAME
flyway -url=jdbc:postgresql://localhost/$DB_NAME -user=$USER -n -locations=filesystem:cue3bot/src/main/resources/conf/ddl/postgres/migrations migrate
psql -f cue3bot/src/test/resources/conf/ddl/postgres/demo_data.sql $DB_NAME
```

## Build Cuebot Docker

```
cd cue3bot
docker build -t cuebot .
```

## Run Cuebot

Runs in the background and mounts ports for HTTPS and gRPC.

```
docker run -td --name cuebot -p 8080:8080 -p 8443-8444:8443-8444 cuebot --datasource.cue3DataSource.url=jdbc:postgresql://host.docker.internal/$DB_NAME --datasource.cue3DataSource.username=$USER --datasource.cue3DataSource.password
```

## Run CueCommander

1. To install the required Python packages, create an isolated Python
    environment:
```
virtualenv venv
```
2. Evaluate the commands in the `activate` file in your current shell:
    Tip: To review the contents of the `activate` file, run `cat activate`.
```
source venv/bin/activate
```
3. Next, you must install several required Python packages listed in the
    `requirements.txt` file. Install the required packages using the
    [pip](https://pypi.org/project/pip/) Python package manager:

    Tip: To review the contents of the `requirements.txt` file, run `cat
    requirements.txt`.
```
pip install -r requirements.txt
```
4. Compile the the OpenCue gRPC protobuf files into Python files, so the pycue API can communicate with cuebot.
```
cd proto/ && python -m grpc_tools.protoc -I=. --
python_out=../pycue/opencue/compiled_proto --grpc_python_out=../pycue/opencue/compiled_proto *.proto && cd -
```
5. Update the `PYTHONPATH` environment variable:
```
export PYTHONPATH=./pycue/:./cuegui/:$PYTHONPATH
```
6. Start the UI:
```
python ./cuegui/cuegui/
```
