Alerting with Prometheus is separated into two parts. Alerting rules in Prometheus servers send alerts to an Alertmanager. The [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) then manages those alerts, including silencing, inhibition, aggregation and sending out notifications via methods such as email, on-call notification systems, and chat platforms.

```mermaid
flowchart LR;
  A[Prometheus] -->|Alerts| C[Alertmanager];
  C -->|Notifications| D[Email,Slack,etc.];
```

I'd like to share the steps to setting up alerting and notifications with an example.

## Create [alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/) in Prometheus

Create the alerting rule as shown below in `rules.yml`

```
groups:
- name: example
  rules:
  - alert: light_off
    expr: light_up == 0
    for: 30s
    labels:
      severity: page
    annotations:
      summary: "Instance {{ $labels.instance }} light off"
      description: "{{ $labels.instance }} of job {{ $labels.job }} light has been off for more than 30 seconds."
```

and set rules file in prometheus config file(`prometheus.yaml`).

```
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  - "rules.yml"
```

You can reload a prometheus configuration by sending a HTTP POST request to the /-/reload endpoint (when the --web.enable-lifecycle flag is enabled). 

```
curl -i -XPOST localhost:9090/-/reload
```

Access the web UI(`localhost:9090`) and confirm the alert rules are set.

![image](https://github.com/toge510/homelab/assets/38236031/27c909cd-cf40-4344-b12a-8e5d7917de19)

![image](https://github.com/toge510/homelab/assets/38236031/eb66b6e6-732a-4464-ab26-a1385c49d9c5)


## [Configure Prometheus](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#alertmanager_config) to talk to the Alertmanager

Run Alertmanager and set its configuration in prometheus configuration file.   
An alertmanager_config section specifies Alertmanager instances the Prometheus server sends alerts to.

```
# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - alertmanager:9093
```

Reload a prometheus configuration to reflect the Alertmanager configuration. 
and set `light_up == 0` to make the alert fired as a test.

Web UI(`localhost:9090`)

![image](https://github.com/toge510/homelab/assets/38236031/e55d1754-5a81-4519-8f18-7616caa0ab4b)

Alertmanager(`localhost:9093`)

![image](https://github.com/toge510/homelab/assets/38236031/19c9e0aa-e250-4b7f-ae31-c4117da40e07)


## Setup and [configure](https://prometheus.io/docs/alerting/latest/configuration/) the Alertmanager

Update `alertmanager.yml`.

### Slack alerts

```
global:
  resolve_timeout: 1m
  slack_api_url: '<slack_api_url>'

route:
  receiver: 'slack-notifications'

receivers:
- name: 'slack-notifications'
  slack_configs:
  - channel: '#monitoring'
    send_resolved: true
```

<img width="519" alt="image" src="https://github.com/toge510/homelab/assets/38236031/e23e9904-de5d-45d1-98b5-a98495cd207b">

### Gmail alerts

```
global:
  resolve_timeout: 1m

route:
  receiver: 'gmail-notifications'

receivers:
- name: 'gmail-notifications'
  email_configs:
  - to: <email address>@gmail.com
    from: <email address>@gmail.com
    smarthost: smtp.gmail.com:587
    auth_username: <email address>@gmail.com
    auth_identity: <email address>@gmail.com
    auth_password: <app password>
    send_resolved: true
```

![image](https://github.com/toge510/homelab/assets/38236031/dcedd656-2bf0-4e54-b145-a2fd03c26686)

## _References_

* [Step-by-step guide to setting up Prometheus Alertmanager with Slack, PagerDuty, and Gmail](https://grafana.com/blog/2020/02/25/step-by-step-guide-to-setting-up-prometheus-alertmanager-with-slack-pagerduty-and-gmail/)