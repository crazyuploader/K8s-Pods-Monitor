# Kubernetes Pods Monitor

Monitor Kubernetes Pods using [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) + [SigNoz](https://signoz.io/).

## Step 1:

Install [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) with default settings using `helm`

```bash
helm install kube-state-metrics oci://ghcr.io/prometheus-community/charts/kube-state-metrics
```

## Step 2:

Create `ServiceAccount`, `ClusterRole`, `ClusterRoleBinding` and set up RBAC permissions using the Kubernetes manifests files -

```bash
kubectl apply -f k8s/createClusterRoleBinding.yml
kubectl apply -f k8s/createClusterRole.yml
kubectl apply -f k8s/createServiceAccount.yml
```

## Step 3:

Update OTLP endpoint in [otlp-configmap.yml](k8s/otlp-configmap.yml) and create config map for OpenTelemetry Collector -

```bash
kubectl apply -f k8s/createConfigMap.yml
kubectl apply -f k8s/otlp-configmap.yml
```

## Step 4:

Finally, run the OpenTelemetry Collector -

```bash
kubectl apply -f k8s/createDeployment.yml
```

Reference(s):

- [Kubernetes Observer](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/observer/k8sobserver)
- [Kube State Metrics](https://github.com/kubernetes/kube-state-metrics)
