
# Kubernetes Deployment and Monitoring with Prometheus & Grafana

## Project Overview
This project demonstrates deploying a Dockerized web application on Kubernetes and monitoring cluster resources using Prometheus and Grafana.

## Technologies Used
- Kubernetes
- Docker
- Prometheus
- Grafana
- Helm
- YAML
- Linux (Ubuntu)

## Project Structure
```text
kubernetes-project/
├── deployment.yaml
├── service.yaml
└── README.md
```

## Kubernetes Deployment

Deploy the application:

```bash
kubectl apply -f deployment.yaml
```

Expose the application using a Kubernetes NodePort service:

```bash
kubectl apply -f service.yaml
```

Check deployment and pods:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

## Access the Application

Use port forwarding:

```bash
kubectl port-forward service/aira-web-service 8082:80
```

Open `http://localhost:8082` in your browser.

## Monitoring Setup

Prometheus and Grafana were installed using Helm with the kube-prometheus-stack chart.

Access Grafana:

```bash
kubectl port-forward service/monitoring-grafana -n monitoring 3000:80
```

Open `http://localhost:3000`.

## Monitoring Dashboard

A custom Grafana dashboard was created to monitor:

- Kubernetes CPU Usage
- Kubernetes Memory Usage
- Kubernetes Running Pods
- Kubernetes Pending Pods

Prometheus is used as the data source for monitoring Kubernetes metrics.

## Key Learning Outcomes

- Deploying applications using Kubernetes Deployments and Services.
- Managing multiple application replicas.
- Installing monitoring tools using Helm.
- Querying Kubernetes metrics with PromQL.
- Creating Grafana monitoring dashboards.

## Grafana Dashboard Screenshot

![Kubernetes Monitoring Dashboard](Grafana-dashboard.png)
