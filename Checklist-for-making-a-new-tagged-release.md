Before tagging:
* Ask GalSim-developers to all check compilation, unit tests, and demos one last time; fix any issues that arise.
* Update the version and `__version__` number in `__init__.py` to the full M.m.r version number.
* Update README.md, Doxyfile, wiki pages with new version number.
* Ask Joe to update the online Doxygen documentation to correspond to the current master branch, and change the link name to reflect the new version number.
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
* After a new major or minor version (i.e. not just a bugfix revision), update the version number in `galsim/__init__.py` to M.(m+1) (with no revision number).
* Ask Mike to get it on fink.
* Ask Dustin to get it on homebrew.
* Ask Rachel to update macports Portfiles.
* E-mail galsim-announce list about new tagged version.
* Put CHANGELOG stuff into HISTORY, make new blank CHANGELOG
* If not just a bugfix revision (i.e. the version is M.m.0), then update the "default branch" in the GitHub settings page to make the front page on GitHub point to the new branch for this release.