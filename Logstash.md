We are currently working on integrating [Elasticsearch](Elasticsearch), [Logstash](Logstash), and [Kibana](Kibana)!

For more information, please see:  
http://blog.securityonion.net/2017/07/towards-elastic-on-security-onion.html

### Description
From https://www.elastic.co/products/logstash :

>Logstash is an open source, server-side data processing pipeline that ingests data from a multitude of sources simultaneously, transforms it, and then sends it to your favorite “stash".
### Configuration

* Configuration files for Logstash can be found in `/etc/logstash/`.

* Configuration files for custom parsing can be placed in `/etc/logstash/conf.d/`.   
After adding your custom configuration 
file, restart Logstash and check the log(s) for errors:

  `sudo docker restart so-logstash && sudo tail -f /var/log/logstash/logstash.log`

* Other configuration options for Logstash can be found in `/etc/nsm/securityonion.conf`.

* Logstash logs can be found in `/var/log/logstash/`.