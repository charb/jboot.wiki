A repository proxy will cache locally all artifacts fetched lazily and will always check if there is an updated version before answering client request.

Here is a description of its bootable:

```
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
```

As you can see from its description, it needs the configuration of the repositories from where to download the artifacts, the local URL on which to listen, and the path where to cache the artifacts.

