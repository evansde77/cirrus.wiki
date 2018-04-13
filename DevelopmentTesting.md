# Developer Testing

## Installing from the repo 

To install and test changes, you can build a distribution from the repo including local changes and then pip install that into the cirrus venv to do live tests. 

```bash 
git clone git@github.com:evansde77/cirrus.git
cd cirrus 
python setup.py sdist   
LATEST_CIRRUS=`ls -a1tR $PWD/dist/*.tar.gz | head -1`
. ~/.cirrus/venv/bin/activate 
pip install $LATEST_CIRRUS
```

## Running integration tests 

The package contains several docker based test scripts in the [containers subdirectory](https://github.com/evansde77/cirrus/tree/develop/containers)

To run all the tests:

```bash
cd containers
bash update_build.sh
bash run_tests.sh
```

