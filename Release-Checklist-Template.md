Copy below text into a task and tick the items:

```
Release-1 Week:
* [ ] Check if we should update the bundled sqlite3 (https://github.com/owncloud/client/tree/master/src/3rdparty/sqlite3)
* [ ] Check if we should update Sparkle on build machine (https://github.com/sparkle-project/Sparkle/releases)
* [ ] Ensure up-to-date dependencies (e.g. [latest Qt version](http://qt-project.org/downloads#qt-lib) is installed on the machine and picked up (cmake output)
* [ ] Check nightly builds are up and running, that is Jenkins jobs ownCloud-client-linux, ownCloud-client-osx and ownCloud-client-win32 all green.
* [ ] Build branded clients through the scripting machine and smoke test one or two branded clients (especially with predefined url)
* [ ] Upload a nightly build of the windows version to virustotal.com
  * Contact AV vendors whom's engine reports a virus
* [ ] Documentation should be online before the release http://doc.owncloud.org/desktop/1.X/
* [ ] QA goes over https://github.com/owncloud/mirall/wiki/Testing-Scenarios
* [ ] Communicate the release schedule on mailinglist release-coordination@owncloud.com
* [ ] Give a high level overview of the upcoming new features, changes etc.
* [ ] Make sure to have `client/ChangeLog` updated
 * use `git log --format=oneline v<lastrelease>...master` if your memory fails you
* [ ] Ensure marketing is aware and prepared for the release (social, .com website, cust. communications)
* [ ] Inform GCX knows the next version is about 1 week out (gcx@owncloud.com)

For all Betas and RCs:
* [ ] Edit ```VERSION.cmake``` to set the suffix to beta1, beta2 etc.
* [ ] Create the beta tarball using Jenkins job ownCloud-client-source
* [ ] Create build for Windows using rotor job owncloud-client-win32
* [ ] Create build for Mac using rotor, job owncloud-client-osx 
* [ ] Create Linux builds using rotor job owncloud-client-linux building both themes 'ownCloud' and 'testpilotcould'
* [ ] Copy builds from ```daily``` to ```testing``` on download.owncloud.com, double check the download links.
* [ ] Inform community mailinglists devel@owncloud.org and testpilots@owncloud.org
* [ ] Inform internal mailinglist release-coordination@owncloud.com
* [ ] Update the owncloud.org webpage, section testing, by providing a pull request to the https://github.com/owncloud/owncloud.org github repository.

Day before Release:
* [ ] Check the translations coming from transifex: All synchronized?
* [ ] Run the tx.pl scripts on the final code tag
* [ ] Run ```make test```
* [ ] Run smashbox on the final code tag
* [ ] Inform product management and marketing that we are 1 day out

On Release Day:
* [ ] Add last updates to Changelog in the client source repository.
* [ ] Pick SHAs to build from (client) (automated by `ownCloud-client-source` jenkins job)
 * `git rev-parse master` returns SHA of current checkout
* [ ] Double check ```VERSION.cmake```: Check the version number settings and suffix (beta etc.) to be removed.
* [ ] Create tar ball (automated by `ownCloud-client-source` jenkins job)
* [ ] Copy the source tarball from the daily to the stable dir on download.o.o 
* [ ] Announce the source tarball on the packaging mailing list packaging@owncloud.org
* [ ] Build Windows packages
* [ ] Build Mac OS X packages
 * Sign package `$srcdir/admin/osx/sign_dmg.sh file.dmg <identity>`, result is in signed_file.dmg (automated now)
* [ ] Build Linux packages by running the jenkins job ownCloud-client-linux with proper parameters
 * Update [OBS repository](https://build.opensuse.org/project/show?project=isv%3AownCloud%3Adesktop) `isv:ownCloud:desktop` (or `isv:ownCloud:community:testing` for RC/Beta)
 * Check if patches still apply in the linux packages
* [ ] Trigger rebuild of the branding packages, inform juergen that a new tarball is available.
* [ ] Check if the following packages are on download.owncloud.com/desktop/stable:
  * Windows binary package
  * Mac binary package
  * source tarballs
* [ ] Re-download Win and Mac builds and check signature.
* [ ] Perform smoke test (Install, make sure it does not explode, and check if all version indicators are correct)
  * If all is good, tag build SHAs from step 2
* Create an submitrequest to the www repository to update the install page and the changelog on owncloud.org
* [ ] Update ASCII changelog on http://download.owncloud.com/download/changelog-client 
* [ ] Keep the packaging mailinglist packaging@owncloud.org informed and announce the final sources.
* [ ] Create git tags in github client repository.
* [ ] Update the updater script ```clientupdater.php```
* [ ] Send out Social (tweet, blog, other)
* [ ] Send out customer communication (if any)
* [ ] Inform GCX that the new version is released (gcx@owncloud.com)
* [ ] Take pride and celebrate!
```