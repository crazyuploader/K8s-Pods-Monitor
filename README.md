# Kubernetes Pods Monitor

Monitor Kubernetes Pods' State & Metrics using [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) + [Kubelet Stats Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/kubeletstatsreceiver) + [Kubernetes Cluster Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/k8sclusterreceiver) + [SigNoz](https://signoz.io/).

So, let's setup our basic OpenTelemetry Collector workflow for monitoring pods metrics -

## Step 1:

Create a `Namespace` to isolate deployments for the demo purposes.

```bash
kubectl apply -f namespace.yaml
```

## Step 2:

Create `ServiceAccount`, `ClusterRole`, `ClusterRoleBinding` and set up RBAC permissions:

```bash
kubectl apply -f otelcontribcol/rbac.yaml
```

## Step 3:

Update OTLP endpoint in [configmap.yaml](otelcontribcol/configmap.yaml) manifest file and create config map for OpenTelemetry Collector -

```bash
kubectl apply -f otelcontribcol/configmap.yaml
```

## Step 4:

Finally, run the OpenTelemetry Collector -

```bash
kubectl apply -f otelcontribcol/deployment.yaml
```

## Step 5:

For populating SigNoz with dummy metrics, run a deployment & error inducing deployment -

```bash
kubectl apply -f nginx/deployment.yaml
kubectl apply -f error-inducing-deployment/deployment.yaml
```

**_Note:_** [kube-state-metrics](https://github.com/kubernetes/kube-state-metrics) as an alternative metrics exporter can be installed with default settings using `helm` -

```bash
helm install kube-state-metrics oci://ghcr.io/prometheus-community/charts/kube-state-metrics
```

### Files used in this README file:

- [namespace.yaml](namespace.yaml)
- [dashboard/monitoring.json](dashboard/monitoring.json)
- [error-inducing-deployment/deployment.yaml](error-inducing-deployment/deployment.yaml)
- [nginx/deployment.yaml](nginx/deployment.yaml)
- [otelcontribcol/configmap.yaml](otelcontribcol/configmap.yaml)
- [otelcontribcol/deployment.yaml](otelcontribcol/deployment.yaml)
- [otelcontribcol/rbac.yaml](otelcontribcol/rbac.yaml)

### Reference(s):

- [Send Metrics to SigNoz Cloud](https://signoz.io/docs/userguide/send-metrics-cloud/)
- [SigNoz Cloud - Ingestion Keys](https://signoz.io/docs/ingestion/signoz-cloud/keys/)
- [OpenTelemetry Collector - Configuration](https://opentelemetry.io/docs/languages/sdk-configuration/otlp-exporter/)
- [Kubelet Stats Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/kubeletstatsreceiver)
- [Kubernetes Cluster Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/k8sclusterreceiver)
- [Kubernetes Observer](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/observer/k8sobserver)
- [Kube State Metrics](https://github.com/kubernetes/kube-state-metrics)
- [NGINX Receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/nginxreceiver)
