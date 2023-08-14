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
and set `light_up == 0` to generate the alert as a test.

Web UI(`localhost:9090`)

![image](https://github.com/toge510/homelab/assets/38236031/e55d1754-5a81-4519-8f18-7616caa0ab4b)

Alertmanager(`localhost:9093`)

![image](https://github.com/toge510/homelab/assets/38236031/19c9e0aa-e250-4b7f-ae31-c4117da40e07)


## Setup and [configure](https://prometheus.io/docs/alerting/latest/configuration/) the Alertmanager