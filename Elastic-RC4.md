### Warning
Our Elastic integration is still considered experimental and so the usual warnings and disclaimers apply:

Experimental Setup is BLEEDING EDGE and TOTALLY UNSUPPORTED!
- If this breaks your system, you get to keep both pieces!
- This is a work in progress and is in constant flux.
- Do NOT run this on a system that you care about!
- Do NOT run this on a system that has data that you care about!
- This should only be run on a TEST box with TEST data!
- Experimental Setup may result in nausea, vomiting, or a burning sensation.

### NOT Officially Supported
Performing an in-place upgrade from previous Alpha/Beta/RC releases to the current Release Candidate is NOT officially supported.  If you're currently running RC3, here are the steps you can try to update to RC4.  If you encounter any issues, please perform a fresh installation of the current Release Candidate.

### Distributed Deployments
If you're updating a distributed deployment, please perform the following steps on the master server before upgrading any nodes.  Any nodes running logstash/elasticsearch will need to perform these steps as well.

### Updating
First, delete logstash templates before updating:
```
curl -XDELETE localhost:9200/_template/logstash*
```

Back up Logstash config:
```
sudo mv /etc/logstash/conf.d /etc/logstash/conf.d.prerc4
```

Next, update to new packages and images:
```
sudo soup
```

Remove all so-crossclustercheck references:
```
sudo rm -f /etc/cron.d/crossclustercheck
sudo rm -f /etc/logrotate.d/crossclustercheck
```

Finally, if you have mapping conflicts in Kibana, then delete old indices (this will delete all logstash data in Elasticsearch):
```
curl -XDELETE localhost:9200/logstash-*
```