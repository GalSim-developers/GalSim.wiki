Before tagging:
* Ask GalSim-developers to all check compilation, unit tests, and demos one last time; fix any issues that arise
* Increase the version number in base.py
* Update README, INSTALL, wiki, Doxyfile, macports Portfiles, and quick reference regarding version number and outdated references in general

Tagging:

* `tag -a TAGNAME -m MESSAGE`
* `git push --tags`

After tagging:
* Get it onto fink [for selected releases], homebrew
* E-mail galsim-announce list about new tagged version
* Check Jenkins and online documentation to make sure it's all properly updated
* Put CHANGELOG stuff into HISTORY, make new blank CHANGELOG
* Increment the version number (e.g., 0.3 -> 0.3.1) on master to distinguish it from the tagged version
