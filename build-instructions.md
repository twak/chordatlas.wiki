to build with mvn from the command line:

- [java development kit 1.11+](http://openjdk.java.net/install/)
- [maven](https://maven.apache.org/)
- run `mvn install` for [jutils](https://github.com/twak/jutils), [campskeleton](https://github.com/twak/campskeleton), and [siteplan](https://github.com/twak/siteplan)
- [gurobi 7.52](http://www.gurobi.com/downloads/gurobi-optimizer), installed into maven (` mvn install:install-file -Dfile=/opt/gurobi/gurobi752/linux64/lib/gurobi.jar -DgroupId=local_gurobi -DartifactId=gurobi -Dversion=751 -Dpackaging=jar`). Note that `version=751` is just so maven picks it up via the `pom.xml`.
- run `mvn package` for [chordatlas](https://github.com/twak/chordatlas)
- the output jar appears in the `target` directory
- run with `java -jar -Xmx10g chordatlas-0.0.1-SNAPSHOT.jar`

i develop with eclipse and maven on ubuntu. relevant configuration files are in the repositories.

- main class is `org.twak.tweed.TweedFrame`
- gurobi library must be on java's library path to run the optimisation code
- the java ServiceLoader system is used to add plugins to the tweed core - additional projects (such as [tweedstreets](https://github.com/twak/tweedstreets/) should be added in chordatlas' Run (or Debug) configurations in the classpath tab.

here is a video showing the later part of setting up the build in [setting up the build in intellij](https://youtu.be/SRc9lHcx2HY).