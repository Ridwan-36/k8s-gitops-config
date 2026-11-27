# Platform Monitoring

## Components
- Prometheus: 15-second scrape and alert evaluation.
- Alertmanager: groups and routes platform alerts.
- Grafana: provisioned Prometheus datasource and platform dashboard.
- Node Exporter: worker-node metrics.

## Scrape discovery
Kubernetes services must use:
- `prometheus.io/scrape: "true"`
- Optional `prometheus.io/path: "/metrics"`

Node Exporter service must use label `app: node-exporter`.

## Alerts
- Prometheus target unavailable.
- Container restart count above 3 for 5 minutes.
- Node Exporter unavailable.

## Slack
The default Alertmanager receiver is intentionally unconfigured.
Add a secured Slack webhook through a Kubernetes Secret and configure
the receiver before enabling Slack notifications. Never commit webhook URLs.

## Deployment
These are configuration files only. Install and deploy the monitoring
components after the EKS cluster and monitoring namespace are approved.
