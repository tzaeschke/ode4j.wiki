First, switch to Java 6:

`export JAVA_HOME=/usr/lib64/jvm/java-1.6.0-openjdk-1.6.0`


### How to deploy a snapshot
Go to your local git folder, such as: `~git/ode4j`

`mvn clean deploy`


### How to deploy a release
Go to your local git folder, such as: `~git/ode4j`

`mvn release:clean`

`mvn release:prepare` (`mvn release:prepare -DdryRun=true`)

`mvn release:perform`

Follow 8a [here](http://central.sonatype.org/pages/releasing-the-deployment.html).


### Troubleshooting
**[ERROR] Failed to execute goal org.apache.maven.plugins:maven-release-plugin:2.1:prepare (default-cli) on project parent: You don't have a SNAPSHOT project in the reactor projects list. -> [Help 1]**

To fix, go to `~git/ode4j` and type:

`git fetch origin`

`git reset --hard origin/master`

**[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.1:compile (default-compile) on project core: Compilation failure
[ERROR] warnings found and -Werror specified
[ERROR] -> [Help 1]**

Ensure that maven runs with a 1.6 JVM.
