This page describe the QA efforts that we do on ownCloud Desktop Client Development

## Manual QA

The Desktop Team currently has one dedicated QA engineer. This is how we collaborate.

### Bugfixes
Once reported bugs are fixed by one of the developers, the developer who fixed it sets the *Ready to Test* tag and mentions the SHA sum of the fixing commit. The bug is not being closed by the developer.

The QA engineer picks up the  list of bugs with the *Ready to Test* label and verifies that the bug fix. If the bug is really fixed, the QA engineer closes the bug report, ideally with a comment that it was verified successfully. If the bug is not fixed, the QA engineer removes the *Ready to Test* tag and comments the bug. The developer who worked on the bug fix picks the bug up again and fixes again.

### Releases
For releases, the QA Engineer works based on a testplan. There is a generic [testplan](http://github.com/owncloud/client/wiki/Testing-Scenarios), but also, if applicable, a release specific test plan that is linked from the generic one. Both of them have to be tested with an upcoming release.

To set up the test plans, the QA engineer needs detailed information on what new functionality or bug fixes is available in the new release. **Developers** are supposed to transfer QA related information from specific github issues to the Wiki pages. For issues, that involves information on how the issue can be reproduced, the circumstances under which stuff happens, how it was fixed. For new features, the Wiki page should explain what the new feature is, how it can be used in general, and how it can be tested.
In short words, everything that makes QA work as easy as possible should go to the Wiki pages. 

QA engineers can either work directly work from the Wiki page, or create their own testplans based on that. QA also is supposed to document the testing efforts.

### Early Involvement of QA

The earlier QA is involved in both bug fixing and new feature development, the better. QA is invited to give feedback all along the development process. This is happening in github. Developers are supposed to CC QA engineers as early as possible.

## Automatted QA

### Unit Tests
We have two collections of unit tests, one originating from csync [here](https://github.com/owncloud/client/tree/master/csync/tests) and one based on the [Qt Testing Framework](https://qt-project.org/doc/qt-5-snapshot/qtest-overview.html) available [here](https://github.com/owncloud/client/tree/master/test). To include the unit tests to the build, call cmake with the parameter ```-DUNIT_TESTING=ON```.

The tests can be run manually on Linux, but not (yet) on Windows or Mac by calling ```make test```. 

*State:* Both unit test groups are part of the continous integration server. They run on every checkin.

### tx.pl Scripts
We maintain a set of [perl based scripts](https://github.com/owncloud/client/tree/master/csync/tests/ownCloud) to perform integration tests between client and server. The scripts wrap around the command line client owncloudcmd. The basic idea is that the client directory and a test server is filled with a defined set of files through the server's WebDAV interface, completely without sync client utilization. After that, one or more sync run is performed by the script. After the sync run completed, the local and remote file trees are asserted if both are equal, or meat the expectation.

The scripts can be run manually on the developers machine on Linux, but not (yet) on Windows or Mac by calling them directly from the ```csync/tests/ownCloud``` directory of the git checkout. Prerequisite is to crate a ```t1.cfg``` file based on the template in that directory.

*State:* The tx.pl scripts are part of the continous integration server. They run on every checkin.

### Smashbox 
There is a test suite called [smashbox](http://github.com/cernbox/smashbox) which performs a whole variety of tests between server and multiple clients. 

It would be great if this test suite could run on a regular basis or even as part of the CI process, depending on the time that is needed to run the whole suite. Some reporting would be great.

*State:* Not yet running automatically but manually driven by Jakub Moscicki. Automation is WIP.

### Performance Tests
Performance tests should be done on a regular base to be able to detect changes in one or the other direction. Only performance improvements should be accepted. For that, maybe every night a defined set of data should be uploaded from one client to a server and synced down to another client. The server can be on the same machine as the clients which minimizes network latency problems.

From the server's `access_log` logfile timing information can be computed, as the `access_log` contains proper time stamps and also can [log the server processing time of a request](http://www.ducea.com/2008/02/06/apache-logs-how-long-does-it-take-to-serve-a-request/). Some characteristic duration values should be stored to be able to compare it with every run to be able to detect a tendency.

To create and handle a reproduceable, potentially huge file tree, we created a script set called **dav torture**. It can be found [here](http://github.com/owncloud/administration/davtorture) and is described in a [blog entry](https://dragotin.wordpress.com/2013/09/27/dav-torture/).

*State:* There is currently no automatted performance testing.

##Algorithm Validation
The sync algorithm is a very complex algorithm which needs to be validated especially for edge cases. Edge cases are very rare to happen, but given the huge amount of files we potentially deal with, it is very likely that even the edge cases happen.

###Documentation
A first step is proper documentation of the algorithm, so that people can read and understand the idea and chime into the discussion.

The sync alogrithm is documented in the [ownCloud Client Documentation](http://doc.owncloud.org/desktop/1.7/architecture.html).

*State:* The documentation is started but could be improved.

###Quick Check
Based on conversation we had with [Prof. Benjamin Pierce](http://www.cis.upenn.edu/~bcpierce/) in CERN, Genf, we think that sync algorithm validation would make very much sense. That can be achieved utilizing a tool called Quick Check, which does sophisticated testing on a model based approach. 

*State:* We try to get a phone call with Benjamin to discuss pros and cons.

