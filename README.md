# Application
Application layer things, organisation logic, organisation process, organisation services, 

The things within which an application runs. The application of doing things themselves. The application of human motivation.

Applications are often composites of many IT systems capability.

Organisation systems
* Ethics - bilateral, hybrid federated, inter/intra/extra organisation
* Policy - intra organisation
* Process -  application of tasks and methods for input, throuhput, and output
* Product - application of process and rules for creation (manufacturing) of some thing
* Regulation - extra organisation
* Rules - application to process of ethics, policy, regulaton, standards, ...
* Services - application of motivation for inter/intra/extra organisation offerings
* Standards - multilateral, interoperability, inter organisation
* Sovereignty - risk, continuity, vendor lock in, security
* ...

Platform systems
* Application server
* Container server
* Interaction server
* Web server
* Middleware
* ...

Technology systems
* Http server, Apache
* Tomcat, Apache
* CyclonDDS, Eclipse
* Artemis, Apache
* ...

## Status

TODO
* <todo: consider, enterprise integration project, likely several project that break out of that seperately >
* <todo: consider, first use case for climate model, connector, >
* <todo: consider, what is the design decicion re spring interaction with the data platform, probs not direct, ponder more, >

DONE
* <done: consider, intent to commit>
* <done: consider, remove jboss and jetty from technology systems as examples as may not be used in AGW project, those listed are currently candidate systems>

## Output

* <todo: consider, remove these context diagrams from here move to Artemis, also concentrat on general use cases some of hese are very niche, >
* <tdoo: consider, overall context diagram for this likely layerd architecture >

Context diagram - sensor data ingress
* Time series data
```
Current scope
       IoT          Message             
      Device       Broker/Hub          Data  
       MQTT  ---->  Artemis   ---->  Platform

Future scope tbd
       IoT            Dedicated
      Device         MQTT Brokber 
       MQTT  ---->  Mosquitto/EMQX?  ---->  Artemis
```

Context diagram - api interaction
* dose not show api gateway, tbc
* TBD as api gateway?
```
     Spring                          Subscriber
      AMQP   ---->  Artemis   ---->     AMQP
```

Context diagram - enterprise integration
* pub/sub message queues
```
     Publisher                       Subscriber 
       AMQP  ---->  Artemis   ---->     AMQP
```

Context diagrem - dds
* pub/sub
```
    tbd
```

## References

* European alternatives for digital products, [WS](https://european-alternatives.eu/), EU, 
* Digital Independence Day, [WS](https://di.day/), DE, step-by-step instructions on how to switch, 
* Austrian IT developer Constantin Graf has compiled an almost exhaustive list of European alternatives, <todo: source link>
* <todo: source similar initiatives in other countries, >


