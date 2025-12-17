# Release: a quick how-to

Globally: Iterate Release Candidates until there are no errors. Then Release the final version.

## Iteration for Release Candidates

### Make a branch to stabilize changes
Create a branch for the release, namely `release/X.Y.Z` where changes needed can be integrated fast, and then create Pull Requests of the working solutions

### Update the files related to versioning
* The Python version is in `setup.cfg` https://github.com/sogno-platform/dpsim/blob/master/setup.cfg#L3
* The C++ version is in `CMakelists.txt` https://github.com/sogno-platform/dpsim/blob/master/CMakeLists.txt#L4

### Create one or more Release Candidates
From the branch `release/X.Y.Z` create a tag. Name the tag as `vX.Y.Z-rcN`, and increment `N` until the resulting artifact is working correctly.

### Test the RC
Use a fresh environment and test the installation. Replace `X.Y.Z-rcN` with your current RC under test.

```shell
python3 -m venv venv
source venv/bin/activate

pip install \
  --index-url https://test.pypi.org/simple \
  --extra-index-url https://pypi.org/simple \
  dpsim==X.Y.ZrcN

python3 -c "import dpsimpy; import dpsimpyvillas; print('DPsim RC import OK')"
```
### Integrate any changes to the `master` branch
Make PRs to integrate the changes into the master branch. Keep the changes self-contained.

## Final Release

### Update versioning files and make a last PR
* The Python version is in `setup.cfg` https://github.com/sogno-platform/dpsim/blob/master/setup.cfg#L3
* The C++ version is in `CMakelists.txt` https://github.com/sogno-platform/dpsim/blob/master/CMakeLists.txt#L4
* The list of unreleased changes in `CHANGELOG.md` https://github.com/sogno-platform/dpsim/blob/master/CHANGELOG.md# 
* The version in sonar-project.properties (**do not do this for RC versions**, it modifies the way it takes changes in account!) https://github.com/sogno-platform/dpsim/blob/master/sonar-project.properties

### Push Final Release to PyPI
* Create a PR to change the versions, make sure you changed all the files.
* Create a tag for `vX.Y.Z` from the `master` branch once the PR of the version changes is merged.
* If there is some error, just use a patch version, start again. Do not delete tags.

### Create Final Release in GitHub
* Go to the Releases and create a new one https://github.com/sogno-platform/dpsim/releases/new
* Select tag label `vX.Y.Z` to create the Release from your recent tag.
* Take the example Release Notes generated, but check consistency. It can be innacurate.
* Activate the checkmark of "Create a discussion for this release"
* Go to Discussions and pin it into the announcements

### Promote
* Generate social media posts

