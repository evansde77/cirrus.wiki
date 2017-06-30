# Release Command 

The cirrus release command contains several commands related to triggering, building and merging releases following a git flow style workflow using release branches. While the release process can be run locally, it also can be automated with a CI platform such as Jenkins to allow hands off triggering of releases, builds and distribution vi a pypi. 

## New Release 

The `git cirrus release new` command handles bootstrapping a new release branch by incrementing the package version, generating release notes from the git commit history as well as optionally bumping dependency versions in requirements.txt to automate build chains where a downstream package is updated. 

Cirrus uses semantic versioning, so the new release is created with a flag indicating which version number (major, minor, micro) to increment. 
To bump dependencies, you can specify the --bump option multiple times, it expects two arguments each time, one for package and one for the version to use. 

```bash
usage: release [command] new [-h] [--micro] [--minor] [--major]
                             [--bump BUMP BUMP] [--no-remote]

optional arguments:
  -h, --help        show this help message and exit
  --micro
  --minor
  --major
  --bump BUMP BUMP  package versions to update in requirements.txt, eg --bump
                    argparse 1.2.1 --bump womp 9.9.9
  --no-remote       dont push release branch to remote
```

Examples:

Create a new micro release
```bash
git cirrus release new --micro
```
Create a new micro release and set the requests dependency version to 2.3.0
```bash
git cirrus release new --micro --bump requests 2.3.0 
```