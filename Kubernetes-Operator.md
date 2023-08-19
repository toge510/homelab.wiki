## Operator

Operators are software extensions to Kubernetes that make use of [custom resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/) to manage applications and their components. Operators follow Kubernetes principles, notably the [control loop](https://kubernetes.io/docs/concepts/architecture/controller).

The [Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/) combines custom resources and custom controllers. You can use custom controllers to encode domain knowledge for specific applications into an extension of the Kubernetes API.

## Custom resource and Custom controller

A resource is an endpoint in the Kubernetes API that stores a collection of [API objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/#kubernetes-objects) of a certain kind; for example, the built-in pods resource contains a collection of Pod objects.

A custom resource is an extension of the Kubernetes API that is not necessarily available in a default Kubernetes installation. Once a custom resource is installed, users can create and access its objects using [kubectl](https://kubernetes.io/docs/reference/kubectl/), just as they do for built-in resources like Pods.

Custom resources let you store and retrieve structured data. When you combine a custom resource with a custom controller, custom resources provide a true declarative API.

Controllers are infinite loops that watch the actual and the desired states of your cluster. When these two states diverge, controllers start making changes aiming to bring the current state of the cluster closer to the desired one.

Custom controllers can work with any kind of resource, but they are especially effective when combined with custom resources.

* [Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)

## Kubernetes API

The API server exposes an HTTP API that lets end users, different parts of your cluster, and external components communicate with one another. The Kubernetes API lets you query and manipulate the state of API objects in Kubernetes (for example: Pods, Namespaces, ConfigMaps, and Events). Most operations can be performed through the `kubectl` command-line interface, which in turn use the API. However, you can also access the API directly using REST calls.

Resources URI

You can also access collections of resources (for example: listing all Nodes). The following paths are used to retrieve collections and resources:

* Cluster-scoped resources (ex. `GET /apis/GROUP/VERSION/RESOURCETYPE/NAME`)
* Namespace-scoped resources (ex. `GET /apis/GROUP/VERSION/namespaces/NAMESPACE/RESOURCETYPE/NAME`)

API groups make it easier to extend the Kubernetes API. The API group is specified in a REST path and in the apiVersion field of a serialized object.

EXs)

```
😎 $ kubectl -n monitoring get clusterrole -v 7
I0819 15:33:08.597926  806464 loader.go:373] Config loaded from file:  /home/goto/.kube/config
I0819 15:33:08.601729  806464 round_trippers.go:463] GET https://192.168.11.10:6443/apis/rbac.authorization.k8s.io/v1/clusterroles?limit=500
I0819 15:33:08.601737  806464 round_trippers.go:469] Request Headers:
I0819 15:33:08.601741  806464 round_trippers.go:473]     Accept: application/json;as=Table;v=v1;g=meta.k8s.io,application/json;as=Table;v=v1beta1;g=meta.k8s.io,application/json
I0819 15:33:08.601745  806464 round_trippers.go:473]     User-Agent: kubectl/v1.27.2 (linux/amd64) kubernetes/7f6f68f
I0819 15:33:08.615680  806464 round_trippers.go:574] Response Status: 200 OK in 13 milliseconds
```
```
😎 $ kubectl -n monitoring get deploy -v 7
I0819 15:28:53.144198  806386 loader.go:373] Config loaded from file:  /home/goto/.kube/config
I0819 15:28:53.148791  806386 round_trippers.go:463] GET https://192.168.11.10:6443/apis/apps/v1/namespaces/monitoring/deployments?limit=500
I0819 15:28:53.148814  806386 round_trippers.go:469] Request Headers:
I0819 15:28:53.148829  806386 round_trippers.go:473]     Accept: application/json;as=Table;v=v1;g=meta.k8s.io,application/json;as=Table;v=v1beta1;g=meta.k8s.io,application/json
I0819 15:28:53.148851  806386 round_trippers.go:473]     User-Agent: kubectl/v1.27.2 (linux/amd64) kubernetes/7f6f68f
I0819 15:28:53.159762  806386 round_trippers.go:574] Response Status: 200 OK in 10 milliseconds
```

* [The Kubernetes API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)
* [Kubernetes API Concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/)
* [Working with Kubernetes API](https://iximiuz.com/en/series/working-with-kubernetes-api/)

## 





