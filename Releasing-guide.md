A special tag_release.py script has been added to facilitate the releasing process.
This script uses `github-release` tool from [here](https://github.com/aktau/github-release).

In order to create a new release one should:
* Issue a PR with changes to the master branch of the cms-gem-daq-project/xhal repository
* Go through regular review process and get it merged
* **NB:** new release should be based ONLY on stable master branch
* Get a clear clone of the cms-gem-daq-project/xhal repository
* Compile all the needed binaries:
```
source setup.sh
scl enable devtoolset-6
make
source arm_compilers_env
export PETA_STAGE=/path/to/peta/stage
make -f Makefile_ctp7 clean
make -f Makefile_ctp7
```
* Modify if needed .github/uploads.cfg 
* Prepare release notes (template can be found under .github/RELEASE_NOTES_TEMPLATE.md
* tag and release with the command like (note the username which should always be cms-gem-daq-project to have release placed in the correct repository):
```
Create a [github token](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/) and set it:
```
export GITHUB_TOKEN=... 
```
python .github/tag_release.py -u cms-gem-daq-project -r xhal -t <tag name> -d $PWD/RELEASE_NOTES_TEMPLATE.md -l $PWD/.github/uploads.cfg -p -v
```
Tag name should be in a format of X.Y.Z following the semantic versioning convention: https://semver.org

Detailed information on the tag_release script can be found by running `.github/tag_release.py -h` or in its source code 