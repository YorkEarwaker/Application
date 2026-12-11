# Apache Artemis art

AMQP enterprise message queing MQTT IoT messaging, 

stub.

## Notes

Objectives
* Message queing for AGW project
* IoT messaging for AGW project

## Status
TODO
* <todo: consider, k8s artemis instance, >
* <todo: consider, add jva directory and move hwd into it>

DONE
* <done: consider, intent to commit>

## Libs

* Artemis, [WS](https://artemis.apache.org/), Apache

## Output

* <todo: consider, refactor these stream of conciousness, first cut message flows>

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
* pub/sub via dds broker
```

    tbd

```


## References


