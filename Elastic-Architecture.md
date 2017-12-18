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
