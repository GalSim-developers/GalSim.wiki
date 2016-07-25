Before tagging:
* Ask GalSim-developers to all check compilation, unit tests, and demos one last time; fix any issues that arise.  
* On each machine/system/configuration being tested, check the following:
 * scons tests
 * run_all_tests in GalSim/tests directory
 * check_yaml in GalSim/examples directory
 * check_json in GalSim/examples directory
 * check_des in GalSim/examples directory
* Check the status of [Travis CI builds](https://travis-ci.org/GalSim-developers/GalSim/builds).
* Rachel to check that `check_json` doesn't have issues with demos being out of date, and/or update it and docstrings accordingly.
* Update the `__version__` number in `_version.py` to the full M.m.r version number.
* Update README.md, Doxyfile, wiki pages with new version number.
* Ask Joe to update the online Doxygen documentation to correspond to the current master branch, and change the link name to reflect the new version number.
* Check that the online Config Documentation is correct.  (If going to a new major or minor number, there should be a file for you that isn't the one linked from the main page.  Update that.)
* Check that the [online tutorial guide](https://github.com/GalSim-developers/GalSim/wiki/Tutorials) is not out-of-date.  
* Finally, update any broken links in the quick reference guide and check for any other ways that it might be out of date.

Tagging:

```
git tag -a vM.m.r -m MESSAGE
git push --tags
git checkout -b releases/M.m
git push -u origin releases/M.m
```
where M,m are major/minor version numbers, and r is the revision.  So, the tag is something like v1.0.0, and the branch is releases/1.0.  The last two steps (making the new releases branch) only have to be done for the first revision, r=0.

After tagging:
* After a new major or minor version (i.e. not just a bugfix revision), update the version number in `galsim/_version.py` to M.(m+1) (with no revision number).
* Ask Mike to get it on fink.
* Ask Dustin to get it on homebrew.
* Ask Rachel to update macports Portfiles.
* E-mail galsim-announce list about new tagged version.
* Put CHANGELOG stuff into HISTORY (editing it down a bit for brevity), make new blank CHANGELOG
* If not just a bugfix revision (i.e. the version is M.m.0), then update the "default branch" in the GitHub settings page to make the front page on GitHub point to the new branch for this release.
* Also if not a bugfix revision, then update the link to the Config Documentation and make a new file for the next version.  (This last step is easier to do on the git cloned version of the wiki rather than online.)