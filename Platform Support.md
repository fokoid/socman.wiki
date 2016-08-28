`socman` has been tested on the following platforms against the following Python versions:

* Linux
  * Python 3.3
  * Python 3.4
  * Python 3.5
  * Python 3.5-dev
  * Python 3 (nightly)
* OSX
  * Python 3 (homebrew)
* Windows
  * Python 3.3
  * Python 3.3 (x64)
  * Python 3.4
  * Python 3.4 (x64)
  * Python 3.5
  * Python 3.5 (x64)

Linux testing was performed on TravisCI using their default Python configuration. See their [documentation](https://docs.travis-ci.com/user/languages/python#Choosing-Python-versions-to-test-against) for details of specific Python versions and environments used.
OSX testing was also performed on TravisCI, but using Python 3 installed from homebrew (Python 3.5.2 at the time of writing, see [here](http://braumeister.org/formula/python3) for details).
Windows testing was performed on AppVeyor using their default Python configuration. Again, their see their [documentation](https://www.appveyor.com/docs/installed-software/#python) for details.

## Goals

Obviously it would be better to improve testing support, especially on OSX. In addition, at some point `__future__` may be used to make `socman` compatible with Python 2 so that it could be added to the testing matrix.
