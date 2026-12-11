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
* <done: consider, refactor these stream of conciousness, first cut message flows>

## Libs

* Artemis, [WS](https://artemis.apache.org/), Apache

## Output

Context diagram - enterprise integration
* pub/sub message queues
```
Core scenario
     Publisher                       Subscriber 
       AMQP  ---->  Artemis   ---->     AMQP

```

Context diagram - api interaction
* special case of core
```
Possible scenario
      Spring                          Subscriber
       AMQP  ---->  Artemis   ---->     AMQP
```

Context diagram - sensor data ingress
* Time series data, 
```
Unlikely Scenario
       IoT          Message             
      Device       Broker/Hub          Data  
       MQTT  ---->  Artemis   ---->  Platform
```

## References

* Pub/Sub
* AMQP
* STOMP
* JMS, Jakarta, Java
