### NOT Officially Supported
Upgrading from Elastic Alpha to Elastic Beta is NOT officially supported, but here are the steps you can try.  If you encounter any issues, please perform a fresh installation of Elastic Beta.

### Single Standalone Box

If you're just upgrading a single standalone box, you should just need to update all files and Docker images:
```
sudo soup
sudo so-elastic-configure
```

### Distributed Deployment

#### Master Server
If you're upgrading a distributed deployment, first run the following on the master server:
```
sudo soup
sudo so-elastic-configure
```
#### Sensors
Once the master is updated to Beta, then do the following on each sensor:
- Update all files and Docker images:
```
sudo soup
sudo so-elastic-configure
```
- Edit /etc/elasticsearch/elasticsearch.yml and add the following
(replacing `$DOCKER_INTERFACE` and `$REVERSE_PORT` with their respective
values from `/root/.ssh/securityonion_ssh.conf`):
```
transport.bind_host: 0.0.0.0
transport.publish_host: $DOCKER_INTERFACE
transport.publish_port: $REVERSE_PORT
```
- Restart Elasticsearch:
```
sudo docker restart so-elasticsearch
```