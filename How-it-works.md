Here is a non exhaustive description of Java packages defined in JBOOT project.


#### **jboot.loader.model**

This package contains the POJOs used to unmarshal Maven pom files. They have been generated using Maven pom file schema.

#### **jboot.loader.node**

This package contains the beans that will represent the Maven projects with their characteristics (dependencies, real jar file, ...) once they have been 'resolved'. Once resolved a structure using beans like ModelNode, ModelNodeArtifact, ... will be created. This structure will contain as much as possible _real data_

#### **jboot.loader.resolver**

This package handles the resolving of all Maven elements (dependencies, artifacts, ...). The process of "resolving" all Maven elements consists of the following:

   * For every reachable Maven project, read its pom file and its data (artifacts, dependencies, ...)

   * For every artifact, create a bean that will ease its access

   * For every dependency, resolve the dependency and add the new created structure in the initial structure

   * List all the encountered errors and return them at the end of the process

   * For missing Maven projects, find alternative ones in the dependency tree 


#### **jboot.loader.repository.client**

This package is the API of the respositories server. It is RESTFUL and allows to:

   * ping the server

   * refresh the server memory as it has some cached objects in memory

   * "resolve" the Maven project tree starting from of a set of root Maven projects

   * download files, pom files, jar files, ...

#### **jboot.loader.upgrader**

Implements the upgrading policy. It depends on repository.client as it has to call the repository server.

#### **jboot.loader.bootstrapper**

This package handles the creation of classloaders based on the resolved Maven projects and introspects and launch the correct bootable. 

#### **jboot.repository.server**

The implementations of the repository and proxy server. 