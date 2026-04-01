# Prometheus & Grafana Monitoring in Kubernetes - Complete Guide

## 📊 Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                   KUBERNETES CLUSTER                         │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Pod-1      │  │   Pod-2      │  │   Pod-3      │      │
│  │ (Running)    │  │ (CrashLoop)  │  │ (OOMKilled)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│         ▲                  ▲                  ▲              │
│         │                  │                  │              │
│  ┌──────────────────────────────────────────────────┐       │
│  │   KUBELET (Node Agent) - Exposes Metrics        │       │
│  │   - Pod CPU/Memory                              │       │
│  │   - Node health                                 │       │
│  │   - Container status                            │       │
│  └──────────────────────────────────────────────────┘       │
│         ▲                                                    │
│         │                                                    │
│  ┌──────────────────────────────────────────────────┐       │
│  │   PROMETHEUS POD (In Cluster Namespace)          │       │
│  │   - Scrapes metrics every 15-30 seconds         │       │
│  │   - Stores time-series data                      │       │
│  │   - Evaluates alert rules                        │       │
│  └──────────────────────────────────────────────────┘       │
│         ▲                                                    │
│         │ Sends Alerts                                      │
│         ▼                                                    │
│  ┌──────────────────────────────────────────────────┐       │
│  │   GRAFANA POD (In Cluster Namespace)             │       │
│  │   - Queries Prometheus                          │       │
│  │   - Visualizes dashboards                        │       │
│  │   - Shows historical trends                      │       │
│  └──────────────────────────────────────────────────┘       │
│         ▲                                                    │
│         │ HTTP/Browser                                      │
│         ▼                                                    │
│    [Admin Dashboard] - Port 3000                            │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## ❓ Do Agents Need to Be Installed?

### ✅ **YES - But They Already Exist!**

**Kubelet** is the built-in agent that runs on **every Node** in Kubernetes:
- It exposes metrics on port **10250** (secure) or **10255** (insecure)
- It doesn't need separate installation - it comes with K8s
- Prometheus **scrapes** these metrics periodically

**No separate agent installation needed because:**
1. Kubelet is the Kubernetes node agent
2. It automatically exposes metrics
3. Prometheus just reads them (pull model)
4. Both Prometheus & Grafana run as pods inside the cluster

---

## 🔄 How Monitoring Works - The Flow

### **1. PULL Model (Prometheus)**
```
Prometheus Pod → (Every 15s) → Scrapes Kubelet → Gets Metrics
                            → Query K8s API Server → Pod info
                            → Scrapes Pod Exporters → App metrics
```

### **2. PUSH Model (Optional - AlertManager)**
```
Prometheus (Alert Triggered) → AlertManager → Email/Slack/etc
```

---

## 📈 Real-World Examples

### **Example 1: Pod Keeps Crashing (CrashLoopBackOff)**

#### Scenario:
A deployment has 3 replicas, but pods keep restarting every 10 seconds.

#### What Prometheus Captures:
```
Pod Restart Count Metric (every 15 seconds):
├─ pod_restarts{pod="app-1", namespace="default"} = 0
├─ pod_restarts{pod="app-1", namespace="default"} = 1
├─ pod_restarts{pod="app-1", namespace="default"} = 3
├─ pod_restarts{pod="app-1", namespace="default"} = 5  ← Alert Triggered!
```

#### Prometheus Alert Rule:
```yaml
groups:
  - name: pod_health
    rules:
    - alert: PodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[5m]) > 0.5
      for: 2m
      annotations:
        summary: "Pod {{ $labels.pod }} is crashing repeatedly"
```

#### What You See in Grafana Dashboard:
```
┌─────────────────────────────────────────┐
│ Pod Restart Rate (Crashes/min)          │
├─────────────────────────────────────────┤
│         ┃                                │
│      ┃  ┃  ┃  ┃                         │
│   ┃  ┃  ┃  ┃  ┃  ┃  ┃               │
│ ┃ ┃  ┃  ┃  ┃  ┃  ┃  ┃  ┃             │
│─┃─┃──┃──┃──┃──┃──┃──┃──┃─░░░░░░░░░ │
│   5 min        10 min      NOW         │
│                          (Alert 🔴)    │
└─────────────────────────────────────────┘
```

#### Root Cause Investigation:
**What Prometheus/Grafana helps identify:**
1. **Pod logs** - App crashed due to `OutOfMemory` error
2. **Memory spike** - Memory usage before restart:
   ```
   container_memory_usage_bytes{pod="app-1"} = 512MB (limit)
   ↓ (memory leak in app)
   container_memory_usage_bytes{pod="app-1"} = 512MB + 1MB = 513MB
   ↓ (exceeded limit)
   → Kubelet kills pod → Pod restarts
   ```
3. **Timeline analysis** - Restarts happen every 10 min = memory leak pattern

**Solution:** Increase memory request/limit or fix memory leak in app code.

---

### **Example 2: Pod Fails to Start - Pending State**

#### Scenario:
You deploy a pod with resource requests that exceed available node capacity.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: memory-hog
spec:
  containers:
  - name: app
    image: myapp:latest
    resources:
      requests:
        memory: "256Gi"  # Request 256GB (way too much!)
      limits:
        memory: "512Gi"
```

#### What Prometheus Captures:
```
kube_pod_status_phase{pod="memory-hog", phase="Pending"} = 1
kube_node_labels{node="worker-1", label_cpu="4", label_memory="8GB"} = 1
pod_scheduling_failures{pod="memory-hog", reason="Insufficient Memory"} = 1
```

#### Grafana Shows:
```
┌──────────────────────────────────────────┐
│ Pod Scheduling Failures (Last 1 Hour)    │
├──────────────────────────────────────────┤
│ Pod: memory-hog                          │
│ Status: 🔴 PENDING (stuck for 5 min)   │
│ Reason: Insufficient Memory              │
│ Requested: 256Gi                         │
│ Available on all nodes: 8Gi              │
└──────────────────────────────────────────┘
```

#### Investigation Path:
```
Grafana Alert
  ↓
Click pod history
  ↓
View events tab: "Insufficient Memory"
  ↓
Check node capacity: 8GB available
  ↓
Pod Request: 256GB
  ↓
Root Cause: Memory request unrealistic
```

**Solution:** Fix resource requests to realistic values.

---

### **Example 3: Pod Goes Down Multiple Times - Pattern Recognition**

#### Scenario:
Every Monday at 2 AM, a batch processing pod crashes. Human operator initially confused.

#### What Prometheus Captures (Time-Series Data):
```
Pod Uptime: ↑↑↑↑↑↑↓ ↑↑↑↑↑↑↓ ↑↑↑↑↑↑↓
Timeline:   Sun  Mon    Tue Mon  Tue Mon  Tue
            --------    --------    --------
Time:       2AM   2AM   2AM  2AM  2AM
```

#### Prometheus Query to Find Pattern:
```promql
# Rate of pod crashes per hour
rate(kube_pod_container_status_last_terminated_reason{reason="Error"}[1h])

# Combine with day of week to find patterns
rate(kube_pod_container_status_restarts_total[1h])
```

#### Grafana Dashboard Reveals:
```
┌─────────────────────────────────────────┐
│ Pod Crash Pattern (Last 30 Days)        │
├─────────────────────────────────────────┤
│ Mon 2AM: ▓▓▓▓▓ (5 crashes)              │
│ Tue:     (running fine)                 │
│ Wed:     (running fine)                 │
│ Thu:     (running fine)                 │
│ Fri:     (running fine)                 │
│ Sat:     (running fine)                 │
│ Sun:     (running fine)                 │
│ Mon 2AM: ▓▓▓▓▓ (5 crashes again!)      │ ← Pattern!
└─────────────────────────────────────────┘
```

#### Root Cause:
- **Cron job runs Mondays 2 AM** → High CPU/Memory load
- Pod's resource limits insufficient
- Other scheduled task also runs at 2 AM → Resource contention
- Multiple pods compete → One crashes, others evicted

**Solution:** 
- Stagger cron jobs (2 AM and 3 AM)
- Increase pod resource limits
- Add node autoscaling for batch load

---

## 🔗 How Agents Pass Information - Technical Flow

### **Step 1: Kubelet Exposes Metrics**

The Kubelet (node agent) runs HTTP endpoint:
```bash
# On every Node, port 10250 (HTTPS)
https://worker-node-1:10250/metrics
```

Example metrics Kubelet provides:
```prometheus
# Pod CPU usage
kubelet_pod_resource_request_cpu_cores{pod="nginx"} 0.5
container_last_seen_cpu_usage_cores{pod="nginx", container="nginx"} 0.2

# Pod Memory usage
kubelet_pod_resource_request_memory_bytes{pod="nginx"} 268435456
container_memory_working_set_bytes{pod="nginx"} 104857600

# Pod status
kube_pod_status_phase{pod="nginx", phase="Running"} 1
kube_pod_container_status_ready{pod="nginx"} 1

# Network I/O
container_network_receive_bytes_total{pod="nginx"} 1024000
container_network_transmit_bytes_total{pod="nginx"} 512000

# Restart count
kube_pod_container_status_restarts_total{pod="nginx"} 0
```

---

### **Step 2: Prometheus Configuration - Scrape Targets**

```yaml
# prometheus-config.yaml (ConfigMap in K8s)
global:
  scrape_interval: 15s  # Scrape every 15 seconds
  evaluation_interval: 15s

scrape_configs:
  # 1. Scrape Kubelet metrics from all nodes
  - job_name: 'kubelet'
    scheme: https
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    kubernetes_sd_configs:
      - role: node
    relabel_configs:
      - action: labelmap
        regex: __meta_kubernetes_node_label_(.+)

  # 2. Scrape Kubernetes API Server
  - job_name: 'kubernetes-apiservers'
    scheme: https
    tls_config:
      ca_file: /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    bearer_token_file: /var/run/secrets/kubernetes.io/serviceaccount/token
    kubernetes_sd_configs:
      - role: endpoints
    relabel_configs:
      - source_labels: [__meta_kubernetes_namespace, __meta_kubernetes_service_name, __meta_kubernetes_endpoint_port_name]
        action: keep
        regex: default;kubernetes;https

  # 3. Scrape Pod metrics from applications
  - job_name: 'kubernetes-pods'
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        action: keep
        regex: 'true'
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        action: replace
        target_label: __metrics_path__
        regex: (.+)
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        action: replace
        regex: ([^:]+)(?::\d+)?;(\d+)
        replacement: $1:$2
        target_label: __address__
```

---

### **Step 3: Information Flow - Detailed Communication**

```
┌─────────────────────────────────────────────────────────┐
│ EVERY 15 SECONDS - PROMETHEUS SCRAPE CYCLE             │
├─────────────────────────────────────────────────────────┤

1️⃣ Time: 00:00:00
   Prometheus Pod (in monitoring namespace)
   ↓
   Reads config: "Scrape all nodes"
   ↓
2️⃣ Prometheus queries Kubernetes API:
   "Get all nodes" 
   Response: [worker-1, worker-2, worker-3]
   ↓
3️⃣ For each node, Prometheus makes HTTPS request:
   GET https://worker-1:10250/metrics
   [Using ServiceAccount token for authentication]
   ↓
4️⃣ Kubelet on worker-1 responds:
   ```
   kubelet_pod_resource_request_cpu_cores{pod="nginx"} 0.5
   container_memory_working_set_bytes{pod="nginx"} 104MB
   kube_pod_status_phase{pod="nginx", phase="Running"} 1
   kube_pod_container_status_restarts_total{pod="nginx"} 0
   kubelet_runtime_crio_operations_errors_total 0
   node_cpu_seconds_total{cpu="0", mode="idle"} 1234567
   ```
   ↓
5️⃣ Prometheus stores in local database:
   ├─ timestamp: 1711900800
   ├─ metric_name: kubelet_pod_resource_request_cpu_cores
   ├─ labels: {pod="nginx", node="worker-1"}
   ├─ value: 0.5
   └─ (keeps last 2 weeks of data by default)
   ↓
6️⃣ Prometheus evaluates alert rules:
   IF (pod_restart_rate > threshold) THEN trigger alert
   ↓
7️⃣ If alert triggered: Send to AlertManager
   ↓
8️⃣ AlertManager sends notification:
   Email → ops-team@company.com
   Slack → #alerts channel
   
Time: 00:00:15
9️⃣ Next scrape cycle begins... (repeat)
```

---

### **Step 4: Grafana Queries Prometheus**

User opens Grafana dashboard at `http://grafana-service:3000`

```promql
# Grafana Dashboard Panel - CPU Usage
Query: sum by (pod) (rate(container_cpu_usage_seconds_total[5m]))
Result: 
  nginx → 0.23 CPU cores
  postgres → 1.5 CPU cores
  redis → 0.08 CPU cores

# Grafana Dashboard Panel - Memory Usage Trend
Query: container_memory_working_set_bytes{pod="nginx"}[30m]
Result: Time series showing memory growth over 30 minutes

# Grafana Dashboard - Pod Crash Count
Query: rate(kube_pod_container_status_restarts_total[1h])
Result: Shows crash rate per hour
```

---

## 📊 Real-World Monitoring Scenario - Complete Example

### **Scenario: E-commerce Order Processing Service Down**

#### Timeline:
```
09:00 AM - Everything working normally
          Grafana shows: Orders/sec = 100

09:15 AM - Spike in traffic (holiday sale)
          Orders/sec = 500
          Orders processing time increases

09:20 AM - First pod crashes
          Prometheus Alert: PodCrashing
          → Email sent to ops team

09:25 AM - Second pod crashes
          Prometheus Alert: MultiplePodsDown
          → Slack notification + PagerDuty alert

09:30 AM - DevOps opens Grafana dashboard
          Investigates...
```

#### Grafana Investigation Panels:

**Panel 1: Pod Status**
```
Pod-1: 🔴 Restarting (crashed 3 times)
Pod-2: 🔴 Restarting (crashed 2 times)
Pod-3: 🟢 Running (healthy)
```

**Panel 2: Memory Usage**
```
Pod-1: 512MB limit || ████████ 490MB (95% used)
Pod-2: 512MB limit || ████████ 505MB (OOM killed) ← Problem!
Pod-3: 512MB limit || ███      325MB (64% used)
```

**Panel 3: Request Latency**
```
Time    | Avg Latency | Pod Count
────────┼─────────────┼──────────
09:00   | 50ms        | 3 running
09:10   | 52ms        | 3 running
09:15   | 180ms       | 3 running (spike!)
09:20   | 450ms       | 2 running (1 crashed)
09:25   | 900ms       | 1 running (2 crashed)
09:30   | 2500ms      | 1 running (pod-3 overloaded)
```

**Panel 4: Error Rate**
```
09:15: 0.1%  ✓ normal
09:20: 2%    ✓ acceptable
09:25: 15%   🟠 warning
09:30: 45%   🔴 critical (timeouts, backend errors)
```

#### Root Cause Analysis:
1. Order processing query became slow (database index missing)
2. Spike in traffic exposed slow query
3. Requests piled up in Pod's memory
4. Memory limit exceeded → Pod killed
5. Load shifted to other pods → cascading failure

---

## 🛠️ Installation & Deployment

### **Quick Deploy Prometheus + Grafana**

```bash
# 1. Add Prometheus Helm repo
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# 2. Create namespace
kubectl create namespace monitoring

# 3. Install Prometheus Stack (includes Prometheus, Grafana, AlertManager)
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.prometheusSpec.retention=30d \
  --set grafana.adminPassword=admin123

# 4. Verify installation
kubectl get pods -n monitoring

# 5. Access Grafana
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
# Then open: http://localhost:3000 (user: admin, pass: admin123)

# 6. Access Prometheus
kubectl port-forward -n monitoring svc/prometheus-kube-prometheus-prometheus 9090:9090
# Then open: http://localhost:9090
```

---

## 📋 Key Metrics to Monitor

| Metric | What It Shows | Alert Threshold |
|--------|---------------|-----------------|
| `pod_restart_count` | Pod crashes | > 5 restarts/hour |
| `container_memory_usage` | Memory leak | > 90% of limit |
| `container_cpu_usage` | CPU bottleneck | > 80% utilization |
| `pod_scheduling_failures` | Cannot schedule | > 0 failures |
| `kube_pod_status_phase` | Pod status | phase != Running |
| `request_duration_seconds` | API latency | > 1 second |
| `error_rate` | Failed requests | > 1% |

---

## ✅ Summary

| Question | Answer |
|----------|--------|
| **Do agents need installing?** | NO - Kubelet is built-in. Prometheus/Grafana run as pods. |
| **How does monitoring work?** | Prometheus periodically scrapes Kubelet metrics. Grafana visualizes them. |
| **How many times pod goes down?** | Prometheus tracks restart_count; Grafana shows patterns over time. |
| **Why pod fails to start?** | Prometheus captures scheduling failures; Grafana shows resource requests vs available. |
| **How does info pass?** | Kubelet → exposesmetrics on :10250 → Prometheus scrapes → Stores → Grafana queries → Dashboards |

---

## 🎯 Next Steps

1. Deploy Prometheus + Grafana using Helm
2. Create custom dashboards for your applications
3. Define AlertManager rules for notifications
4. Add custom metrics from your application code
5. Set up multi-cluster monitoring (if needed)

