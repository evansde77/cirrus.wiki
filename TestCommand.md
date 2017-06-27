# Test Command 


# tox Mode

# nosetests Mode

# Usage

```bash
git cirrus test --help
usage: test [-h] [--suite SUITE] [--mode {nosetests,tox}]
            [--test-options OPTIONS]

git cirrus test command

optional arguments:
  -h, --help            show this help message and exit
  --suite SUITE         test suite configuration to use as defined in the
                        test-<suite> section of cirrus.conf
  --mode {nosetests,tox}
                        Choose test runner framework
  --test-options OPTIONS
                        Optional args to pass to test runner
```

# Configuration Options

Each suite of tests is defined in the cirrus.conf for the package, with suites named as test-SUITE in the config file. 

Parameters:
- where - Directory containing tests to be executed 
- mode - tox or nosetests
- test_options - options to be passed to the test execution tool (eg -r -e py2.7 for tox, --with-coverage for nosetests etc)
