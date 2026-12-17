# Data Distribution Service dds

P2P sysetem of systems, 

See also
* Micro grid, Hybrid Power, <todo: consider, include link to gh project >
* NEXUS-1, robot systems,  <todo: consider, include link to jh repo>

stub

## Notes
Likely a lot of use for the AGW project

Objectives
* Composability
* Interoperability

Use Cases
* Weather Station
* Power, micro grid
* Health
* Robot Systems, consider as model for composable systems

## Status
TODO
* <todo: consider, first project, AGW focus, >
* <todo: consider, hello world edge/real-time cpa c++ project, sensor data, dds real time publish, >
* <todo: consider, hello world backend/enterprise jva java project, microservice, data persistence, integration, rules, business logic, front to back slice, >

DONE
* <done: consider, intent to commit>
* <done: consider, first cut whats out there, survey of implementations, >

## Libs

Implementation - FOSS
* <todo: markdown table>
* eProsima Fast DDS, C++, bindings; Python, Java via wrapper, . lisense; Apache 2.0, . notes; default in ROS 2, e2e latency best OSS/FOSS. OSS DDS adopted most.
* Eclipse Cyclone DDS, C, bindings; C++, Python, . lisense; EPL 2.0, . notes; embedded, small footprint, ~8MB idle, 
* OpenDDS, C++, Java (JNI), Python, . lisense; custom BSD like, . notes; object computing inc. oldest OSS DDS, CORBA history on ACE, secure, ~25MB
* PrismTech Vortex OpenSplice Community Ed., bindings; C, C++, Java, . lisense; Apache 2.0 . notes; Vortex commercial prod subset

Implementation - FOSS, emerging RUST, immature as of Q3 2026, reasses best use case in q2/q3 2027, 
* HDDS, RUST, bindings; C, C++, Python, TypeScript, . lisense; Apache 2.0 / MIT . notes; paid tier, no paywall, no ce features gate, interop tested wit RTI, FastDDS, CycloneDDS, OpenDDS, . 257 ns latency claim, 
* ZeroDDS, RUST, bindings; C, C++, C#, Java, Python, TypeScript, Flutter, . lisense; Apache 2.0 . notes; paid tier, no paywall, no ce features gate

Implementation - Proprietry, Commercial
* RTI Connext DDS, bindings; C, C++, Java, C#, . lisense; expensive, .  notes; most deployed aerospace defence, automotive, robotics , best all round benchmark performance. 
* PrismTech Vortex Opensplice, bindings; C, C++. Java, C#, .Net . lisense; mid range? . notes; long history, strong IoT

Organisations
* DDS Foundation
* Object Management Group
* ...

Messaging FOSS
* NanoMQ
* others?

Other specifications
* LoRa APRS Meteostation, [GH](https://github.com/iw1cgw/LoRa_APRS_Meteo_dds-cgw), LoRa/APRS-IS, OK2DDS, forks ddaqua6 and iw1cgw, ESP32 boards such as the LilyGO TTGO LoRa32, UK transmition on 433.775 MHz — European LoRa APRS calling frequency, typically SF12/BW125
* HADS here is the Hydrometeorological Automated Data System, GOES. US

## Output

Context diagram - generic
* General use case
* Center is distributed and federated
```
     Field     ---->     Edge     ---->     Network     ---->    Center
```

Context diagram - high level candidate architecture
* <todo: consider, candidate dds bridges, >
* <todo: consider, fiber is this necessary, only in special cases? most over mobile 4/5G network, >
```
Terrestrial communication - low frequency telemetry

      DDS      ---->    Message    ---->      LoRa      ---->    Message
     System             Broker                WiFi               Broker

Terrestrial communications - backhaul, high frequency telemetry

      DDS      ---->    Message     ---->     4G/5G     ---->    Message
     System             Broker                Mobile             Broker

Satelite communication - fallback, backhaul for remote sites no fiber no NG cell/mobile coverage

      DDS      ---->    Message    ---->    Starlink    ---->    Message
     System             Broker              / OneWeb             Broker
                                            / IRIS²
```

Context diagram - micro grid
* DDS yes
```
     TBD
```

Context diagram - hybrid power generation
* DDS likely extension of micro grid use case
```
     TBD
```

Context diagram - weather station 
* DDS possibly in some use cases, tee shirt sizing sml system
* <todo: consider, pros cons of dds for weather stations, is it over engineering to include dds for weather stations, >
```
    TBD
```

Context diagram - health
* global healthcare
* public healthcare
```
     TBD
```


## References

* DDS, OMG

