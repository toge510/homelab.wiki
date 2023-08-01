## Config

Prometheus is configured via configuration file.

* [Prometheus configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#configuration)

## TLS

Prometheus supports basic authentication and TLS.

Prometheus

* [HTTPS AND AUTHENTICATION](https://prometheus.io/docs/prometheus/latest/configuration/https/#https-and-authentication)
* [SECURING PROMETHEUS API AND UI ENDPOINTS USING TLS ENCRYPTION](https://prometheus.io/docs/guides/tls-encryption/)
* [TLS endpoint](https://github.com/prometheus/node_exporter#tls-endpoint)

## Docker

* [Monitoring a Linux host with Prometheus, Node Exporter, and Docker Compose](https://grafana.com/docs/grafana-cloud/quickstart/docker-compose-linux/)
* [awesome compose: prometheus-grafana](https://github.com/docker/awesome-compose/tree/master/prometheus-grafana)

## Metrics

* <metric_name>{<label="value">} <metric_value>
* `node_cpu_seconds_total{cpu="0",mode="idle"} 258227`
* https://prometheus.io/docs/practices/naming/#metric-and-label-naming
* https://prometheus.io/docs/concepts/metric_types/