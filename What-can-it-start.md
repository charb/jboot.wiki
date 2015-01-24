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

Most of the configuration is like the Java type. The only difference is that there are not classname but 2 configuration instead.

* **Type**

The script bootable is using the **javax.script** API to load a script engine. And the type will be used to load the ScriptEngine from the ScriptEngineManager.

* **Script**

The script configuration is the path of the script to execute. It will be loaded as a resource file from classloader and the ScriptEngine will be called to execute the loaded script.

In our example we defined groovy but it can be any type of script.

### **Example of command line**

```
java -cp loader-1.0.jar jboot.loader.bootstrapper.Boot -target:jboot.repository
```