JBOOT introspects all the current loaded artifacts and search for all resources jboot/targets.xml to know which bootable it can start.

For the time being there are 2 types of bootable that you can define, Java type and Script type.

### **Java Bootable**

Here is a targets file defining a Java bootable.

```
<bootables>
	<javaBootable>
		<name>jboot.repository</name>
		<version>1.0</version>
		<description>Artifact repository server</description>
		<argumentInfos>
			<argumentInfo>
				<argument>-url:</argument>
				<description>The url onto which to bind the server's listening socket.</description>
			</argumentInfo>
			<argumentInfo>
				<argument>-localrepo:</argument>
				<description>The path to the repository on the local filesystem. This argument is read from the bootstrapper's arguments.</description>
			</argumentInfo>
		</argumentInfos>
		<arguments>
			<argument>-url:http://localhost:9999</argument>
		</arguments>
		<className>jboot.repository.server.RepositoryRunner</className>
	</javaBootable>
	<javaBootable>
		<name>jboot.repository.proxy</name>
		<version>1.0</version>
		<description>Artifact repository proxy server</description>
		<argumentInfos>
			<argumentInfo>
				<argument>-url:</argument>
				<description>The url onto which to bind the server's listening socket.</description>
			</argumentInfo>
			<argumentInfo>
				<argument>-cachepath:</argument>
				<description>The path to the repository proxy cache on the local filesystem. Default value: .jboot/repoproxy/cache</description>
			</argumentInfo>
			<argumentInfo>
				<argument>-remoterepo:&lt;id&gt;:&lt;name&gt;:&lt;host&gt;:&lt;port&gt;:&lt;version&gt;</argument>
				<description>Specifies a remote repository. This argument can be repeated to specify multiple remote repositories. This argument is read from the bootstrapper's arguments.</description>
			</argumentInfo>
		</argumentInfos>
		<arguments>
			<argument>-url:http://localhost:9998</argument>
		</arguments>
		<className>jboot.repository.server.proxy.RepositoryProxyRunner</className>
	</javaBootable>
</bootables>
```

* **Version**

The version of the bootable.


* **Name**

The unique id of the bootable.


* **Description**

A description that will be printed when the help is called.


* **Arguments informations**

Description for every argument that will be printed when the help is called.


*  **Default arguments**

You also have the ability to define default arguments outside the bootable code.


* **ClassName**

The classname of the Java class that will contain the static main to call.



### **Script Bootable**

Here is a targets file defining a Script bootable.

```
<bootables>
	<scriptBootable>
		<name>script1</name>
		<version>1.0</version>
		<description>Sample</description>
		<argumentInfos>
			<argumentInfo>
				<argument>-arg1:</argument>
				<description>Description of arg1</description>
			</argumentInfo>
		</argumentInfos>
		<arguments>
			<argument>-arg1:v1</argument>
		</arguments>
		<type>groovy</type>
                <script>folder1/folder2/Script.groovy</script>
	</scriptBootable>
</bootables>
```

Most of the configuration is like the Java type. The only difference is that there are not classname but 2 configurations instead.

* **Type**

The script bootable is using the **javax.script** API to load a script engine. And the type will be used to load the ScriptEngine from the ScriptEngineManager.

* **Script**

The script configuration is the path of the script to execute. It will be loaded as a resource file from classloader and the ScriptEngine will be called to execute the loaded script.

In our example we defined groovy but it can be any type of script.

### **Example of command line**

With the following config.xml file:

```
<boot>
	<localRepositories>
		<localRepository>d:\.m2</localRepository> <!-- path of the local maven repository -->
	</localRepositories>
	<upgradePolicy>never</upgradePolicy>

	<dependencies>
		<dependency>
			<groupId>charb.jboot</groupId>
			<artifactId>repository</artifactId>
		</dependency>
	</dependencies>
</boot>

```

we have the following display when help is called:

```

D:\github\charb\jboot>d:\java\jdk1.7.0_51-x64\bin\java -cp loader\target\loader-1.0.jar jboot.loader.bootstrapper.Boot -h
2015-01-24 17:40:45.635 INFO jboot.bootstrapper Using version 1.0 for dependency charb.jboot:loader
2015-01-24 17:40:46.125 INFO jboot.loader.bootstrapper.classloader.BootClassLoader Resources hash codes have been cached in 14 ms. Global Caches number of entries 2014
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
d:\.m2

No remote repositories specified.

No custom artifacts specified.

Upgrade policy: never

Dependencies:
charb.jboot:loader:1.0

No excludes specified.

No default arguments specified.

No bootable targets definition files specified.

2015-01-24 17:40:46.227 WARNING jboot.bootstrapper Found duplicate bootable definition of jboot.repository:1.0
2015-01-24 17:40:46.229 WARNING jboot.bootstrapper Found duplicate bootable definition of jboot.repository.proxy:1.0
-----------------
Bootable targets:
-----------------

Target: jboot.repository.proxy:1.0
        Description: Artifact repository proxy server
        Arguments info:
                -url:
                        The url onto which to bind the server's listening socket.
                -cachepath:
                        The path to the repository proxy cache on the local filesystem. Default value: .jboot/repoproxy/cache
                -remoterepo:<id>:<name>:<host>:<port>:<version>
                        Specifies a remote repository. This argument can be repeated to specify multiple remote repositories. This argument is read from the bootstrapper's arguments.
        Predefined arguments:
                -url:http://localhost:9998

Target: jboot.repository:1.0
        Description: Artifact repository server
        Arguments info:
                -url:
                        The url onto which to bind the server's listening socket.
                -localrepo:
                        The path to the repository on the local filesystem. This argument is read from the bootstrapper's arguments.
        Predefined arguments:
                -url:http://localhost:9999


D:\github\charb\jboot>

```