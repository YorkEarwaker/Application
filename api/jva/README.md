# Java web service api examples 

Microservices, web services, rest, ...

## Notes

Objectives
* AGW project microservices api layer

## Status
TDOD
* <todo: conisder, java hello world microserice Spring Boot, maven build >
* <todo: consider, java hello workd microservice Spring Boot, gradle build >
* <todo: consider, kotlin hello world microserice Spring Boot?, ? build, >
* <todo: consider, Eclipse ide project example, lower priority at this time, foss >
* <todo: consider, VSCodium ide project example, first choice at this time, foss >
* <todo: consider, evaluate java ide's for microservices foss, floss, seperate sub project, not in scope for now 2026.11.13 >

DONE
* <done: consider, intent to commit>
* <done: consider, Spring Cloud Netflix, alternatives dependent on ecosystem, HashiCorp Consul, Alibaba Nacos, Spring Cloud Kubernates Discovery, etcd, Apache ZooKeeper, CoreDNS/K8s native DNS, all with compromises, Spring team recommend Kubernetes native for new projects, >

## Libs

Libs
* Spring Boot, Broadcom, de facto standard
* Quarkus, Red Hat
* Micromaut, Microunaut Foundation, niche

Service - discovery, registration
* Note. Eurika library remains activly mainteained by Netflix company project, only surviving Netflix component owned roadmap
* Note. Eurika in maintenance mode, Linux Foundation socre it 43/100 health "Concerning", lifecycle "Declining" 5 active maintainers, 27 day median issue response
* Note. Two seperate teams, Spring Cloud team maintain integration layer module spring-cloud-netflix using Eurekas api, Netflix host Eureka repo, own Eureka code base, design api, decide functionality, drive roadmap, use it in production, 
* Note. Spring Cloud teams guidance, for new projects, perfer Kubernates-narive or Consul over Eureka, Kubernetes-native discovery is new centre of gravity for Spring ecosystem <todo: consider, find source>
* Eureka Server, central service registry, 
* Eureka Client, microserive auto registration on startup, discover other service queries
* Kubernetes-native discovery, only works on K8s, no multi cluster federation, 
* Others include; HashiCorp Consul, Alibaba Nacos, Spring Cloud Kubernates Discovery, etcd, Apache ZooKeeper, CoreDNS/K8s native DNS

Kubernetes local cluster - local dev env, testing, learning
* Minikube, docs [WS](https://minikube.sigs.k8s.io/docs/), official K8s SIG project for single-node/multi-node local K8s cluster, linux preferred drivers; Docker, KVM2, virtualBox, QEMU, Podman, SSH supported, 
* Kind, io [WS](https://kind.sigs.k8s.io/), [GH](https://github.com/kubernetes-sigs/kind), review [WS](https://www.thewebisfree.com/listing/kind/), Kubernetes IN Docker, tool for Kubernetes SIG Testing team, runs local clusters, 

Spring boot components - migrations
* Circuit breaker, now Resilience4j spring-cloud-starter-circuitbreaker-resilience4j, was Hystix,
* Client side load balancing, now Spring Cloud LoadBalancer spring-cloud-starter-loadbalancer, was Ribbon, 
* api gatewayl, now WebFlux/Netty reactive gateway or Spring Cloud Gateway Server WebMVC servlet based avoiding reactive code, was Zuul 1,
* Aggregated metrics, now Micrometer + Prometheus + Grafana, Resiliece4j exposed cercuit breaker metrics via Micrometer, scraped by Prometheus, visualised in Grafana, was Tribune - Hystrix dashboard 

Build
* Gradle
* Maven, enterprise default

Programming Languages
* Java, jvm, frist class for microservice
* Kotlin, jvm, in the running
* Scala?, jvm, niche functional programming data intensive

## References

* Microservice
* REST
