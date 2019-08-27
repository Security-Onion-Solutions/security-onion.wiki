**Please note! This wiki is no longer maintained. Our documentation has moved to https://securityonion.net/docs/. Please update your bookmarks. You can find the latest version of this page at: https://securityonion.net/docs/CapMe.**

### Description
CapME is a web interface that allows you to:
* view a pcap transcript rendered with tcpflow
* view a pcap transcript rendered with [Bro](Bro) (especially helpful for dealing with gzip encoding)
* download a pcap

### Accessing
You can pivot to CapME from a NIDS alert in [Squert](Squert) or from any log in [Kibana](Kibana) that has timestamp, source IP, source port, destination IP, and destination port.

### Logging In
When prompted for username/password, simply enter your normal Sguil/Squert/Kibana username/password.  