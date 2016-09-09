This document describes which steps need to be performed in order to release a new version of idm-connector-bobj.

* Execute all test cases of the [[test catalog]] on all supported IDM/BOBJ release combinations
* Update the [CHANGELOG](../blob/master/CHANGELOG.md) by adding a section for the new release and by updating compare links
* Verify plain text documents are in sync with their Markdown counterparts (see [[here|How to keep plain-text documents in sync with their Markdown counterparts?]])
* Commit any changes performed up to this point: `git commit -m 'Fix issue#A and issue#B'`
* Update version in [pom.xml](../blob/master/pom.xml) (**remove -SNAPSHOT**)
* `commit -m 'Release version x.y.z'` <= this is the release commit
* Create a signed release tag: `git tag -s x.y.z -m 'x.y.z'`
* Update version in pom.xml (**increment number, add -SNAPSHOT**)
* `commit -m 'Update version to x.y.z+1-SNAPSHOT'`
* Push changes and tags: `git push --follow-tags origin master`
* Perform a clean build of the release: `mvn clean && git checkout x.y.z && mvn package`
* Draft a new release for tag x.y.z on GitHub
* Upload target/idm-connector-bobj-x.y.z.zip to GitHub as a binary attachment for the release
* Publish the release on GitHub
