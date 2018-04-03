#### 32-bit vs 64-bit ####
Starting with our new Elastic integration, Security Onion is 64-bit only.

#### UPS
Like most IT systems, Security Onion has databases and those databases don't like power outages or other ungraceful shutdowns.  To avoid power outages and having to manually repair databases, please consider a UPS.

#### Elastic Stack
With the introduction of the Elastic Stack, please note that the MINIMUM requirements are 4 CPU cores and 8GB RAM.  Those requirements increase as you monitor more traffic and consume more logs. 

Please refer to our [Architecture Page](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic-Architecture) for detailed deployment scenarios.

**We recommend placing all Elastic storage on SSD or fast spinning disk in RAID 10.**  This includes `/nsm/elasticsearch` and `/nsm/logstash`.

#### Standalone Deployments
In a standalone deployment, you're running the master server components and the sensor components all on one box, so your hardware requirements will reflect that. This is recommended for proof of concepts and evaluation purposes. Although you can deploy SO this way it is recommended that you separate the components. 

| Resource | Description |
| --- | --- |
| CPU | Used to parse incoming events, index incoming events, search meta data, capture PCAP, analyze packets, and run the front end components. The more data and events the more CPU will be required. |
| RAM | Used for Logstash, Elasticsearch, disk cache for Lucene, Snort/Suricata, Bro, Sguil, etc. This will directly impact search speeds and reliability as well as ability to process and capture traffic. |
| Disk | Used for storage of indexed metadata. The more storage the longer the retention. We recommend no more than 30 days of hot ES indices. |

Please refer to our [Architecture Page](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic-Architecture) for detailed deployment scenarios.

#### Master server with local log storage
In an enterprise distributed deployment, a master server will store logs from itself and forward nodes. It can also act as a syslog destination for other log sources to be indexed into ES. An enterprise master server should have 8 CPU cores at a minimum, 16-128GB RAM, and enough Terabytes of disk space to meet your retention requirements.  

| Resource | Description |
| --- | --- |
| CPU | Used to parse incoming events, index incoming events, search meta data. The more data and events the more CPU will be required. |
| RAM | Used for Logstash, Elasticsearch, and disk cache for Lucene. This will directly impact search speeds and reliability. |
| Disk | Used for storage of indexed metadata. The more storage the longer the retention. We recommend no more than 30 days of hot ES indices. |

Please refer to our [Architecture Page](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic-Architecture) for detailed deployment scenarios.

#### Master server with storage nodes
Since the storage nodes in this deployment scenario will be handling the parsing and indexing of events, the hardware requirements of the master are reduced. An enterprise master server should have 4-8 CPU cores, 8-16GB RAM, and 100GB to 1TB of disk space.  Many folks choose to host their master server in their VM farm since it has lower hardware requirements than sensors but needs higher reliability and availability. 


| Resource | Description |
| --- | --- |
| CPU | Used to recieve incoming events and place them into REDIS. Used to run all the front end web components and correlate search results from the storage nodes. |
| RAM | Used for Logstash and REDIS. The more RAM in this scenario increases the REDIS queue length allowing for larger queues. |
| Disk | Used for general purposes as well as the dashboards and Sguil components. |

Please refer to our [Architecture Page](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic-Architecture) for detailed deployment scenarios.

#### Storage Node
Storage Nodes are a way to increase your search and retention capacity with Elasticsearch. They do the parsing and indexing allowing you to scale horizontally to meet the needs of your data intake. 

| Resource | Description |
| --- | --- |
| CPU | Used to parse incoming events and index incoming events. The more data and events the more CPU will be required. |
| RAM | Used for Logstash, Elasticsearch, and disk cache for Lucene. This will directly impact search speeds and reliability. |
| Disk | Used for storage of indexed metadata. The more storage the longer the retention. We recommend no more than 30 days of hot ES indices. |

Please refer to our [Architecture Page](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic-Architecture) for detailed deployment scenarios.

#### Forward Node (Sensor)
Runs just the sensor components and forwards the meta data to the master. All PCAP stays local to the sensor and is accessed through use of and agent.

| Resource | Description |
| --- | --- |
| CPU | Used for analyzing and storing network traffic. The more bandwidth you are monitoring, the more CPU will be required. See below. |
| RAM | Used for write cache and processing traffic. |
| Disk | Used for storage of PCAP and metadata. Increase storage to extend your retention. |

Please refer to our [Architecture Page](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic-Architecture) for detailed deployment scenarios.

#### Heavy Node (Sensor with ES components)
Runs all the sensor components AND Elastic components locally. This dramatically increases the hardware needs. All indexed meta data and PCAP are retained locally. The master then searches this node when doing a search in Kibana.

| Resource | Description |
| --- | --- |
| CPU | Used to parse incoming events, index incoming events, search meta data. The more data and events the more CPU will be required. |
| RAM | Used for Logstash, Elasticsearch, and disk cache for Lucene. This will directly impact search speeds and reliability. |
| Disk | Used for storage of indexed metadata. The more storage the longer the retention. We recommend no more than 30 days of hot ES indices. |

Please refer to our [Architecture Page](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic-Architecture) for detailed deployment scenarios.



#### Sensor Hardware Considerations
The following hardware considerations apply to sensors. If you are using a heavy node or standalone deployment type, please note that it will dramatically increase these needs.

##### Virtualization
We recommend dedicated physical hardware (especially if you're monitoring lots of traffic) to avoid competing for resources.  Sensors can be virtualized, but you'll have to ensure that they are allocated sufficient resources.

##### CPU
Snort, Suricata, and Bro are very CPU intensive.  The more traffic you are monitoring, the more CPU cores you'll need.  A very rough ballpark estimate would be 200Mbps per Snort instance, Suricata worker, or Bro worker.  So if you have a fully saturated 1Gbps link and are running Snort and Bro, then you'll want at least 5 Snort instances and 5 Bro workers, which means you'll need at least 10 CPU cores for Snort and Bro with additional CPU cores for netsniff-ng and/or other services.

##### RAM

RAM usage is highly dependent on several variables:
  * the services that you enable
  * the **kinds** of traffic you're monitoring
  * the **actual amount of traffic** you're monitoring (example: you may be monitoring a 1Gbps link but it's only using 200Mbps most of the time)
  * the amount of packet loss that is "acceptable" to your organization

For best performance, over provision RAM so that you can fully disable swap.

The following RAM estimates are a rough guideline and assume that you're going to be running Snort/Suricata, Bro, and netsniff-ng (full packet capture) and want to minimize/eliminate packet loss.  Your mileage may vary!

If you just want to quickly evaluate Security Onion in a VM, the bare minimum amount of RAM needed is 3GB.  More is obviously better!

If you're deploying Security Onion in production on a small network (50Mbps or less), you should plan on 8GB RAM or more.  Again, more is obviously better!

If you're deploying Security Onion in production to a medium network (50Mbps - 500Mbps), you should plan on 16GB - 128GB RAM or more.

If you're deploying Security Onion in production to a large network (500Mbps - 1000Mbps), you should plan on 128GB - 256GB RAM or more.

If you're buying a new server, go ahead and max out the RAM (it's cheap!).  As always, more is obviously better!

##### Storage
Sensors that have full packet capture enabled need LOTS of storage. For example, suppose you are monitoring a link that averages 50Mbps, here are some quick calculations: 50Mb/s = 6.25 MB/s = 375 MB/minute = 22,500 MB/hour = 540,000 MB/day. So you're going to need about 540GB for one day's worth of pcaps (multiply this by the number of days you want to keep on disk for investigative/forensic purposes).  The more disk space you have, the more PCAP retention you'll have for doing investigations after the fact. Disk is cheap, get all you can!

We highly recommend using local storage whenever possible!  SAN/iSCSI/FibreChannel/NFS can be made to work, but they increase complexity, points of failure and have serious performance implications.  By using local storage, you keep everything self-contained and you don't have to worry about competing for resources. Local storage is most times the most cost efficient solution as well.

##### NIC
You'll need at least two wired network interfaces: one for management (preferably connected to a dedicated management network) and then one or more for sniffing (connected to tap or span).  Make sure you get good quality network card, especially for sniffing.  Most users report good experiences with Intel cards.

##### Packets
You need some way of getting packets into your sensor interface(s).  If you're just evaluating Security Onion, you can replay [pcaps](Pcaps).  For a production deployment, you'll need a tap or SPAN/monitor port.  Here are some inexpensive tap/span solutions:<br>

Sheer Simplicity and Portability (USB-powered):<br>
<a href='http://www.dual-comm.com/port-mirroring-LAN_switch.htm'>http://www.dual-comm.com/port-mirroring-LAN_switch.htm</a><br>

Dirt Cheap and Versatile:<br>
<a href='http://www.roc-noc.com/mikrotik/routerboard/RB260GS.html'>http://www.roc-noc.com/mikrotik/routerboard/RB260GS.html</a><br>

Netgear GS105E (requires Windows app for config):  
https://www.netgear.com/support/product/GS105E.aspx 

Netgear GS105E v2 (includes built-in web server for config):
https://www.netgear.com/support/product/GS105Ev2

low cost TAP that uses USB or Ethernet port:<br>
http://www.midbittech.com 

More exhaustive list of enterprise switches with port mirroring:<br>
<a href='http://www.miarec.com/knowledge/switches-port-mirroring'>http://www.miarec.com/knowledge/switches-port-mirroring</a><br>

##### Enterprise Tap Solutions:
 * [Net Optics / Ixia](http://www.ixiacom.com/network-visibility-products)
 * [Arista Tap Aggregation Feature Set](http://www.arista.com/en/solutions/tap-aggregation)
 * [Gigamon](http://gigamon.com)
 * [cPacket](http://cpacket.com)
 * [Bigswitch Monitoring Fabric](http://www.bigswitch.com/products/big-monitoring-fabric)
 * [Garland Technologies Taps](https://www.garlandtechnology.com/products)
 * [APCON](https://www.apcon.com/products)

##### Further Reading
https://github.com/pevma/SEPTun