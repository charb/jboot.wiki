We can define a remote and central repository server which will contain the latest version of the Maven repository, exactly like Maven does with its artifacts download using its repositories.

## **What are the differences between them ?**

* **Use of checksum instead of snapshot**

JBOOT uses like Maven the same key for every artifact (groupId, artifactId, version). Once located, checking for download will rely on checksum usage. In one call, the remote repository will resolve all the tree of dependencies and computes the checksum of every artifact.

* **JBOOT repository runs in Jetty**

JBOOT repositories runs in Jetty, so you can combine Maven repositories and JBOOT one in the same Jetty server.

* **JBOOT is lighter**

JBOOT is few kilo bytes. Installing it on users desktop is easy and straightforward. And its configuration is very simple and clear. This will allow you to use Maven features without installing Maven on all user machines. And behind the scenes you can combine Maven repositories with JBOOT ones.


## **JBOOT repository configuration**

Here is a run sample:

```

D:\github\charb\jboot>d:\java\jdk1.7.0_51-x64\bin\java -cp loader\target\loader-1.0.jar jboot.loader.bootstrapper.Boot -target:jboot.repository
2015-01-24 18:27:19.020 INFO jboot.bootstrapper Using version 1.0 for dependency charb.jboot:repository
2015-01-24 18:27:19.507 INFO jboot.loader.bootstrapper.classloader.BootClassLoader Resources hash codes have been cached in 13 ms. Global Caches number of entries 1795
2015-01-24 18:27:19.526 INFO jboot.bootstrapper Launching bootable jboot.repository:1.0
2015-01-24 18:27:19.530 INFO jboot.repository.server.RepositoryRunner Starting repository server...
2015-01-24 18:27:19.531 INFO jboot.repository.server.RepositoryRunner Repository path: d:\.m2
2015-01-24 18:27:19.592 INFO jboot.repository.server.Runner Starting server at http://localhost:9999
2015-01-24 18:27:19.758:INFO:oejs.Server:jetty-8.y.z-SNAPSHOT
2015-01-24 18:27:20.213:INFO:oejs.AbstractConnector:Started SelectChannelConnector@localhost:9999
2015-01-24 18:27:20.214 INFO jboot.repository.server.Runner Server ready.

```