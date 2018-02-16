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
Performing an in-place upgrade from previous Alpha/Beta/RC releases to the current Release Candidate is NOT officially supported, but here are the steps you can try.  If you encounter any issues, please perform a fresh installation of the current Release Candidate.

### Single Standalone Box

If you're just upgrading a single standalone box, start with updating to the latest packages:
```
sudo soup
```

Then restart Logstash:
```
sudo docker restart so-logstash
```

### Distributed Deployment

#### Master Server
If you're upgrading a distributed deployment, please perform the following steps on the master server before upgrading any sensors.

First, update all packages:
```
sudo soup
```

Then restart Logstash:
```
sudo docker restart so-logstash
```

#### Sensors running Logstash
Once the master is updated, then perform the following steps on each sensor.

First, update all packages:
```
sudo soup
```

Then restart Logstash:
```
sudo docker restart so-logstash
```

#### Forward-only Sensors (not running Logstash)
Once the master is updated, then perform the following steps on each sensor.

First, update all packages:
```
sudo soup
```