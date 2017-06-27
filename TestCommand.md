# Test Command 


# tox Mode

# nosetests Mode

# Usage:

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