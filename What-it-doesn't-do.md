**It has nothing to do with OSGI**

JBOOT creates one classloader per Maven artifact/jar. Then it uses the declared Maven dependencies to traverse the classloaders when looking for a class.

This is the only feature in common with OSGI. It doesn't define any interface between artifact, no contract on how the version are, ...

**It is not the Java Jigsaw project**

Jigsaw project is a Java project to modularize the JDK. It will allow to have one classloader by artifact/jar.
For the moment, it is supposed to be deliverd with Java 9. JBOOT can work with any Java version.