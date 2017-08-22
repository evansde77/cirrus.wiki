# VirtualenvPip Builder

The VirtualenvPip builder uses virtualenv to create a development environment during the git cirrus build command and uses pip to install packages into it. 

## Options

Using this builder the following build options are available:

 * --system-site-packages - Use system installed site packages from the parent python
 * --python - Which python binary to use 
 * -c, --clean - remove existing virtual environment
 * -u, --upgrade - Use to update the dependencies in the package requirements
 * --extra-requirements - pass extra requirements.txt files to install 

## Config Options
