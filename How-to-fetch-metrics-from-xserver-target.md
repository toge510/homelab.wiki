Xserver is a rental server service provided by X-Server, Inc in Japan.  
I used xserver for my blog.

### Run `node_exporter` binary on xserver

* [Starting up some sample targets](https://prometheus.io/docs/prometheus/latest/getting_started/#starting-up-some-sample-targets)

### Edit `.htaccess` file

The `.htaccess` file is a configuration file used by the Apache web server to control various aspects of website behavior on a per-directory basis. It allows you to override certain server configuration settings without directly editing the main server configuration file. 

This means that the traffic to `https://toge510.com/metrics/xserver/node_exporter` will be redirected to `localhost:9100/metrics`.
  
```
RewriteRule ^metrics/xserver/node_exporter$ http://localhost:9100/metrics [P]
```

### Prometheus config file (`prometheus.yml`)

```
  - job_name: "node_xserver"
    metrics_path: /metrics/xserver/node_exporter
    scheme: https
    static_configs:
      - targets: ["toge510.com"]
```

* [Configuration file](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#configuration-file)