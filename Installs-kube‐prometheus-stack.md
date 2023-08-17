## Install helm chart

```
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace
```

## Trouble shooting: some targets are down

You would find that the following targets are down on the Prometheus UI.

* serviceMonitor/default/prometheus-kube-prometheus-kube-controller-manager/0 (0/1 up)
* serviceMonitor/default/prometheus-kube-prometheus-kube-etcd/0 (0/1 up)
* serviceMonitor/default/prometheus-kube-prometheus-kube-proxy/0 (0/2 up)
* serviceMonitor/default/prometheus-kube-prometheus-kube-scheduler/0 (0/1 up)

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/4e657329-9fec-4461-8f58-1d670355f64f" width=460>
</div>

* https://fabianlee.org/2022/07/08/prometheus-installing-kube-prometheus-stack-on-a-kubeadm-cluster/
* https://github.com/prometheus-community/helm-charts/issues/204#issuecomment-788065305
* https://stackoverflow.com/questions/65901186/kube-prometheus-stack-issue-scraping-metrics/66276144#66276144
* https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/
* https://prometheus-operator.dev/docs/kube/kube-prometheus-on-kubeadm/
* https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/

## _References_

* [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
* [Kind — fix missing Prometheus Operator targets](https://medium.com/@charled.breteche/kind-fix-missing-prometheus-operator-targets-1a1ff5d8c8ad)