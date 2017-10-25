## Overview

The internal jenkins has jobs for building Windows, Mac, and Linux clients. These can be triggered manually but also trigger each night. Internally we often see them named 'nightly' -- public repositories are called 'daily'.

Well known public download locations for Windows and Mac binaries are

* [download.owncloud.com/desktop/daily](https://download.owncloud.com/desktop/daily/?C=M;O=D)
* [download.owncloud.com/desktop/testing](https://download.owncloud.com/desktop/testing/?C=M;O=D)

Linux binaries are respresented in the above locations by `*.linux-repo.html` files linking to respective repositories below.
Linux binaries are offered in several openSUSE buildservice projects. the table below shows the project names.

### Nightly Builds (Linux)

[isv:ownCloud:desktop:daily](https://build.opensuse.org/project/subprojects/isv:ownCloud:desktop:daily) contains subprojects named after github branches. Currently `2.3`, `2.4`, and `master` are refreshed each day. Builds from other branches can be manually triggered, or added to the configuration of the official-client-nightly job.

* [isv:ownCloud:desktop:daily:2.3](https://build.opensuse.org/package/show/isv:ownCloud:desktop:daily:2.3/owncloud-client)
* [isv:ownCloud:desktop:daily:2.4](https://build.opensuse.org/package/show/isv:ownCloud:desktop:daily:2.4/owncloud-client)
* [isv:ownCloud:desktop:daily:master](https://build.opensuse.org/package/show/isv:ownCloud:desktop:daily:master/owncloud-client)

* [isv:ownCloud:testpilot:daily:2.3](https://build.opensuse.org/package/show/isv:ownCloud:testpilot:daily:2.3/owncloud-client)
* [isv:ownCloud:testpilot:daily:2.4](https://build.opensuse.org/package/show/isv:ownCloud:testpilot:daily:2.4/owncloud-client)
* [isv:ownCloud:testpilot:daily:master](https://build.opensuse.org/package/show/isv:ownCloud:testpilot:daily:master/owncloud-client)


Older documentation mentions 
* [isv:ownCloud:community:nightly](https://build.opensuse.org/package/show/isv:ownCloud:community:nightly)
* [isv:ownCloud:community:edge](https://build.opensuse.org/package/show/isv:ownCloud:community:edge)
* [isv:ownCloud:testpilot:nightly](https://build.opensuse.org/package/show/isv:ownCloud:testpilot:nightly/testpilotcloud-client)
* [isv:ownCloud:testpilot:edge](https://build.opensuse.org/package/show/isv:ownCloud:testpilot:edge/testpilotcloud-client)

which mirror the contents of 2.4 (-> nightly) and master (-> edge) respectively.



### Beta Versions and Release Candidates (Linux)

* [isv:ownCloud:community:testing](https://build.opensuse.org/package/show/isv:ownCloud:community:testing/owncloud-client)
* [isv:ownCloud:testpilot:testing](https://build.opensuse.org/package/show/isv:ownCloud:testpilot:testing/testpilotcloud-client)


### Released Versions (Linux)

* [isv:ownCloud:testpilot](https://build.opensuse.org/package/show/isv:ownCloud:testpilot/testpilotcloud-client)
* [isv:ownCloud:desktop](https://build.opensuse.org/package/show/isv:ownCloud:desktop/owncloud-client)


Packages built with the internal ownCloud buildservice are prepared via jenkins, and are documented internally.


