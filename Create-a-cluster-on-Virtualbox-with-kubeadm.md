* Building toll: `kubeadm`
* CNI: `Calico`
* CRI: `containerd`

*I used vagrant to prepare VMs on Virtualbox.

### Architecture

| Node | Hostname | IP Address | CPUs | RAM(GB) |
| ------ | ------ | ------ | ------ | ------ | ------ |
|    Master    |   master     |   192.168.11.10     |   4     |   4     |
|   Worker     |   worker      |   192.168.11.11     |   4     |   4     |
|   Worker     |   worker2      |   192.168.11.12     |   2     |   2     |

I followed the below steps.

### [Before you begin](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#before-you-begin)(on master node, worker node)

Disable all swap areas

```
sudo swapoff -a
```

Disable swap in `/etc/fstab`

### [Install container runtime (containerd)](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/#installing-runtime)(on master node, worker node)

Need to install a container runtime into each node in the cluster so that Pods can run there.  
Container runtime is used as CRI(Container Runtime Interface) runtime.

Install `containerd.io` packages with `apt` ([Install methods](https://docs.docker.com/engine/install/ubuntu/#installation-methods))

Default configuration can be generated via the following command ([Customizing containerd](https://github.com/containerd/containerd/blob/main/docs/getting-started.md#customizing-containerd)).

```
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

Edit `/etc/containerd/config.toml` file to set `SystemdCgroup = true` in `[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]`.

```
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
  ...
  [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
    SystemdCgroup = true
```

This configuration enables the systemd cgroup driver when using runc as the container runtime. 

Restart `containerd`

```
sudo systemctl restart containerd.service
```

### Installing kubeadm, kubelet and kubectl(on master node, worker node)

* `kubeadm`: the command to bootstrap the cluster.
* `kubelet`: the component that runs on all of the machines in your cluster and does things like starting pods and containers.
* `kubectl`: the command line util to talk to your cluster.

```
sudo apt-get install -y kubelet=1.27.3-00 kubeadm=1.27.3-00 kubectl=1.27.3-00
```

### Forwarding IPv4 and letting iptables see bridged traffic(on master node, worker node)

Follow [Forwarding IPv4 and letting iptables see bridged traffic](https://kubernetes.io/docs/setup/production-environment/container-runtimes/#forwarding-ipv4-and-letting-iptables-see-bridged-traffic)

### Configure the node ip in the environment configuration file of Kubelet(on master node, worker node)

On master node,

```
echo -n "KUBELET_EXTRA_ARGS=\"--node-ip=192.168.11.10\"" | sudo tee /etc/default/kubelet
```

On worker node, 

```
echo -n "KUBELET_EXTRA_ARGS=\"--node-ip=192.168.11.11\"" | sudo tee /etc/default/kubelet
```

### Initializing your control-plane node (on master node)

Follow [Initializing your control-plane node](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#initializing-your-control-plane-node).

```
sudo kubeadm init --apiserver-advertise-address=192.168.11.10 --pod-network-cidr=10.244.0.0/16
```

```
vagrant@master:~$ kubectl cluster-info
Kubernetes control plane is running at https://192.168.11.10:6443
CoreDNS is running at https://192.168.11.10:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

### Installing a Pod network add-on (on master node)

Follow [Installing a Pod network add-on](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#pod-network)

**Must deploy a Container Network Interface (CNI) based Pod network add-on so that your Pods can communicate with each other. Cluster DNS (CoreDNS) will not start up before a network is installed.**

Follow [Quickstart for Calico on Kubernetes](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart).

Edit `custom-resources.yaml` to change the default IP pool CIDR to match the pod network CIDR (`10.244.0.0/16`).

```
spec:
  # Configures Calico networking.
  calicoNetwork:
    # Note: The ipPools section cannot be modified post-install.
    ipPools:
    - blockSize: 26
      cidr: 10.244.0.0/16
```

### [Joining your nodes](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/#join-nodes) (on worker node)

Run the following command to join worker node.

```
sudo kubeadm join --token <token> <control-plane-host>:<control-plane-port> --discovery-token-ca-cert-hash sha256:<hash>
```

Run `kubectl get nodes` on master node.

```
vagrant@master:~$ kubectl get nodes
NAME     STATUS   ROLES           AGE   VERSION
master   Ready    control-plane   69m   v1.27.3
worker   Ready    <none>          49s   v1.27.3
```

### Trouble shootings

* [know issue about dns](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/#known-issues)
* [Nameserver limits exceeded with more than three DNS servers in /etc/resolv.conf](https://github.com/canonical/microk8s/issues/3786)
* [Kubelet detected non-appropriate network interface](https://github.com/toge510/homelab/issues/1)

### __References__

* [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
* [failed to run Kubelet: validate service connection: CRI v1 runtime API is not implemented for endpoint](https://serverfault.com/questions/1118051/failed-to-run-kubelet-validate-service-connection-cri-v1-runtime-api-is-not-im)
* [Setup Kubernetes Cluster on Ubuntu 22.04/20.04](https://kifarunix.com/setup-kubernetes-cluster-on-ubuntu/)