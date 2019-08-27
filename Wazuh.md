**Please note! This wiki is no longer maintained. Our documentation has moved to https://securityonion.net/docs/. Please update your bookmarks. You can find the latest version of this page at: https://securityonion.net/docs/Wazuh.**

### Introduction
Wazuh has replaced OSSEC:<br>
https://blog.securityonion.net/2018/10/wazuh-361-elastic-641-and-associated.html

This page is based on the original OSSEC page:<br>
https://github.com/Security-Onion-Solutions/security-onion/wiki/OSSEC

### Description
From http://ossec.github.io/:
> OSSEC watches it all, actively monitoring all aspects of system activity with file integrity monitoring, log monitoring, rootcheck, and process monitoring. 

### Security Onion Usage
Security Onion uses Wazuh as a Host Intrusion Detection System (HIDS).  Wazuh is monitoring and defending Security Onion itself and you can add Wazuh agents to monitor other hosts on your network as well.

Additionally, you may want to:

* [Configure OSSEC to send email notification(s)](https://github.com/Security-Onion-Solutions/security-onion/wiki/Email#how-do-i-configure-ossec-to-send-emails)

* [Send OSSEC logs to an external syslog collector ](https://github.com/Security-Onion-Solutions/security-onion/wiki/ThirdPartyIntegration#how-do-i-send-bro-and-ossec-logs-to-an-external-syslog-collector)

For more information about Wazuh, please see:  
https://documentation.wazuh.com/3.7/

#### Active Response ###
Sometimes, Wazuh may recognize legitimate activity as potentially malicious, and engage in Active Response to block a connection.  This may result in unintended consequences and/or blacklisting of trusted IPs. 
You can whitelist your IP address and change other settings in `/var/ossec/etc/ossec.conf` to prevent 
this from occurring:<br/>

`<global>`<br/>
`<white_list>desired_ip</white_list>`<br/>
`</global>`

#### Tuning Rules
You can add new rules and modify existing rules in /var/ossec/rules/local_rules.xml.

Wazuh alerts of a level of `5` or greater will be populated in the Sguil database, and viewable via Sguil and/or Squert.  If you would like to change the level for which alerts are sent to sguild, you can modify the value for `OSSEC_AGENT_LEVEL` in `/etc/nsm/securityonion.conf` and restart NSM services. 

#### Adding Agents ####

The Wazuh agent is cross platform and you can download agents for Windows/Unix/Linux/FreeBSD from the Wazuh website:<br>
https://documentation.wazuh.com/3.7/installation-guide/packages-list/index.html

Please note!  It is important to ensure that you download the agent that matches the version of your Wazuh server.  For example, if your Wazuh server is version 3.7.2, then you will want to deploy Wazuh agent version 3.7.2.

Once you've installed the Wazuh agent on the host(s) to be monitored, then perform the steps defined here:<br>
http://ossec-docs.readthedocs.org/en/latest/manual/agent/agent-management.html#managing-agents

You may need to run [so-allow](https://github.com/Security-Onion-Solutions/security-onion/wiki/Firewall#so-allow) to allow traffic from the IP address of your Wazuh agent(s).

#### Maximum Number of Agents ####
Security Onion is configured to support a maximum number of `14000` Wazuh agents reporting to a single Wazuh manager.

#### Automated Deployment ####
Wazuh includes `ossec-authd`:<br>
https://documentation.wazuh.com/3.7/user-manual/reference/daemons/ossec-authd.html

### Downloads
You can download Wazuh agents here:<br>
https://documentation.wazuh.com/3.7/installation-guide/packages-list/index.html