### Add a Repository

```
helm repo add <repository-name> <repository-url>
```

Example:

```
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
```

### Update Repositories

```
helm repo update
```

### Remove a Repository

```
helm repo remove <repository-name>
```

### List Available Charts

```
helm search repo <keyword>
```

Example:

```
helm search repo nginx
```

### Show Chart Details

```
helm show chart <repository-name>/<chart-name>
```

Example:

```
helm show chart ingress-nginx/ingress-nginx
```

### Seach Chart Versions

```
helm search repo <chart-name>
```

Example:

```
helm search repo kubernetes-dashboard/kubernetes-dashboard
```

### Show Chart Details for a Specific Version

```
helm show chart <repository-name>/<chart-name> --version <version>
```

Example:

```
helm show chart kubernetes-dashboard/kubernetes-dashboard --version 6.0.8
```

### Show values.yaml Content for a Specific Version

```
helm show values <repository-name>/<chart-name> --version <version>
```

Example:

```
helm show values ingress-nginx/ingress-nginx --version 3.36.0
```

## References

* [helm Commands](https://helm.sh/docs/helm/)