## **How to run JBOOT**

JBOOT is run using the following command line


```
java -cp loader-1.0.jar jboot.loader.bootstrapper.Boot
Boot command line syntax: Boot [arguments]
        -configfile:<uri>
                Specifies the location of the boot configuration file.
                Default value: ./config.xml

        -target:<name>[:<version>]
                Specifies the name and optionally the version of the bootable target to launch.

        -localrepo:<path>
                Specifies the path to the local artifacts repository. This argument can be repeated to specify multiple local repositories.
                Default value: ./.jboot/repository

        -upgradepolicy:[always|never|tryandcontinue]
                Specifies the policy to use for upgrading artifacts in the local repository.
                Default value: always when at least one remote repository and exactly one local repository are specified, otherwise never

        -remoterepo:<id>:<name>:<host>:<port>:<version>
                Specifies a remote repository. This argument can be repeated to specify multiple remote repositories.

        -customartifact:<groupid>::<artifactid>::<version>::[<classifier>]::[<pom>][::<resource>...]
                Specifies a custom artifact. This argument can be repeated to specify multiple custom artifacts.

        -dependency:<groupid>:<artifactid>:<version>
                Specifies a dependency. This argument can be repeated to specify multiple dependencies.

        -exclude:<groupid>:<artifactid>
                Specifies a global exclude. This argument can be repeated to specify multiple global excludes.

        -bootablefile:<uri>
                Specifies the location of a file containing bootable target definitions. This argument can be repeated to specify multiple file locations.

        -h | -help | /?
                Displays this message and lists the discovered bootable targets and their description.

        -loglevel:[INFO|FINE|FINER|FINEST]
                Specifies the granularity of log messages.
                Default value: INFO

        -showsplash:[true|false]
                Determines if the splash screen is displayed.
                Default value: false

        -splash:<path>
                Specifies the path of the splash image.
                Default value: defaultSplashScreen.png

------------------
Boot Configuration
------------------

Local repositories:
D:\github\charb\jboot\.jboot\repository

No remote repositories specified.

No custom artifacts specified.

Upgrade policy: never

No dependencies specified.

No excludes specified.

No default arguments specified.

No bootable targets definition files specified.

```

## **How to configure JBOOT**

All the configuration can be done either by command line either by a configuration file. JBOOT search for the argument first in the command line, if it doesn't find it it will take the one in the configuration file.

This is the global configuration file:

```
<boot>
	<!--
	<localRepositories>
		<localRepository>./.jboot/repository</localRepository>
	</localRepositories>
	-->
	<upgradePolicy>always</upgradePolicy> <!-- never | tryandcontinue -->

	<repositories>
		<!--repository>
			<id>proxy</id>
			<name>Repository Proxy</name>
			<url>http://localhost:9999/</url>
		</repository-->
		<repository>
			<id>default</id>
			<name>Default Repository Server</name>
			<url>http://localhost2:9999/</url>
		</repository>		
	</repositories>
	<!--
	<customArtifacts>
		<customArtifact>
			<groupId>gid</groupId>
			<artifactId>aid</artifactId>
			<version>1.0</version>
			<classifier></classifier> //optional
			<pom>path</pom> //optional
			<resources> //optional
				<resource>path</resource>
			</resources>
		</customArtifact>
	</customArtifacts>
	-->
	<dependencies>
		<dependency>
			<groupId>charb.sample</groupId>
			<artifactId>sample</artifactId>
		</dependency>
	</dependencies>
	<!--
	<arguments>
		<argument>-arg</argument>
	</arguments>
	-->
	<!--
	<bootableUris>
		<bootableUri>uri</bootableUri>
	</bootableUris>
	-->
	<!--
	<target>
		<name>target_name</name>
		<version>1.0</version>
	</target>
	-->
</boot>

```

* **Local repository configuration**

The local repository will contain all the maven repositories. By default it is equal to ".jboot". It is rarely needed to change it.

* **Upgrade policy configuration**

The upgrade policy configuration allows JBOOT to know how to behave towards remote repositories:

   1. **never**. JBOOT will not try to upgrade the local repository using remote repositories. 

   2. **always**. JBOOT will try to upgrade the local repository using remote repositories. It will try to call each repository using the order in which they appear in the configuration file. If none of them answers, JBOOT will not continue and fail.

   3. **tryandcontinue**. JBOOT will do as previously and if it fails it will try to continue and run the Java main.
 

* **Repositories configuration**

This list of remote repositories is used by the upgrade policy. There should be at least one configured if the upgrade is always or tryandcontinue.


* **Dependencies configuration**

The list of dependencies which will be used as root dependencies. JBOOT will traverse all reachable dependencies from these root and build a classloader for each Maven artifact. 

Obviously a more complex algorithm will be done remotely by the repository for the upgrade. Locally and then remotely all the tree of dependencies will be traversed and for each artifact a structure containing its groupid, artifactid, version, checksum will be created. The comparison of the two trees will be used to determine if an artifact should be downloaded locally or not.


* **Arguments**

Arguments that will be passed to the bootable.

* **Target**

JBOOT defines a simple mechanism like the Maven plugins to introspect and list all possible executable artifacts that it can launch in all their dependencies. These executable or bootable have an unique name and the target is the name of the bootable that you would like to run.