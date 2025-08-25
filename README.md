# Observability with Prometheus and Grafana on Minikube  

![Kubernetes](https://img.shields.io/badge/Kubernetes-326ce5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Minikube](https://img.shields.io/badge/Minikube-FFCB2B?style=for-the-badge&logo=kubernetes&logoColor=black)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

---

````markdown
In this project, I explored how to set up Prometheus and Grafana on a Kubernetes cluster running on Minikube.
This helped me understand observability in Kubernetes—how to monitor workloads, collect metrics, and visualize them with dashboards.
Below, I’ll walk through everything step by step, just like I practiced.
````
---

## Step 1: Starting Minikube

The journey begins by creating a Kubernetes cluster locally using Minikube:

```bash
minikube start
````

Once the cluster is up, I checked all running pods across namespaces:

```bash
kubectl get po -A
```

This showed me the **default Kubernetes components** like:

* API Server
* Controller Manager
* CoreDNS
* Scheduler

These are the essential building blocks of Kubernetes.

---

## Step 2: Adding the Prometheus Helm Repository

To install Prometheus, we use **Helm** (a package manager for Kubernetes).
First, I added the Prometheus Helm repository:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
```

⚠️ Note: Helm must be installed on your system before running this.

Next, I updated the repo to make sure I had the latest charts:

```bash
helm repo update
```
<img width="2934" height="334" alt="image" src="https://github.com/user-attachments/assets/a4a73258-1b6c-47de-8030-9487be262ad5" />

---
## Step 3: Installing Prometheus

With Helm ready, I installed Prometheus along with its required configurations:

```bash
helm install prometheus prometheus-community/prometheus
```

Here’s an important learning:

* If we don’t update the repo, Helm might install an **older version** of Prometheus.
* The configs and details printed during installation are very important, so I made sure to keep a note of them.

Now Prometheus was successfully installed.

---

## Step 4: Checking Prometheus Pods

To verify, I listed all the pods:

```bash
kubectl get pods
```

<img width="2934" height="324" alt="image" src="https://github.com/user-attachments/assets/0318a320-301f-42ee-a44d-427b8448bc39" />


This showed all the Prometheus components, including the **Prometheus Server**, which is the main service we’ll interact with.

---

## Step 5: Kube-State Metrics

By default, Kubernetes exposes some metrics via the API server. However, these are limited (mainly about the cluster components themselves).

If we want more details—like deployments, services, replica counts, and pod states—we need **Kube-State Metrics**.

Luckily, when we install Prometheus via Helm, **kube-state-metrics comes pre-installed**. This allows us to monitor the entire cluster more deeply than just using the API server.

---

## Step 6: Exposing Prometheus Server

Next, I checked all services:

```bash
kubectl get svc
```

<img width="2934" height="416" alt="image" src="https://github.com/user-attachments/assets/d2f35d15-1f13-4964-a192-28d3bcc856c9" />


Prometheus server runs as a **ClusterIP service** by default, which means it’s only accessible inside the cluster.

To access it externally, I converted it to a **NodePort service**:

```bash
kubectl expose service prometheus-server \
  --type=NodePort \
  --target-port=9000 \
  --name=prometheus-server-ext
```

This created a new entry for the exposed Prometheus service.

<img width="2934" height="604" alt="image" src="https://github.com/user-attachments/assets/bc10e6a7-c7ba-425e-8d5c-7e439efa5611" />

---

## Step 7: Accessing Prometheus Dashboard

Since Minikube is running inside Docker, I also had to do **port-forwarding**:

```bash
kubectl port-forward svc/prometheus-server-ext 9090:80
```

Now I could open the Prometheus dashboard in my browser at:

👉 [http://localhost:9090](http://localhost:9090)


<img width="2934" height="886" alt="image" src="https://github.com/user-attachments/assets/6d24d27a-1719-41bf-956b-4ade2099cad3" />

From here, I explored Prometheus queries and metrics directly.

---

## Step 8: Adding Grafana

Prometheus is great for scraping metrics, but for **visualization**, Grafana is the perfect tool.

First, I added the Grafana Helm repository:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

Then, I installed Grafana:

```bash
helm install grafana grafana/grafana
```
<img width="2934" height="324" alt="image" src="https://github.com/user-attachments/assets/8811f387-1a44-4b7b-b58f-f81fe6a0e385" />


During installation, Helm prints important details, including the **admin password**.
I retrieved it using:

```bash
kubectl get secret --namespace default grafana \
  -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

By default, the username is `admin` and the password is the one we decode above.

---

## Step 9: Exposing Grafana

Like Prometheus, Grafana also runs as a ClusterIP service.
<img width="2934" height="144" alt="image" src="https://github.com/user-attachments/assets/ff6641f4-f891-46f1-ab69-5d083f04e9a7" />

<img width="2934" height="144" alt="image" src="https://github.com/user-attachments/assets/82ebdfc6-e71a-45ca-8167-68d4f1e4501a" />

I exposed it and then port-forwarded:

```bash
kubectl port-forward svc/grafana-ext 9080:80
```

Now Grafana’s UI was available at:

👉 [http://localhost:9080](http://localhost:9080)

<img width="2934" height="1734" alt="image" src="https://github.com/user-attachments/assets/31e31af3-7685-4c2e-a434-ba30c2a8195e" />

I logged in with the `admin` username and the decoded password.

<img width="2934" height="1734" alt="image" src="https://github.com/user-attachments/assets/925b2d71-da99-4520-b1f0-6dc396f5e72d" />

---

## Step 10: Connecting Grafana to Prometheus

Grafana needs a **data source** to visualize metrics. I connected it to Prometheus:

1. Go to **Datasources → Add new datasource**
2. Select **Prometheus**
3. Enter the URL as:

```
http://prometheus-server
```
<img width="2934" height="1502" alt="image" src="https://github.com/user-attachments/assets/b93e06aa-3dd8-437d-9c2b-ef43473f5f2c" />

Since both services run in Kubernetes, Grafana can reach Prometheus using its service name (via DNS).
Port 80 is automatically used.

After hitting **Save & Test**, Grafana successfully connected to Prometheus.

<img width="2934" height="200" alt="image" src="https://github.com/user-attachments/assets/0eb1ec83-3ebc-442d-9ff7-a36026089c9f" />

---

## Step 11: Importing Dashboards

Grafana allows us to import pre-built dashboards using IDs.

I went to **Dashboards → Import**, entered the ID:

```
3662
```
<img width="2934" height="1172" alt="image" src="https://github.com/user-attachments/assets/6b9b28b5-52b7-49e0-80a5-7cb888e86e1b" />


Then selected Prometheus as the data source and hit **Import**.

A beautiful dashboard appeared, showing live metrics from my Minikube cluster.

<img width="2934" height="1602" alt="image" src="https://github.com/user-attachments/assets/3d03d24b-8cfb-4b0d-96a4-97314f87f542" />

Instead of writing queries manually in PromQL, I used this predefined template.

<img width="2934" height="1556" alt="image" src="https://github.com/user-attachments/assets/e01a570c-500e-4762-bfc6-298356db0b59" />

---

## ✅ Key Learnings

* Learned how to install **Prometheus** and **Grafana** on Minikube using Helm.
* Understood the importance of **kube-state-metrics** for detailed cluster monitoring.
* Practiced exposing services using **NodePort** and accessing them via **port-forwarding**.
* Configured **Grafana** to use Prometheus as its datasource.
* Explored ready-made Grafana dashboards (like ID `3662`) to visualize Kubernetes metrics.

This project gave me hands-on experience with **observability in Kubernetes**—seeing how metrics flow from the cluster → Prometheus → Grafana.

