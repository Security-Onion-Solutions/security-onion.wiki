We are currently working on integrating [Elasticsearch](Elasticsearch), [Logstash](Logstash), and [Kibana](Kibana)!

For more information, please see:  
http://blog.securityonion.net/2017/07/towards-elastic-on-security-onion.html

### Description
From: https://www.elastic.co/products/elasticsearch

>Elasticsearch is a distributed, RESTful search and analytics engine capable of solving a growing number of use cases. As the heart of the Elastic Stack, it centrally stores your data so you can discover the expected and uncover the unexpected.

### Configuration

* Configuration files for Elasticsearch can be found in `/etc/elasticsearch/`.

* Other configuration options for Elasticsearch can be found in `/etc/nsm/securityonion.conf`.

* By default, if total available memory is 8GB or greater, `ELASTICSEARCH_HEAP` in `/etc/nsm/securityonion.conf` is configured (during setup) to equal 25% of available memory, but no greater than 31GB.

  See https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html#compressed_oops for more details.  

  You may need to adjust the value for `ELASTICSEARCH_HEAP` depending on your system's performance (running `sudo docker restart so-elasticsearch` after).

* Elasticsearch logs can be found in `/var/log/elasticsearch/`.