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

