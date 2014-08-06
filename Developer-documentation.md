# How to create an eclipse project
`mvn generate-test-resources eclipse:eclipse`

# How to release
`export MAVEN_OPTS="-Xmx4096m -XX:MaxPermSize=2048m"`<br>
`mvn release:clean`<br>
`mvn release:prepare -DautoVersionSubmodules=true`<br>
`mvn release:perform`<br>

close then release the staging repo on Sonatype (need access rights)

update CHANGES.md using changelog.sh

use the same changelog information to create a [release in github](https://github.com/Parquet/parquet-mr/releases)

# Version of the thrift compiler to install 
'thrift -version' should yield 'Thrift version 0.7.0'

**Remark:** If you have a version of thrift installed on your system which is > 0.7.0 then follow the steps below to uninstall the recent version. Once that is done then install the Thrift version 0.7.0 by downloading the relevant tarball from Apache website.

Steps:

* If you haven't deleted source tree from which you installed, your version of Thrift by executing ./configure && make && sudo make install then just cd to the same directory and execute:
`sudo make uninstall`

* Otherwise execute: 

`git clone <repo> #else you can directly use the tar ball from Apache for your installed version`

`git checkout <revision you installed>`

`./configure # if you supplied some additional options to configure while building thrift, add them here too.`

`sudo make uninstall`

# Version of the protocol buffers compiler to install
'protoc --version' should yield 'libprotoc 2.5.0'

# The travis build fails saying that the version should be at least X.Y.Z:
```
[WARNING] Rule 0: org.semver.enforcer.RequireSemanticVersioningConformance failed with message:
Current codebase is incompatible with version <1.4.0>. Version should be at least <1.5.0>.
```
run the following command:
`mvn release:update-versions -DautoVersionSubmodules=true`
and set the version to X.Y.Z-SNAPSHOT