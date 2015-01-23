## **How to run JBOOT**

JBOOT is run using the following command line:


'''
D:\github\charb\jboot>d:\java\jdk1.7.0_51-x64\bin\java -cp loader\target\loader-1.0.jar jboot.loader.bootstrapper.Boot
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
                Default value: 'always' when at least one remote repository and exactly one local repository are specified, otherwise 'never'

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
'''

## **How to configure it**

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

* **Repositories configuration**

* **Dependencies configuration**

* **Arguments**

* **Target**

