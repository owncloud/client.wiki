How to do a ownCloud release of the mirall repo

* Make sure to update `mirall/ChangeLog` (use `git log --format=oneline v<lastrelease>...master` if your memory fails you)
* Pick SHAs to build from (mirall, csync)
 * `git rev-parse master` returns SHA of current checkout
* Create tar ball
 * csync `git archive <revision> --prefix=ocsync-<version>/|bzip2 > ~/releases/ocsync-<version>.tar.bz2`
 * mirall`git archive <revision> --prefix=mirall-<version>/|bzip2 > ~/releases/mirall-<version>..tar.bz2`
 * (where `<revision>` is either a sha1 sum, a branch, a tag or other ref, see `gitrevisions (7)`.)
* Upload the tarball to http://download.owncloud.com/download/ and announce it on the packaging mailing list packaging@owncloud.org
* Build Windows packages
 * Ensure ocsync uses proper sha or tar ball
 * Ensure that the [latest Qt version](http://qt-project.org/downloads#qt-lib) is installed on the machine and picked up (configure output)
* Build MacOS packages
 * Ensure ocsync uses proper sha or tar ball
 * Ensure that the [latest Qt version](http://qt-project.org/downloads#qt-lib) is being used
 * Sign package `$srcdir/admin/osx/sign_dmg.sh file.dmg <identity>`, result is in signed_file.dmg
* Build Linux packages
 * Update [OBS repository](https://build.opensuse.org/project/show?project=isv%3AownCloud%3Adevel) `isv:ownCloud:devel`
 * Check if patches still apply
* Upload to download server download.owncloud.org
  * Windows binary package
  * Mac binary package
  * source tarballs
* Re-download, check hashes (`md5sum` on Linux, `md5` on Mac)
* Perform smoke test (Install, make sure it explode, and check if all version indicators are correct)
  * If all is good, tag build SHAs from step 2
* Update [release page](http://owncloud.org/sync-clients/) and update the [changelog page](http://owncloud.org/sync-clients/releases/) with the contents from step 1.
* Update ascii changelog on http://download.owncloud.com/download/changelog-client 
* Keep the packaging mailinglist packaging@owncloud.org informed and announce the final sources.
* Create git tags in both mirall and ocsync.
* Update the updater script ```clientupdater.php```
* Take pride and celebrate!