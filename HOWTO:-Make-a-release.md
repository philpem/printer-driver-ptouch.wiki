Making a release from the Git HEAD:

* Bump the version number in 'configure.ac' (`AC_INIT...` line)
* Make sure any new printer drivers have been put in the Makefile.am
* Commit and tag the changes
* Clone the repo
* `rm -rf .git*`
* `./autogen.sh`
* `rm -rf autom4te.cache`
* Create tarball
* Create Github release from tag
* Done!