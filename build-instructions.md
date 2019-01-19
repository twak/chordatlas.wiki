to build with mvn from the command line:

- [java development kit 1.11+](http://openjdk.java.net/install/)
- [maven](https://maven.apache.org/)
- run `mvn install` for [jutils](https://github.com/twak/jutils), [campskeleton](https://github.com/twak/campskeleton), and [siteplan](https://github.com/twak/siteplan)
- [gurobi 7.5](http://www.gurobi.com/downloads/gurobi-optimizer), installed into maven (` mvn install:install-file -Dfile=/opt/gurobi/gurobi751/linux64/lib/gurobi.jar -DgroupId=local_gurobi -DartifactId=gurobi -Dversion=751 -Dpackaging=jar`)
- run `mvn package` for [chordatlas](https://github.com/twak/chordatlas)
- the output jar appears in the `target` directory
- run with `java -jar -Xmx10g chordatlas-0.0.1-SNAPSHOT.jar`

i develop with eclipse and maven on ubuntu. relevant configuration files are in the repositories.

- main class is `org.twak.tweed.TweedFrame`
- you have to ensure gurobi is visible set in eclipse's java environment variables