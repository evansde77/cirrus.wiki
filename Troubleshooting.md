# Troubleshooting 

## Installation

* See [Installation Issues](Installation#common-issues)
* See [Conda Installation Issues](CondaInstallation#common-install-issues)

## Build 

* Build fails with virtualenv is not compatible with this system or executable 

Symptom is a failed git cirrus build, something similar to:

```
git cirrus build
2017-07-12;INFO;Bootstrapping virtualenv: /project/venv
2017-07-12;INFO;local(virtualenv -p python3  /project/venv)
Using base prefix '/Users/user/anaconda'
...
ERROR: The executable /project/venv/bin/python3 is not functioning
...
ERROR: virtualenv is not compatible with this system or executable
2017-07-12;ERROR;Error running command:
Encountered a bad command exit code!

Command: 'virtualenv -p python3  /project/venv'

Exit code: 100
```

The issue here is using a conda provided python with a non-conda installed cirrus. 
The options to resolve this are either:
 * Reinstall cirrus using conda-installer.sh 
 * Change your default python interpreter to the same one you installed cirrus with

Cirrus decides on which method to use for build (venv or conda) based on the python it is installed with. 

 

