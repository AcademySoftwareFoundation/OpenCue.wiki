## Install PostgreSQL

### OS X

The easiest way to do this on OS X is via Homebrew.

```
brew doctor
brew update
brew install postgresql
brew services start postgres
```

## Create Database

Here we use `flyway` to apply database migrations to populate the database schema.

```
export DB_NAME=cuebot_local
createdb $DB_NAME
flyway -url=jdbc:postgresql://localhost/$DB_NAME -user=$USER -locations=filesystem:cue3bot/src/main/resources/conf/ddl/postgres/migrations migrate
```

## Build Cuebot Docker

```
cd cue3bot
docker build -t cuebot .
```

## Run Cuebot

Runs in the background and mounts ports for HTTPS, ICE, and gRPC.

```
docker run -td --name cuebot -p 8080:8080 -p 9018-9019:9018-9019 -p 8443-8444:8443-8444 cuebot
```

## Run CueCommander

```
brew install qt
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
python ./Cue3Gui
```