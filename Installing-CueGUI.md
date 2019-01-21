This guide shows you how to install CueGUI.

Users use CueGUI to launch, monitor, and manage OpenCue jobs.

Admins use CueGUI to:

*   Troubleshoot jobs.
*   Assign render processors to jobs.
*   Manage cue priorities.

## Before you begin

Before you start to work through this guide, complete the steps in
[Installing PyCue and PyOutline](Installing-PyCue-and-PyOutline).

You need the same Cuebot hostname that you used to configure PyCue in this guide
as well. If you don't know the Cuebot hostname, check with your OpenCue admin.

To follow the instructions in this guide, you'll need the following macOS
software:

*   [Python](https://www.python.org/)
*   [pip](https://pypi.org/project/pip/) Python package manager
*   [virtualenv](https://pypi.org/project/virtualenv/) tool

## Installing CueGUI

CueGUI is written in Python. To run CueGUI, you install a series of dependencies
and configure a virtual environment for the Python code to run inside.

To install CueGUI:

1.  To install the required Python packages, create an isolated Python
    environment:

    NOTE: Use of a virtual environment is not strictly necessary but is
    recommended to avoid conflicts with other locally installed Python
    libraries. If you already created a virtual environment in which to install
    PyCue, skip this step and use PyCue's environment for the following steps.

    ```shell
    virtualenv venv
    ```

1.  Evaluate the commands in the `activate` file in your current shell:

    TIP: To review the contents of the `activate` file, run `cat activate`.

    ```shell
    source venv/bin/activate
    ```

### Option 1: Install a published release

Visit the
[OpenCue releases page](https://github.com/imageworks/OpenCue/releases) and
download the cuegui tarball from the latest release's Assets.

```shell
export CUEGUI_TAR="<path to cuegui tar.gz>"
export CUEGUI_DIR=$(basename "$CUEGUI_TAR" .tar.gz)
tar xvzf "$CUEGUI_TAR"
cd "$CUEGUI_DIR"
pip install -r requirements.txt
python setup.py install
cd ..
rm -rf "$CUEGUI_DIR"
```

### Option 2: Install from source

Make sure you've [checked out the source code](Checking-out-the-source-code) and
your current directory is the root of the checked out source.

```shell
pip install -r requirements.txt
cd cuegui
```

You can either install CueGUI from here, and run the `cuegui` executable that
gets created:

```shell
python setup.py install
cd ..
CUEBOT_HOSTS=localhost cuegui
```

OR you can run the software directly, without installing:

```shell
CUEBOT_HOSTS=localhost python ./cuegui
```

## What's next?

*   [Installing CueSubmit](Installing-CueSubmit)
*   If you're an OpenCue admin, see [All admin guides](All-admin-guides).

--------------------------------------------------------------------------------

Copyright &copy; 2019 The OpenCue Project Authors | Documentation Distributed
under CC BY 4.0
