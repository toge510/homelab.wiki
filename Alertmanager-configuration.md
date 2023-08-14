The [Alertmanager](https://github.com/prometheus/alertmanager) handles alerts sent by client applications such as the Prometheus server. It takes care of deduplicating, grouping, and routing them to the correct receiver integration such as email, PagerDuty, or OpsGenie. It also takes care of silencing and inhibition of alerts.

Alertmanager configuration

```
route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 2m
  repeat_interval: 1h
  receiver: 'web.hook'
receivers:
  - name: 'web.hook'
    webhook_configs:
      - url: 'http://127.0.0.1:5001/'
```

----------------------

`global` section: 

* `resolve_timeout`

`route` section

* `group_by`: aggregate by all possible labels
* `group_wait` : wait at least 'group_wait' to send the initial notification when a new group of alerts is created by an incoming alert.
* `group_interval`: When the first notification was sent, wait 'group_interval' to send a batch of new alerts that started firing for that group.
* `repeat_interval`: If an alert has successfully been sent, wait 'repeat_interval' to resend them.
* `receiver`

`receivers` section

----------------------

_references_

* [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
* [Alertmanager configuration](https://prometheus.io/docs/alerting/latest/configuration/)
* [examples/simple.yml](https://github.com/prometheus/alertmanager/blob/main/doc/examples/simple.yml)
* [NOTIFICATION TEMPLATE EXAMPLES](https://prometheus.io/docs/alerting/latest/notification_examples/)