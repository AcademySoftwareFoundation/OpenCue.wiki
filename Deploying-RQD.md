TODO: Add intro

## Before you begin

Before you start to work through this guide, complete the steps in
[Deploying Cuebot](Deploying-Cuebot).

```shell
# Docker for Mac only, assumes cuebot is listening on localhost
export CUEBOT_HOSTNAME="host.docker.internal"
```

If running Docker for Mac you may need to
[increase Docker's RAM limit](https://docs.docker.com/docker-for-mac/#advanced).

### Option 1: Download and run the prebuilt Docker image from DockerHub

```shell
docker pull opencue/rqd
docker run -td --name rqd01 --env CUEBOT_HOSTNAME=${CUEBOT_HOSTNAME} opencue/rqd
```

### Option 2: Build and run the RQD Docker image from source

```shell
docker build -t opencue/rqd -f rqd/Dockerfile .
docker run -td --name rqd01 --env CUEBOT_HOSTNAME=${CUEBOT_HOSTNAME} opencue/rqd
```

### Option 3: Manually install from the published release

Download the RQD tarball from
[the OpenCue GitHub releases page](https://github.com/imageworks/OpenCue/releases).

You will need `pip` and `virtualenv`. Use of a virtual environment is not
strictly necessary but is recommended to avoid conflicts with other installed
Python libraries.

```shell
export RQD_TARBALL="./rqd-1.14.0-all.tar.gz"
export RQD_DIR=$(basename "${RQD_TARBALL}" .tar.gz)
tar xvzf "$RQD_TARBALL"
virtualenv venv
source venv/bin/activate
cd "$RQD_DIR"
pip install -r requirements.txt
python setup.py install
cd ..
rm -rf "$RQD_DIR"
```

An `rqd` executable should now be available in your PATH.

This inherits the `CUEBOT_HOSTNAME` env var you set earlier.

```shell
rqd
```

### Option 4: Install and run from source

Make sure you've
[checked out the source code](Checking-out-the-source-code)
and your current directory is the root of the checked out source.

You will need `pip` and `virtualenv`. Use of a virtual environment is not
strictly necessary but is recommended to avoid conflicts with other installed
Python libraries.

```shell
virtualenv venv
source venv/bin/activate
pip install -r requirements.txt
cd proto
python -m grpc_tools.protoc -I=. --python_out=../rqd/rqd/compiled_proto --grpc_python_out=../rqd/rqd/compiled_proto ./*.proto
cd ../rqd
python setup.py install
```

An `rqd` executable should now be available in your PATH.

This inherits the `CUEBOT_HOSTNAME` env var you set earlier.

```shell
rqd
```

## What's next?

TODO: Review the next step

*   [Installing PyCue and PyOutline](Installing-Pycue-and-PyOutline)

--------------------------------------------------------------------------------

Copyright &copy; 2019 The OpenCue Project Authors | Documentation Distributed
under CC BY 4.0
