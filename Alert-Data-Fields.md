**Please note! We are migrating our documentation to https://securityonion.net/docs/. You can find the latest version of this page at: https://securityonion.net/docs/Alert-Data-Fields.**

### Introduction
Below are the fields derived from IDS alerts (Snort/Suricata), after being processed by Logstash:

`type:snort`   
`/etc/logstash/conf.d/1033_preprocess_snort.conf`

alert   
category   
classification   
source_ip   
source_port  
destination_ip    
destination_port   
gid    
host   
priority   
protocol   
rev   
rule   (_added through augmentation_)   
rule_type   
severity   
sid   
Signature_Info (_added through augmentation_)