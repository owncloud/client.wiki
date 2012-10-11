How to do a ownCloud release of the mirall repo

* Pick SHAs to build from (mirall, csync)
* Create tarball
 * csync `git archive <sha> --prefix=csync-<version>|bzip2 > ~/releases/csync-<version>.bz2`
 * mirall`git archive <sha> --prefix=mirall-<version>|bzip2 > ~/releases/mirall-<version>.bz2`
* Build Windows packages
 * Ensure ocsync uses proper sha or tar ball
 * Ensure that the latest Qt is being used
* Build MacOS packages
 * Ensure ocsync uses proper sha or tar ball
 * Ensure that the latest Qt is being used
 * Sign package
* Update OBS
 * Upload new sources
 * Check if patches still apply
* Upload to server
* Re-download, check hashes
* Smoketest
* Tag build SHAs from step 1
* Update [release page](http://owncloud.org/sync-clients/)
* Take pride and celebrate!