**Please note! This wiki is no longer maintained. Our documentation has moved to https://securityonion.net/docs/. Please update your bookmarks. You can find the latest version of this page at: https://securityonion.net/docs/Elastalert-Fields.**

### Introduction
The following lists field names as they are formatted in Elasticsearch.  Elastalert provides its own template to use for mapping into Elastalert, so we do not current utilize a config file to parse data from Elastalert.

`index:*:elastalert_status`   

alert_info.type   
alert_sent   
alert_time   
endtime   
hist   
matches   
match_body.@timestamp   
match_body.num_hits   
match_body.num_matches   
rule_name   
starttime   
time_taken   