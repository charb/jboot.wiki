Here is a non exhaustive description of Java packages defined in JBOOT project.


#### **jboot.loader.model**

This package contains the POJO used to unmarshal Maven pom files. They have been generated using Maven pom file schema.

#### **jboot.loader.node**

This package contains the beans that will represent the Maven projects with their characteristics (dependencies, real jar file, ...) once they have been 'resolved'. Once resolved a structure using beans like ModelNode, ModelNodeArtifact, ... will be created. This structure will contain as much as possible _real data_

#### **jboot.loader.resolver**

This package handles the resolving of all Maven elements (dependencies, artifacts, ...). The process of "resolving" all Maven elements is 

