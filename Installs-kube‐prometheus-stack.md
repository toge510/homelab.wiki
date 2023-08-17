## Install helm chart

```
helm install prometheus prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace
```

## Issue: some targets are down

### Root cause

You would find that the following targets are down on the Prometheus UI. Error messages are `Get "http://<node ip address>:<port>/metrics": dial tcp <node ip address>:<port>: connect: connection refused`.

* serviceMonitor/default/prometheus-kube-prometheus-kube-controller-manager/0 (0/1 up)
* serviceMonitor/default/prometheus-kube-prometheus-kube-etcd/0 (0/1 up)
* serviceMonitor/default/prometheus-kube-prometheus-kube-proxy/0 (0/2 up)
* serviceMonitor/default/prometheus-kube-prometheus-kube-scheduler/0 (0/1 up)

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/4e657329-9fec-4461-8f58-1d670355f64f" width=460>
</div>

The root cause of this issue is that **the binding addresses of some components are `localhost` addresses**, so `http://<node ip address>:<port>/metrics` couldn't be pulled by Prometheus.

For example, for `kube-controller-manager` component, you can check `bind-address` is `127.0.0.1`(localhost) in the manifest file(`/etc/kubernetes/manifests/kube-controller-manager.yaml`) as shown below.

```
spec:
  containers:
  - command:
    - kube-controller-manager
    - --allocate-node-cidrs=true
    - --authentication-kubeconfig=/etc/kubernetes/controller-manager.conf
    - --authorization-kubeconfig=/etc/kubernetes/controller-manager.conf
    - --bind-address=127.0.0.1
```

You also check it with `lsof` command in the master node. `localhost:10257` is listing.

```
vagrant@master:~$ sudo lsof -i:10257
COMMAND       PID USER   FD   TYPE    DEVICE SIZE/OFF NODE NAME
kube-cont 4098998 root    3u  IPv4 172521372      0t0  TCP localhost:10257 (LISTEN)
```

### Trouble shooting

We need to expose these components on their `0.0.0.0` address instead of `localhost`.  
While logged into the kubeadm master node, run the following modifications.

**kube-controller-manager**

```
sudo sed -i 's/--bind-address=127.0.0.1/--bind-address=0.0.0.0/' /etc/kubernetes/manifests/kube-controller-manager.yaml
```

**kube-scheduler**

```
sudo sed -i 's/--bind-address=127.0.0.1/--bind-address=0.0.0.0/' /etc/kubernetes/manifests/kube-scheduler.yaml
```

**kube-proxy**

Update `configmaps` of `kube-proxy` from `metricsBindAddress: ""` to `metricsBindAddress: 0.0.0.0:10249`

```
kubectl -n kube-system edit configmaps kube-proxy
```

Restart `daemonset/kube-proxy`

```
kubectl -n kube-system rollout restart daemonset/kube-proxy
```

**kube-etcd**

Append listen metrics URL for etcd.

```
master_ip=192.168.11.10
sudo sed -i "s#--listen-metrics-urls=.*#--listen-metrics-urls=http://127.0.0.1:2381,http://$master_ip:2381#" /etc/kubernetes/manifests/etcd.yaml
```

### Verification

You can verify the following targets are up on Prometheus UI.

<div align="center">
<img src="https://github.com/toge510/homelab/assets/38236031/ea7b56f3-f7c0-42f1-8b04-c2236db09fa4" width=640>
</div>

Each component is listening on ip address other than localhost.

```
vagrant@master:~$ sudo lsof -i:10257,10259,10249,2381 | grep -i listen
kube-prox 4120716 root    9u  IPv6 172613403      0t0  TCP *:10249 (LISTEN)
kube-cont 4124522 root    3u  IPv6 172631470      0t0  TCP *:10257 (LISTEN)
kube-sche 4124717 root    3u  IPv6 172630731      0t0  TCP *:10259 (LISTEN)
etcd      4125167 root   14u  IPv4 172634245      0t0  TCP localhost:2381 (LISTEN)
etcd      4125167 root   15u  IPv4 172634246      0t0  TCP master:2381 (LISTEN)
```

## _References_

* [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack)
* [Prometheus: installing kube-prometheus-stack on a kubeadm cluster](https://fabianlee.org/2022/07/08/prometheus-installing-kube-prometheus-stack-on-a-kubeadm-cluster/)
* [Kind — fix missing Prometheus Operator targets](https://medium.com/@charled.breteche/kind-fix-missing-prometheus-operator-targets-1a1ff5d8c8ad)