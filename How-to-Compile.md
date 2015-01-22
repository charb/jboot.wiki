Like any other Maven project:

```
D:\github\charb\jboot>d:\java\apache-maven-3.0.3\bin\mvn install
[INFO] Scanning for projects...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Build Order:
[INFO]
[INFO] charb:jboot:pom:1.0
[INFO] charb.jboot:loader:jar:1.0
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building charb:jboot:pom:1.0 1.0
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-install-plugin:2.3.1:install (default-install) @ jboot ---
[INFO] Installing D:\github\charb\jboot\pom.xml to d:\.m2\charb\jboot\1.0\jboot-1.0.pom
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building charb.jboot:loader:jar:1.0 1.0
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-resources-plugin:2.4.3:resources (default-resources) @ loader ---
[WARNING] Using platform encoding (Cp1252 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] Copying 3 resources
[INFO]
[INFO] --- maven-compiler-plugin:2.3.2:compile (default-compile) @ loader ---
[WARNING] File encoding has not been set, using platform encoding Cp1252, i.e. build is platform dependent!
[INFO] Compiling 123 source files to D:\github\charb\jboot\loader\target\classes
[WARNING] \github\charb\jboot\loader\src\main\java\jboot\loader\bootstrapper\splash\SplashScreen.java:[89,23] AWTUtilities is internal proprietary API and may be removed in a future release
[INFO]
[INFO] --- maven-resources-plugin:2.4.3:testResources (default-testResources) @ loader ---
[WARNING] Using platform encoding (Cp1252 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory D:\github\charb\jboot\loader\src\test\resources
[INFO]
[INFO] --- maven-compiler-plugin:2.3.2:testCompile (default-testCompile) @ loader ---
[INFO] No sources to compile
[INFO]
[INFO] --- maven-surefire-plugin:2.7.2:test (default-test) @ loader ---
[INFO] No tests to run.
[INFO] Surefire report directory: D:\github\charb\jboot\loader\target\surefire-reports

-------------------------------------------------------
 T E S T S
-------------------------------------------------------
There are no tests to run.

Results :

Tests run: 0, Failures: 0, Errors: 0, Skipped: 0

[INFO]
[INFO] --- maven-jar-plugin:2.3.1:jar (default-jar) @ loader ---
[INFO] Building jar: D:\github\charb\jboot\loader\target\loader-1.0.jar
[INFO]
[INFO] --- maven-install-plugin:2.3.1:install (default-install) @ loader ---
[INFO] Installing D:\github\charb\jboot\loader\target\loader-1.0.jar to d:\.m2\charb\jboot\loader\1.0\loader-1.0.jar
[INFO] Installing D:\github\charb\jboot\loader\pom.xml to d:\.m2\charb\jboot\loader\1.0\loader-1.0.pom
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary:
[INFO]
[INFO] charb:jboot:pom:1.0 ............................... SUCCESS [0.247s]
[INFO] charb.jboot:loader:jar:1.0 ........................ SUCCESS [4.346s]
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 4.718s
[INFO] Finished at: Thu Jan 22 22:26:23 EET 2015
[INFO] Final Memory: 13M/220M
[INFO] ------------------------------------------------------------------------
D:\github\charb\jboot>
```