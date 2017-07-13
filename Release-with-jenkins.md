## Overview

https://jenkins.int.owncloud.com/view/client/ has the jobs for building clients.
The entry point is the 'official-client-trigger' job. It prepares a source tar ball and feeds it to the three builders for Windows, Mac and Linux.

## Parameters

## Download locations

Depending on the parameters, different download locations are chosen. In any case, the builder jobs for Windows and Mac will archive what they build as artifacts within Jenkins. E.g. https://jenkins.int.owncloud.com/view/client/job/official-client-win32/lastSuccessfulBuild/artifact/ - The Linux builder archives a complete download repository including all linux platforms when the build is a private build. Linux Download repositories for public builds are hosted at the openSUSE Build service:


