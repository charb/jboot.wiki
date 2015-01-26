**You use Maven with rich dependencies and you need to run the compiled main**

While building your software, you have the ability to use different Maven projects with dependencies on internal or external maven projects. But when you have to run the created main, you have less means.

A way is to use Maven in production, or to use JBOOT.

**You want to store your maven repository on a server and check before every run for new updates**

JBOOT allows you to centralize all your Maven repository in one remote server.

**You want proxy servers of the main repository**

JBOOT also allows you to have duplicate servers containing the same Maven artifacts than the main one. 
These proxy servers will cache locally the artifacts and check before serving every artifact that it is the latest version.
