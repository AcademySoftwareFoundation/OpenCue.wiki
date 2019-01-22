This guide shows you how to build a Docker image to run Cuebot.

Cuebot typically runs on a server and performs a variety of important OpenCue
management tasks, including:

*   Managing OpenCue jobs and job submissions.
*   Distributing work to render nodes.
*   Responding to API requests from client-side tools such as CueGUI.

A typical OpenCue deployment runs a single instance of Cuebot, which is shared
by all users.

## Before you begin

Before you work through the steps in this guide, make sure you complete the
steps in [Setting up the database](Setting-up-the-database).

1.  Configure database values. Use the same values you used in
    [Setting up the database](Setting-up-the-database).

    ```shell
    # This is a magic value == "localhost" on docker for mac
    export DB_HOST_IN_DOCKER=host.docker.internal
    export DB_NAME=cuebot_local
    export DB_USER=cuebot
    export DB_PASS=changeme
    ```

## Installing and running Cuebot

### Option 1: Download and run the pre-built Docker image from DockerHub

To download and run the Cuebot Docker image:

1.  Download the Docker image from Docker hub:

    ```shell
    docker pull opencue/cuebot
    ```

1.  To start Cuebot, run the Docker image:

    ```shell
    docker run -td --name cuebot -p 8080:8080 -p 8443:8443 opencue/cuebot --datasource.cueDataSource.url=jdbc:postgresql://$DB_HOST_IN_DOCKER/$DB_NAME --datasource.cueDataSource.username=$DB_USER --datasource.cueDataSource.password=$DB_PASS
    ```

### Option 2: Build and run the Cuebot Docker image from source

Make sure you've [checked out the source code](Checking-out-the-source-code) and
your current directory is the root of the checked out source.

To build and run the Cuebot Docker image:

1.  Build the Docker image and tag it as `opencue/cuebot`:

    ```shell
    docker build -t opencue/cuebot -f cuebot/Dockerfile .
    ```

1.  To start Cuebot, run the Docker image:

    ```shell
    docker run -td --name cuebot -p 8080:8080 -p 8443-8444:8443-8444 opencue/cuebot --datasource.cueDataSource.url=jdbc:postgresql://$DB_HOST_IN_DOCKER/$DB_NAME --datasource.cueDataSource.username=$DB_USER --datasource.cueDataSource.password=$DB_PASS
    ```

### Option 3: Manually install from the published release

Visit https://github.com/imageworks/OpenCue/releases and download the cuebot JAR
from the latest release's Assets.

```shell
export JAR_PATH=cuebot-0.1.14-all.jar
brew tap caskroom/versions
brew cask install java8
java -jar $JAR_PATH --datasource.cueDataSource.url=jdbc:postgresql://$DB_HOST/$DB_NAME --datasource.cueDataSource.username=$DB_USER --datasource.cueDataSource.password=$DB_PASS
```

### Option 4: Build from source

Make sure you've [checked out the source code](Checking-out-the-source-code) and
your current directory is the root of the checked out source.

```shell
cd cuebot
./gradlew shadowJar
java -jar build/libs/cuebot-all.jar --datasource.cueDataSource.url=jdbc:postgresql://$DB_HOST/$DB_NAME --datasource.cueDataSource.username=$DB_USER --datasource.cueDataSource.password=$DB_PASS
```

## What's next?

*   [Deploying RQD](Deploying-RQD)

--------------------------------------------------------------------------------

Copyright &copy; 2019 The OpenCue Project Authors | Documentation Distributed
under CC BY 4.0
