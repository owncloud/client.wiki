Copy below text into a task and tick the items:

```
Release-1 Week:
* [ ] Ensure up-to-date dependencies (e.g. [latest Qt version](http://qt-project.org/downloads#qt-lib) is installed on the machine and picked up (configure output)
* [ ] Test nightly to check for regressions with upstream
* [ ] Build branded clients and smoke test one or two branded clients (especially with predefined url)
* [ ] Build a test release with all the libs you want to ship, and upload the windows version to virustotal.com
  * Contact AV vendors whom's engine reports a virus
* [ ] Documentation should be online before the release http://doc.owncloud.org/desktop/1.X/
* [ ] QA goes over https://github.com/owncloud/mirall/wiki/Testing-Scenarios

On Release Day:
* [ ] Make sure to update `mirall/ChangeLog` 
 * use `git log --format=oneline v<lastrelease>...master` if your memory fails you
* [ ] Pick SHAs to build from (mirall) (automated by `mirall-source` jenkins job)
 * `git rev-parse master` returns SHA of current checkout
* [ ] Create tar ball (automated by `mirall-source` jenkins job)
 * csync `git archive <revision> --prefix=ocsync-<version>/|bzip2 > ~/releases/ocsync-<version>.tar.bz2`
 * mirall`git archive <revision> --prefix=mirall-<version>/|bzip2 > ~/releases/mirall-<version>..tar.bz2`
 * (where `<revision>` is either a sha1 sum, a branch, a tag or other ref, see `gitrevisions (7)`.)
* [ ] Copy the source tarball from the daily to the stable dir on download.o.o 
* [ ] Announce the source tarball on the packaging mailing list packaging@owncloud.org
* [ ] Build Windows packages
* [ ] Build Mac OS X packages
 * Sign package `$srcdir/admin/osx/sign_dmg.sh file.dmg <identity>`, result is in signed_file.dmg (automated now)
* [ ] Build Linux packages
 * Update [OBS repository](https://build.opensuse.org/project/show?project=isv%3AownCloud%3Adesktop) `isv:ownCloud:desktop` (or `isv:ownCloud:community:testing` for RC/Beta)
 * Check if patches still apply
* [ ] Trigger rebuild of the branding packages, best by pinging juergen that a new tarball is available.
* [ ] Check if all packages are on download.owncloud.com/desktop/stable
  * Windows binary package
  * Mac binary package
  * source tarballs
* [ ] Re-download, check signature.
* [ ] Perform smoke test (Install, make sure it does not explode, and check if all version indicators are correct)
  * If all is good, tag build SHAs from step 2
* Create an submitrequest to the www repository to update the install page and the changelog on owncloud.org
* [ ] Update ASCII changelog on http://download.owncloud.com/download/changelog-client 
* [ ] Keep the packaging mailinglist packaging@owncloud.org informed and announce the final sources.
* [ ] Create git tags in mirall.
* [ ] Update the updater script ```clientupdater.php```
* [ ] Take pride and celebrate!
```