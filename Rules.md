### Configuration
Rulesets are chosen during setup and are specified in `/etc/nsm/pulledpork/pulledpork.conf`.   
If you change the the configuration in `pulledpork.conf`, then you will need to run `rule-update` (if in a server/sensor deployment, run `rule-update` on the master first, then the sensor, or wait for it to be replicated).

_*It is generally not recommended to run Snort Subscriber (Talos) rules with Suricata._   
_*Conversely, it is also (generally) not recommended to run ET Pro rules with Snort._   

### Options
Security Onion offers the following choices for rulesets to be used by Snort/Suricata:

* **ET Open**
    * optimized for Suricata
    * **free**   

    For more information, see:   
    https://rules.emergingthreats.net/open/   
* **ET Pro** (Proofpoint)
    * optimized for Suricata
    * rules retrievable as released
    * license fee per sensor 
  
    For more information, see:   
    https://www.proofpoint.com/us/threat-insight/et-pro-ruleset   
* **Snort Community**
    * optimized for Snort
    * community-contributed rules
    * **free**
   
    For more information, see:   
    https://www.snort.org/downloads/#rule-downloads   
    https://www.snort.org/faq/what-are-community-rules

* **Snort Registered**
    * optimized for Snort
    * same rules as Snort Subscriber ruleset, except rules only retrievable after 30 days past release 
    * **free**   

    For more information, see:   
    https://www.snort.org/downloads/#rule-downloads   
    https://snort.org/documents/registered-vs-subscriber

* **Snort Subscriber** (Talos)
    * optimized for Snort
    * rules retrievable as released
    * license fee per sensor   

    For more information, see:   
    https://www.snort.org/downloads/#rule-downloads   
    https://snort.org/documents/registered-vs-subscriber