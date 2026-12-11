# Messaging msg

stub.

## Notes

Objectives
* Integration layer messaging concerns
* Data ingress concerns IoT telemetry

## Status
TODO
* <todo: consider, Apache Artemis amqp mqtt stomp + others, legacy foss ActiveMQ RabbitMQ, OpenMQ, mqtt is a red herring for iot at scales, but mqtt might be useful as test alternative to dedicatd mqtt if its already up and running as an amqp message queuing option >
* <todo: consider, Eclipse Mosiquitto for single node dedicated mqtt broker as central server, no clustering so in prod at scale load balanced x3 instances but no an HA option, msq/ for project directory name? >
* <todo: consider, NanoMQ for edge can run on MCU zypher for unrelable network uplinks and extreme weather events or other natural disaster disruptive events or similar, use cases hybrid power + micro grid + weather station + wireles networked sensors + other to define, nmq/ as project directory name?  >

DONE
* <done: consider, intent to commit>

## References

* Messaging, 
* MQTT, IoT k's M's devices in the field to central broker
* AMQP, enterprise service a to service b
* STOMP, ?
* JMS, jakarta, 
