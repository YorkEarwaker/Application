# Hello world microservice maven hwd-mvn

Java Spring Boot hello world microservice using the Maven build tool.

## Notes

Objective
* Hello World api microservice using Spring Boot
* Using the build tool Maven.

## Status
TODO
* <todo: consider, what other refinments could be made to this example project>

DONE
* <done: consider, intent to commit>
* <done: consider, minimal code set config set >

## Output
Status: Success! :)
* Some code snippets and results of running it and how to run it

Before `mvn spring-boot:run` command
* Brave AI: All lines must match (or be sub-packages). A one-character typo like exp vs xmp compiles fine — Java doesn't validate that the directory matches the package declaration at compile time (only at runtime classloading, and Spring Boot's dev mode masks that too)
```
# check package names match, they do here after a fix, in the first run they did not and nothing in the build of complie cought the fact
# first time calling http://localhost:8080/hello returned a 404 due to java file package name typo
# Brave IA recommended 
$ grep "^package" src/main/java/org/agw/api/xmp/*.java
src/main/java/org/agw/api/xmp/HelloWorldController.java:package org.agw.api.xmp;
src/main/java/org/agw/api/xmp/HelloWorld.java:package org.agw.api.xmp;
```

First run failed due to coder error in pom.xml
* Maven parse syntax error
```
# the output is not shown 
$ mvn spring-boot:run
```

Second run failed due to coder error in java files.
* Java compile syntax error 
```
# the output is not shown 
$ mvn spring-boot:run
```

Third run failed due to package naming error.
* the package naming error was not caught anywhere 
```
# the full output is not shown
$ mvn spring-boot:run

# tomcat started but url returned 404 error
Whitelabel Error Page

This application has no explicit mapping for /error, so you are seeing this as a fallback.
Fri Dec 04 18:00:30 GMT 2026
There was an unexpected error (type=Not Found, status=404).

# after stopping the Ctrl C in terminal to stop the tomcat process
^C[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  21:47 min
[INFO] Finished at: 2026-12-04T17:55:24Z
[INFO] ------------------------------------------------------------------------
```
* the problem was a misspelled package name in one of the classes even though both files were in the same directory 
* the error was fixed with both java files now reading `package org.agw.api.xmp;` 
* Brave AI suggested checking if both files were in the same package directory, which provided a hint.
* But as it turned out is was a package naming issue in the java files themselves.
```
$ cat -A HelloWorld.java
package org.agw.api.exp;$
and $ cat -A HelloWorldController.java
package org.agw.api.xmp;$
```

Successful run 
* returned `Hello World!` in the browswer window
* for url `http://localhost:8080/hello`
```
$ mvn clean spring-boot:run
[INFO] Scanning for projects...
[INFO] Loaded 24751 auto-discovered prefixes for remote repository central (prefixes-central.txt)
[INFO] 
[INFO] ---------------------< org.agw.api.xmp:helloworld >---------------------
[INFO] Building helloworld 0.0.1-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/3.3.2/maven-clean-plugin-3.3.2.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/3.3.2/maven-clean-plugin-3.3.2.pom (5.3 kB at 13 kB/s)
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-plugins/40/maven-plugins-40.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-plugins/40/maven-plugins-40.pom (8.1 kB at 231 kB/s)
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/maven-parent/40/maven-parent-40.pom
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/maven-parent/40/maven-parent-40.pom (49 kB at 959 kB/s)
Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/3.3.2/maven-clean-plugin-3.3.2.jar
Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/plugins/maven-clean-plugin/3.3.2/maven-clean-plugin-3.3.2.jar (36 kB at 615 kB/s)
[INFO] 
[INFO] --- clean:3.3.2:clean (default-clean) @ helloworld ---
[INFO] Deleting /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/target
[INFO] 
[INFO] >>> spring-boot:3.3.5:run (default-cli) > test-compile @ helloworld >>>
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ helloworld ---
[INFO] skip non existing resourceDirectory /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/src/main/resources
[INFO] skip non existing resourceDirectory /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ helloworld ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 2 source files with javac [debug parameters release 17] to target/classes
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ helloworld ---
[INFO] skip non existing resourceDirectory /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ helloworld ---
[INFO] No sources to compile
[INFO] 
[INFO] <<< spring-boot:3.3.5:run (default-cli) < test-compile @ helloworld <<<
[INFO] 
[INFO] 
[INFO] --- spring-boot:3.3.5:run (default-cli) @ helloworld ---
[INFO] Attaching agents: []

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.3.5)

2026-12-04T17:59:31.858Z  INFO 47231 --- [           main] org.agw.api.exp.HelloWorld               : Starting HelloWorld using Java 25.0.5.1 with PID 47231 (/home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/target/classes started by york-earwaker in /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd)
2026-12-04T17:59:31.862Z  INFO 47231 --- [           main] org.agw.api.exp.HelloWorld               : No active profile set, falling back to 1 default profile: "default"
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.apache.tomcat.jni.Library in an unnamed module (file:/home/york-earwaker/.m2/repository/org/apache/tomcat/embed/tomcat-embed-core/10.1.31/tomcat-embed-core-10.1.31.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

2026-12-04T17:59:32.449Z  INFO 47231 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port 8080 (http)
2026-12-04T17:59:32.462Z  INFO 47231 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2026-12-04T17:59:32.462Z  INFO 47231 --- [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/10.1.31]
2026-12-04T17:59:32.504Z  INFO 47231 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2026-12-04T17:59:32.505Z  INFO 47231 --- [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 601 ms
2026-12-04T17:59:32.882Z  INFO 47231 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
2026-12-04T17:59:32.889Z  INFO 47231 --- [           main] org.agw.api.exp.HelloWorld               : Started HelloWorld in 1.288 seconds (process running for 1.504)
2026-12-04T17:59:50.324Z  INFO 47231 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2026-12-04T17:59:50.324Z  INFO 47231 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2026-12-04T17:59:50.326Z  INFO 47231 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 1 ms
^C[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  04:04 min
[INFO] Finished at: 2026-12-04T18:03:33Z
[INFO] ------------------------------------------------------------------------
york-earwaker@york-earwaker-XPS-15-9560:~/Documents/dev/repo/application/api/jva/hwd$ mvn clean spring-boot:run
[INFO] Scanning for projects...
[INFO] Loaded 24751 auto-discovered prefixes for remote repository central (prefixes-central.txt)
[INFO] 
[INFO] ---------------------< org.agw.api.xmp:helloworld >---------------------
[INFO] Building helloworld 0.0.1-SNAPSHOT
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- clean:3.3.2:clean (default-clean) @ helloworld ---
[INFO] Deleting /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/target
[INFO] 
[INFO] >>> spring-boot:3.3.5:run (default-cli) > test-compile @ helloworld >>>
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ helloworld ---
[INFO] skip non existing resourceDirectory /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/src/main/resources
[INFO] skip non existing resourceDirectory /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/src/main/resources
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ helloworld ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 2 source files with javac [debug parameters release 17] to target/classes
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ helloworld ---
[INFO] skip non existing resourceDirectory /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ helloworld ---
[INFO] No sources to compile
[INFO] 
[INFO] <<< spring-boot:3.3.5:run (default-cli) < test-compile @ helloworld <<<
[INFO] 
[INFO] 
[INFO] --- spring-boot:3.3.5:run (default-cli) @ helloworld ---
[INFO] Attaching agents: []

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/

 :: Spring Boot ::                (v3.3.5)

2026-12-04T18:08:21.506Z  INFO 47876 --- [           main] org.agw.api.xmp.HelloWorld               : Starting HelloWorld using Java 25.0.5.1 with PID 47876 (/home/york-earwaker/Documents/dev/repo/application/api/jva/hwd/target/classes started by york-earwaker in /home/york-earwaker/Documents/dev/repo/application/api/jva/hwd)
2026-12-04T18:08:21.512Z  INFO 47876 --- [           main] org.agw.api.xmp.HelloWorld               : No active profile set, falling back to 1 default profile: "default"
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.apache.tomcat.jni.Library in an unnamed module (file:/home/york-earwaker/.m2/repository/org/apache/tomcat/embed/tomcat-embed-core/10.1.31/tomcat-embed-core-10.1.31.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

2026-12-04T18:08:22.303Z  INFO 47876 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port 8080 (http)
2026-12-04T18:08:22.315Z  INFO 47876 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2026-12-04T18:08:22.315Z  INFO 47876 --- [           main] o.apache.catalina.core.StandardEngine    : Starting Servlet engine: [Apache Tomcat/10.1.31]
2026-12-04T18:08:22.358Z  INFO 47876 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2026-12-04T18:08:22.359Z  INFO 47876 --- [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 764 ms
2026-12-04T18:08:22.604Z  INFO 47876 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port 8080 (http) with context path '/'
2026-12-04T18:08:22.610Z  INFO 47876 --- [           main] org.agw.api.xmp.HelloWorld               : Started HelloWorld in 1.597 seconds (process running for 1.817)
2026-12-04T18:08:37.015Z  INFO 47876 --- [nio-8080-exec-1] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring DispatcherServlet 'dispatcherServlet'
2026-12-04T18:08:37.015Z  INFO 47876 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Initializing Servlet 'dispatcherServlet'
2026-12-04T18:08:37.017Z  INFO 47876 --- [nio-8080-exec-1] o.s.web.servlet.DispatcherServlet        : Completed initialization in 2 ms
```
* After Ctrl C in the cli terminal
```
^C[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  04:47 min
[INFO] Finished at: 2026-12-04T18:13:06Z
[INFO] ------------------------------------------------------------------------
```

## References

