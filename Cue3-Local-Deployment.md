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

```
brew install cartr/qt4/qt@4
brew install cartr/qt4/pyqt@4
virtualenv venv
cp -r $(brew --prefix)/lib/python2.7/site-packages/sip.so venv/lib/python2.7/site-packages/
cp -r $(brew --prefix)/lib/python2.7/site-packages/PyQt4 venv/lib/python2.7/site-packages/
source venv/bin/activate
pip install -r requirements.txt
cd cue3bot/src/main/proto/ && python -m grpc_tools.protoc -I=. --python_out=../../../../spi_cue/Cue3/compiled_proto --grpc_python_out=../../../../spi_cue/Cue3/compiled_proto *.proto && cd -
CUE_SLICE_DIR=cue3bot/src/main/slice/ PYTHONPATH=./spi_cue/:$PYTHONPATH python ./Cue3Gui/lib/
```

* For PySide2 Install, replaces above once PR is approved.
```
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
cd cue3bot/src/main/proto/ && python -m grpc_tools.protoc -I=. --
python_out=../../../../spi_cue/Cue3/compiled_proto --grpc_python_out=../../../../spi_cue/Cue3/compiled_proto *.proto && cd -
PYTHONPATH=./spi_cue/:$PYTHONPATH python ./Cue3Gui/lib/
```
