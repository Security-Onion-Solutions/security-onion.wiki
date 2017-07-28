We're currently working on integrating ElastAlert into Security Onion with our move to the [Elastic](https://github.com/Security-Onion-Solutions/security-onion/wiki/Elastic) stack.

ElastAlert runs as a Docker container within Security Onion, queries ElasticSearch, and provides an alerting mechanism with multiple output types, such as Slack, Email, JIRA, OpsGenie, and many more.

You can learn more about ElastAlert and these output types here:

http://elastalert.readthedocs.io/en/latest/

ElastAlert rules are stored in `/etc/elastalert/rules/`.

Security Onion's default ElastAlert rules are configured with an output type of "Debug", which simply outputs all matches queries to a log file, found at `/var/log/elastalert/elastalert_stderr.log`.

To have ElastAlert send alerts to something like Slack, we can simply change the alert type and details for a rule like so:

    alert:
    - "slack":
        slack_webhook_url: "https://hooks.slack.com/services/YOUR_WEBHOOK_URI"

To have ElastAlert send to email, we could do something like the following:


    alert:
    - "email"
    email:
    - "elastalert@example.com"

