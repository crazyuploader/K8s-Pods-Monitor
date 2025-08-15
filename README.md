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
kubectl apply -f otelcontribcol/rbac.yaml
```

## Step 3:

Update OTLP endpoint in [configmap.yaml](otelcontribcol/configmap.yaml) and create config map for OpenTelemetry Collector -

```bash
kubectl apply -f otelcontribcol/configmap.yaml
```

## Step 4:

Finally, run the OpenTelemetry Collector -

```bash
kubectl apply -f otelcontribcol/deployment.yaml
```

Reference(s):

- [Kubernetes Cluster Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/k8sclusterreceiver)
- [Kube State Metrics](https://github.com/kubernetes/kube-state-metrics)
