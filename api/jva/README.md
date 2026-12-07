# Java web service api examples 

Microservices, web services, rest, ...

See also
* Sandboxed development environments, [GH](https://github.com/YorkEarwaker/Coding-Practice/tree/main/workflows/sde), AGW view for application & systems containers, with background re containers for K8s cluster requirement in this page
* Java, [GH](https://github.com/YorkEarwaker/Coding-Practice/tree/main/ubuntu/jva), for Ubuntu linux environments for AGW projects

## Notes

Objectives
* AGW project microservices api layer

Comments - first class for AGW project
* Spring ecosystem, 
* Spring Cloud Kubernetes, K8s cloud cluster client
* Kubernetes environments dev test qa; dev - can it build, test - does it integrate, qa - does it work req, Minikube or Kind, local host cluster
* Kubernetes environments uat preprod (staging) prod; uat - is it accepted business, pre-prod - will it survice prod, prod - ship it end user, enterprise class K8s cluster, what is min hw/sw spec?
* Maven, build tool, 
* Java, OpenJDK 17 21 25, programming language, execution environment,

## Status
TDOD
* <todo: consider, java hello workd microservice Spring Boot, gradle build >
* <todo: consider, kotlin hello world microserice Spring Boot, maven build, >
* <todo: consider, evaluation kmp-lsp for Helix for kotlin/java/swift editor no JVM >
* <todo: consider, Eclipse ide project example, lower priority at this time, foss >
* <todo: consider, VSCodium ide project example, first choice at this time, foss >
* <todo: consider, evaluate java ide's for microservices foss, floss, seperate sub project, not in scope for now 2026.11.13 >
* <todo: consider, Spring web microservice, spring-boot-starter-webmvc, restful api's emmbedde http server, tomcat? >
* <todo: consider, Spring data microservice, spring-boot-starter-data-jpa, db management db interactions, decentralized, >
* <todo: consider, Spring cloud microservice, spring-cloud-starter-kubernetes-discovery, registry discovery other services, dependency K8s local host cluster>
* <todo: consider, Spring cloud microservice, spring-cloud-starter-openfeign, declarative REST communication between services >
* <todo: consider, K8s local cluster, Minikube or Kind, Kind docker out of the box, Minikube + podman driver, Minikube + LXD, Minikube + Incus, >
```
todo's to add to list above. find some order of precedence pathyway for AGW project , for these and others above

Spring Cloud Starter Gateway: For reactive API gateway functionality.
Spring Cloud Starter LoadBalancer: For client-side load balancing.
Spring Cloud Starter CircuitBreaker: For resilience patterns (using Resilience4j).
Spring Cloud Starter Stream: For event-driven microservices with Kafka/RabbitMQ. ⁠
Spring Cloud Starter Task: For short-lived microservices. ⁠
Spring Cloud Starter Vault: For secure secret management.
Spring Cloud Starter Function: For serverless function deployment.
Spring Cloud Starter Config: For centralized external configuration.
Synchronous: spring-boot-starter-restclient (RestClient, RestTemplate, @HttpExchange service clients)
Reactive: spring-boot-starter-webclient (WebClient only, no server)
Reactive server + client: spring-boot-starter-webflux (full WebFlux stack)
```
* <todo: consider, install gradle build tool, hard prequisite for /hwd-grd project, >

DONE
* <done: consider, intent to commit>
* <done: consider, Spring Cloud Netflix requirements, alternatives dependent on ecosystem, HashiCorp Consul, Alibaba Nacos, Spring Cloud Kubernates Discovery, etcd, Apache ZooKeeper, CoreDNS/K8s native DNS, all with compromises, Spring team recommend Kubernetes native for new projects, >
* <done: consider, Maven build tool first class for AGW project re Spring ecosystem, keep under review, >
* <done: consider, Java install for Spring ecosystem, hard prerequisite, installed openjdk 17 21 25, >
* <done: conisder, Java hello world microserice Spring Boot, maven build tool, see /hwd-mvn >
* <done: consider, build tool install: maven, gradle, . build tool hard prerequisite for Spring ecosystem, must be either maven or gradle or both, ant not a first class option but a example demo would nontheless be interesting at some point, wip >
* <done: consider, install maven build tool, hard prerequisit for /hwd-mvn project, success, completed, >

## Libs

Libs
* Spring Boot, [WS](https://docs.spring.io/spring-boot/index.html) Broadcom, de facto standard
* Quarkus, Red Hat
* Micromaut, Microunaut Foundation, niche

Spring Cloud -  service, discovery, registration
* Note. Eurika library remains activly mainteained by Netflix company project, only surviving Netflix component owned roadmap
* Note. Eurika in maintenance mode, Linux Foundation socre it 43/100 health "Concerning", lifecycle "Declining" 5 active maintainers, 27 day median issue response
* Note. Two seperate teams, Spring Cloud team maintain integration layer module spring-cloud-netflix using Eurekas api, Netflix host Eureka repo, own Eureka code base, design api, decide functionality, drive roadmap, use it in production, 
* Note. Spring Cloud teams guidance, for new projects, prefer Kubernates-narive or Consul over Eureka, Kubernetes-native discovery is new centre of gravity for Spring ecosystem <todo: consider, find source>
* Eureka Server, central service registry, legacy defacto, avoid for new projects
* Eureka Client, microserive auto registration on startup, discover other service queries
* Spring Cloud, [WS](https://spring.io/projects/spring-cloud), 
* Spring Cloud Kubernetes, docs [WS](https://docs.spring.io/spring-cloud-kubernetes/docs/current/reference/html/index.html), reference [WS](https://docs.spring.io/spring-cloud-kubernetes/reference/index.html), drop in replacement for Eureka client, same DiscoveryClient interface, no need for separate registry server, used K8s native dns lookup/discovery readiness probes
* Note. Kubernetes-native discovery, only works on K8s, no multi cluster federation, 
* Note. Consul IBM (others?), for multi-tenancy, hybrid, 
* Other client/registry combinations include; HashiCorp Consul, Alibaba Nacos, Spring Cloud Kubernates Discovery, etcd, Apache ZooKeeper, CoreDNS/K8s native DNS

Kubernetes local cluster - local dev env, testing, learning
* Minikube, docs [WS](https://minikube.sigs.k8s.io/docs/), official K8s SIG project for single-node/multi-node local K8s cluster, linux preferred drivers; Docker, KVM2, virtualBox, QEMU, Podman, SSH supported, 
* Kind, io [WS](https://kind.sigs.k8s.io/), [GH](https://github.com/kubernetes-sigs/kind), review [WS](https://www.thewebisfree.com/listing/kind/), Kubernetes IN Docker, tool for Kubernetes SIG Testing team, runs local clusters, 

Spring boot components - front end, migrations away from netflix ongoing
* Circuit breaker, now Resilience4j spring-cloud-starter-circuitbreaker-resilience4j, was Hystix,
* Client side load balancing, now Spring Cloud LoadBalancer spring-cloud-starter-loadbalancer, was Ribbon, 
* API gateway, now WebFlux/Netty reactive gateway or Spring Cloud Gateway Server WebMVC servlet based avoiding reactive code, was Zuul 1,
* Aggregated metrics, now Micrometer + Prometheus + Grafana, Resiliece4j exposed cercuit breaker metrics via Micrometer, scraped by Prometheus, visualised in Grafana, was Tribune - Hystrix dashboard 
* Note. Prometheus (Spring front end requirement depricated? no scraping required with OTel?)

Infrastructure components - backend end, 
* Dashboard/visualisation, Grafna, compose.yaml with LGTM stack
* Metrics storage/query, Prometheus (or Mimir)
* Trace storage/query, Tempo (or Jaeger)
* Log storage (optional), Loki
* Recieves OTLP from app, routes transforms to backends listed above, OTel Connector (optional)

Build
* Ant, legacy, possible for Spring ecosystem but not recommended, 
* Gradle, org [WS](https://gradle.org/), docs [WS](https://docs.gradle.org/current/userguide/userguide.html), first class for Spring, flexability, uses Kotlin & Groovy as DSL, multi module projects, 
* Maven, org [WS](https://maven.apache.org/), docs [WS](), enterprise default, first class for Spring, dependability, first class for AGW project, center of gravity for Java, XML

Programming Languages
* Java, jvm, OpenJDK [WS](https://openjdk.org/), frist class for microservice
* Kotlin, jvm, future scope evaluate? first class gradle scripting, 
* Groovy, jvm, future scope evaluate? legacy gradle scripting, optional native compilation, GraalVM Native Image to AOT-compile Groovy to standalone binary, investigate further
* Scala?, jvm, niche functional programming data intensive

IDE/Editor
* KMP-LSP, [GH](https://github.com/Hessesian/kmp-lsp), crate [WS](https://crates.io/crates/kmp-lsp), Helix LSP written in rust for kotlin/java/swift editing in Helix 

## Output
* hard dependency execution environment, Java, like  OpenJDK, 
* hard dependency build tool, Maven and/or Gradle
* <todo: consider, moving the build tool content elsewhere and consolidate build tool info in one location, likely under automation repo>

### Maven install
Status: Success! :)

Build tool
* Installing Maven, docs [WS](https://maven.apache.org/install.html), 
* multiple installs into /opt use symlink to set active version
* use Maven Wrapper for per project version pinning <todo: consider, research and example instance >

Maven intstall - apt
* not recommended for latest release
* check the latest apt release, often frozen one or more version behind latest, 
* if version is okay `sudo apt install -y maven` if a suitable jdk is already installed
* or `sudo apt install -y maven default-jdk` to also install the jdk dependency done.
```
$ apt-cache policy maven
maven:
  Installed: (none)
  Candidate: 3.8.7-2
  Version table:
     3.8.7-2 500
        500 http://gb.archive.ubuntu.com/ubuntu noble/universe amd64 Package
$ sudo apt install -y maven default-jdk
$ mvn -version
```

Maven install - download latest stable release
* thorough/complete, production, CI/CD, version pinned projects/teams
* java jdk dependency, not shown here
* curl dependency, not shown here
* alternatively manually download the compressed file from the repository, for no curl option
* check the latest stable maven release with curl, or visit the download web page [WS](https://maven.apache.org/download.cgi), 
```
# curl to check stable version, aid of Brave AI
# From Apache download page, maven tool version
# most reliable for scripting
$ curl -fsSL https://maven.apache.org/download.cgi \
> | grep -oE 'apache-maven-3\.[0-9]+\.[0-9]+-bin\.tar\.gz' \
> | head -n1 \
> | sed -E 's/apache-maven-([0-9.]+)-bin\.tar\.gz/\1/'
3.10.2

# From Maven Central metadata, artifact version
$ curl -fsSL https://repo1.maven.org/maven2/org/apache/maven/maven/maven-metadata.xml \
> | grep '<latest>' \
> | sed -E 's/.*<latest>(.*?)<\/latest>.*/\1/'
4.0.0-rc-7

# or
$ curl -fsSL https://repo1.maven.org/maven2/org/apache/maven/maven/maven-metadata.xml \
> | grep -oP '(?<=<version>)[^<]+' \
> | sort -V -r \
> | head -1
4.0.0-rc-7
```
* download the latest stable version 
* the binary tarball and checksum
```
# cd directory to /tmp
# to download load tarball + checksum files to
$ cd /tmp

# tarball download
# try with non verbose option first
$ curl -fLO "https://dlcdn.apache.org/maven/maven-3/3.10.2/binaries/apache-maven-3.10.2-bin.tar.gz" 

# tarball download
# try with flags for trouble shooting
# -v                 Verbose output, see exactly where it fails
# --http1.1          Forces HTTP/1.1 to avoid potential HTTP/2 framing issues
# --retry 6          Up to 5 retry attempts
# --retry-delay 5    Fixed five second pause between attempts
# --retry-all-errors Critical, by default curl only retries on timeouts
#                    and 5xx codes; a connection reset (err 56) is not
#                    considered transient without this flag
# -o _               Writes to the target file, overwrites from byte 0
#                    underscore is the path+filename   
$ curl -v --http1.1 --retry 5 --retry-delay 5 --retry-all-errors \
> -o apache-maven-3.10.2-bin.tar.gz \
> https://dlcdn.apache.org/maven/maven-3/3.10.2/binaries/apache-maven-3.10.2-bin.tar.gz

# checksum download
$ curl -fLO "https://dlcdn.apache.org/maven/maven-3/3.10.2/binaries/apache-maven-3.10.2-bin.tar.gz.sha512"

# list /tmp directory contents to see files tarball and chechsum downloaded
$ dir
apache-maven-3.10.2-bin.tar.gz
apache-maven-3.10.2-bin.tar.gz.sha512
```
* Ensure the tarball was not compromised using checksum
```
# Verify integrity of tarball with checksum
$ printf '%s %s\n' \
> "$(cat apache-maven-3.10.2-bin.tar.gz.sha512)" \
> "apache-maven-3.10.2-bin.tar.gz" | sha512sum -c -
apache-maven-3.10.2-bin.tar.gz: OK
```
* /opt is the recommended install location
```
# Extract tarball to /opt
$ sudo tar -xzf apache-maven-3.10.2-bin.tar.gz -C /opt

# check the /opt directory for the extracted contents
$ dir /opt
apache-maven-3.10.2
```
* create symlinks to maven
```
# create a stable symlink
$ sudo ln -sfn /opt/apache-maven-3.10.2 /opt/maven

# check the symlink
$ ls -l /opt/maven
lrwxrwxrwx 1 root root 24 Dec  3 19:24 /opt/maven -> /opt/apache-maven-3.10.2
```
* add the maven build tool to the system PATH
```
# Add to system PATH to a maven.sh shell script
$ sudo tee /etc/profile.d/maven.sh > /dev/null <<'EOF'
> export MAVEN_HOME=/opt/maven
> export PATH="$MAVEN_HOME/bin:$PATH"
> EOF

# check the maven.sh script contents
# show non printing characters -A
# the only non printing char must be $ signifying newline '/nl'
$ cat -A /etc/profile.d/maven.sh
export MAVEN_HOME=/opt/maven$
export PATH="$MAVEN_HOME/bin:$PATH"$
```
* Load into current session
```
$ source /etc/profile.d/maven.sh

# check environment PATH variable
$ echo $PATH
/opt/maven/bin:

# additional check
$ type -a mvn
mvn is /opt/maven/bin/mvn
```
* query maven version to check install successful
```
# verify maven version
$ mvn -version
Apache Maven 3.10.2 (61b8bc355f4c4325463c22aa9afe4e7811a290f8)
Maven home: /opt/maven
Java version: 25.0.5.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-25-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8, time zone: Europe/London
OS name: "linux", version: "7.0.0-44-generic", arch: "amd64", family: "unix"
```

Parallel installs
* Recommended pattern
* Assuming there will likely be only one per major release version
```
# Different versions coexist side by side
/opt/apache-maven-3.10.2/
/opt/apache-maven-4.0.0/

# One symlink points to the 'active' version
sudo ln -sfn /opt/apache-maven-3.10.2 /opt/maven

# Upgrate or switch: simply repoint the symlink
sudo ln -sfn /opt/apache-maven-4.0.0 /opt/maven
```

Maven Wrapper
* per project verson pinning <todo: consider, link to primary source>
* if a project <i>must</i> build with a specific point or patch release version
* the precise version on first use is downloaded and chached in `~/.m2/wrapper/`
* for project scoped builds which cannot use latest global version in `/opt`
```
# in project, pin the version via
# .mvn/wrapper/maven-wrapper.properties
# key value pair example
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/4.0.0/apache-maven-4.0.0-bin.tar.gz

# Build with the pinned version, no global Maven required
./mvnw clean install
```

### Gradle install
Build tool
* Installing Gradle, docs [WS](https://docs.gradle.org/current/userguide/installation.html#installation), 
* multiple installs into /opt use symlink to set active version
* use Gradle Wrapper for per project version pinning <todo: consider, research and example instance >

```
tbd
```

## References

* Microservice
* REST

News Papers - service, discovery, registry
* Spring Cloud 2026.0.0 (aka Paddington) Has Been Released, [WS](https://spring.io/blog/2026/11/20/spring-cloud-2026-0-0-has-been-released), 20 November 2026, Spencer Gibb, Releases, Spring blog
* Service Discovery: Eureka vs Kubernetes, [WS](https://www.javabrahman.com/spring/service-discovery-eureka-vs-kubernetes/), Nov 2026. Java Brahman, 
* Migrating Spring Cloud Eureka Registry to K8s, [WS](https://www.springcloud.io/post/2023-02/migrating-spring-cloud-eureka-registry-to-k8s/#gsc.tab=0), 2023-02-15, tutorials, Spring Cloud, 
* New Features For Spring Cloud Kubernetes In Spring Cloud 2021.0.0-M3, [WS](https://spring.io/blog/2021/10/26/new-features-for-spring-cloud-kubernetes-in-spring-cloud-2021-0-0-m3), 26 October 2021, Ryan Baxter, Engineering, Spring blog

Spring docs
* Spring, [WS](https://spring.io/)
* Spring Boot, [WS](https://docs.spring.io/spring-boot/index.html)
* Spring Cloud, [WS](https://spring.io/projects/spring-cloud)
* Spring Guides, [WS](https://spring.io/guides)
* Spring Quickstart Guide, [WS](https://spring.io/quickstart)
* Building an Application with Spring Boot, [WS](https://spring.io/guides/gs/spring-boot)
* Building a RESTful Web Service, [WS](https://spring.io/guides/gs/rest-service)
* ...
