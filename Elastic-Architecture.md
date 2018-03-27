## Introduction
Below is the current proposed architecture of Security Onion on the Elastic Stack:

### High-Level Architecture Diagram
<a href="https://user-images.githubusercontent.com/16829864/29040605-aa0f9f60-7b7d-11e7-9b2c-e740c29ba63f.png"><img src="https://user-images.githubusercontent.com/16829864/29040605-aa0f9f60-7b7d-11e7-9b2c-e740c29ba63f.png"></a>

**PLEASE NOTE**: This is subject to change, and may not reflect the final version of Security Onion on the Elastic Stack.

Since work has begun migrating to the Elastic Stack, Security Onion has maintained a consistent approach to adding new components.  These new components consist of Docker images based on CentOS 7:

### Core Components

**[Logstash](https://github.com/Security-Onion-Solutions/security-onion/wiki/Logstash)** - Parse and format logs.   
**[Elasticsearch](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elasticsearch)** - Ingest and index logs.   
**[Kibana](https://github.com/Security-Onion-Solutions/security-onion/wiki/Kibana)** - Visualize ingested log data.

### Auxilliary Components 
**[Curator](https://github.com/Security-Onion-Solutions/security-onion/wiki/Curator)** - Manage indices through scheduled maintenance.   
**[ElastAlert](https://github.com/Security-Onion-Solutions/security-onion/wiki/ElastAlert)** - Query Elasticsearch and alert on user-defined anomalous behavior or other interesting bits of information.   
**[FreqServer](https://github.com/Security-Onion-Solutions/security-onion/wiki/FreqServer)** -Detect DGAs and find random file names, script names, process names, service names, workstation names, TLS certificate subjects and issuer subjects, etc.    
**[DomainStats](https://github.com/Security-Onion-Solutions/security-onion/wiki/DomainStats)** -  Get additional info about a domain by providing additional context, such as creation time, age, reputation, etc.  

### Detailed Data Flow Diagram
(click for larger version)

<a href="https://user-images.githubusercontent.com/16829864/34129803-738b3b12-e413-11e7-875b-52c857168640.png"><img src="https://user-images.githubusercontent.com/16829864/34129803-738b3b12-e413-11e7-875b-52c857168640.png"></a>

### Deployment Types
#### Distributed
- Recommended deployment type
- Consists of a master server, one or more forward nodes, and one or more storage nodes.

<a href="https://user-images.githubusercontent.com/16829864/37864097-2b7afe3e-2f40-11e8-86f6-fd1e1dcc416d.png"><img src="https://user-images.githubusercontent.com/16829864/37864097-2b7afe3e-2f40-11e8-86f6-fd1e1dcc416d.png"></a>

#### Heavy Distributed
- Recommended only if a standard distributed deployment is not possible.  
- Consists of a master server, and one or more heavy nodes.

<a href="https://user-images.githubusercontent.com/16829864/37864263-a0e57a26-2f42-11e8-93c2-1f8ba5c55f17.png"><img src="https://user-images.githubusercontent.com/16829864/37864263-a0e57a26-2f42-11e8-93c2-1f8ba5c55f17.png"></a>

#### Standalone
- Not recommended for monitoring high-throughput links
- Consists of a single server running master server components, sensor, and Elastic stack components.

<a href="https://user-images.githubusercontent.com/16829864/37864101-2eedcd3a-2f40-11e8-919a-ce2c80628688.png"><img src="https://user-images.githubusercontent.com/16829864/37864101-2eedcd3a-2f40-11e8-919a-ce2c80628688.png"></a>

### Node Types
#### Master
The `master server` runs it's own local copy of Elasticsearch, which manages cross-cluster search configuration for the deployment.  This includes configuration for `heavy nodes` and `storage nodes` (where applicable), but not `forward nodes`, as they do not run Elastic Stack components.  

The Master Server runs the following components (Production Mode w/ Best Practices):

- Elasticsearch
- Logstash
- Kibana
- Curator
- Elastalert
- Redis (Only if configured to output to a storage node)
- OSSEC
- Sguild

#### Forward Node
When using a `forward node`, Elastic Stack components are not installed.  Syslog-NG forwards all logs to Logstash on the master server via an autossh tunnel, where they are stored in Elasticsearch on the master server, or forwarded to storage node's Elasticsearch instance (if the master server has been configured to use a storage node).  From there, the data can be queried through the use of cross-cluster search.

Forward Nodes run the following components (Production Mode w/ Best Practices):
- Bro
- Snort/Suricata
- Netsniff-NG
- OSSEC
- Syslog-NG 

#### Heavy Node
When using a `heavy node`, Security Onion implements distributed deployments using Elasticsearch's [cross cluster search](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-cross-cluster-search.html).  When you run Setup and choose `Heavy Node`, it will create a local Elasticsearch instance and then configure the master server to query that instance (similar to ELSA distributed deployments).  This is done by constructing an autossh tunnel from the heavy node to the master server, configuring reverse port forwarding to allow the master server to connect to the local Elasticsearch instance, and updating _cluster/settings on the master server so that it will query the local Elasticsearch instance.

- Elasticsearch
- Logstash
- Curator
- Bro
- Snort/Suricata
- Netsniff-NG 
- OSSEC
- Syslog-NG (forwards logs locally to Logstash)

#### Storage Node
`Storage nodes` extend the storage and processing capabilities of the master server.  Just like heavy nodes, storage nodes are added to the master's cluster search configuration, so the data that resides on the nodes can be queried from the master.

Storage Nodes run the following components (Production Mode w/ Best Practices):

- Elasticsearch
- Logstash
- Curator
- OSSEC  
