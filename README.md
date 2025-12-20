# Production WordPress on Kubernetes

A complete DevOps solution showcasing production-grade WordPress deployment with monitoring, built for the Syfe Infrastructure internship assignment.

## What's Inside

This project deploys a fully functional WordPress application on Kubernetes, complete with:

- **Custom-built containers** for WordPress, MySQL, and Nginx (with Lua support via OpenResty)
- **Persistent storage** that survives pod restarts
- **Reverse proxy** handling all traffic through Nginx
- **Full monitoring stack** with Prometheus and Grafana
- **Smart alerting** for performance and error tracking
- **Helm charts** for easy deployment and management

## Quick Start

Deploy everything with a single command:

```bash
helm install wordpress ./charts/wordpress
```

Clean up just as easily:

```bash
helm uninstall wordpress
```

## Architecture Overview


```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────┐
│  Nginx (OpenResty + Lua)    │  ◄── Reverse Proxy + Metrics
└──────┬──────────────────────┘
       │
       ▼
┌─────────────────────────────┐
│      WordPress (PHP-FPM)    │  ◄── Application Layer
└──────┬──────────────────────┘
       │
       ▼
┌─────────────────────────────┐
│         MySQL 8.0           │  ◄── Database Layer
└─────────────────────────────┘
       │
       ▼
┌─────────────────────────────┐
│  Persistent Volumes (NFS)   │  ◄── Storage Layer
└─────────────────────────────┘

        Monitoring Stack
┌─────────────────────────────┐
│       Prometheus            │  ◄── Metrics Collection
└──────┬──────────────────────┘
       │
       ▼
┌─────────────────────────────┐
│         Grafana             │  ◄── Visualization
└─────────────────────────────┘
```

### Traffic Flow

1. **Client Request** → Nginx Service (LoadBalancer/NodePort)
2. **Nginx** → WordPress Service (ClusterIP)
3. **WordPress** → MySQL Service (ClusterIP)
4. **All Components** → Prometheus (metrics scraping)
5. **Prometheus** → Grafana (visualization)

### Storage Strategy

All services use persistent volumes with **ReadWriteMany (RWX)** access mode:

- **WordPress**: `/var/www/html` — Application files and uploads
- **MySQL**: `/var/lib/mysql` — Database files
- **Implementation**: NFS Subdir External Provisioner

**Benefits:**
- Data survives pod restarts and crashes
- Multiple pods can share the same volume
- Easy backup and disaster recovery
- Supports horizontal scaling

### Application Layer

**Nginx (OpenResty)**  
Acts as the front door, routing all requests to WordPress. Built with Lua support for extended functionality and custom metrics.

**WordPress**  
The main application, running PHP-FPM and serving content.

**MySQL**  
Database backend with persistent storage for all your data.

### Storage Strategy

All services use persistent volumes with **ReadWriteMany (RWX)** access mode, implemented through the NFS Subdir External Provisioner. This means:
- Data survives pod crashes and restarts
- Multiple pods can access the same data if needed
- Easy backup and recovery

### Monitoring Infrastructure

**Prometheus**  
Collects metrics from all components every few seconds, storing time-series data for analysis.

**Grafana**  
Provides visual dashboards showing real-time system health, resource usage, and application performance.

**Nginx Exporter**  
Exposes detailed Nginx metrics in Prometheus format.

## Custom Components

### Docker Images

Built three custom images from scratch:

**Nginx Image** (`docker/Dockerfile.nginx`)  
Uses OpenResty base, compiled with specific flags for Lua support, PostgreSQL modules, and optimized performance. Configuration includes custom Lua scripts for metrics and routing logic.

**WordPress Image** (`docker/Dockerfile.wordpress`)  
Based on official WordPress, extended with required PHP modules and optimized for Kubernetes deployment.

**MySQL Image** (`docker/Dockerfile.mysql`)  
Configured for persistent storage and optimized for containerized workloads.

### OpenResty Build Configuration

Nginx was compiled with these specific options:

```bash
./configure --prefix=/opt/openresty \
  --with-pcre-jit \
  --with-ipv6 \
  --without-http_redis2_module \
  --with-http_iconv_module \
  --with-http_postgres_module \
  -j8
```

This configuration enables Lua scripting, IPv6 support, and database connectivity while keeping the build lean.

## Monitoring Setup

### What We Track

**WordPress Metrics**
- Pod health and uptime
- CPU and memory consumption
- Restart count (indicates stability issues)

**MySQL Metrics**
- Resource utilization
- Active database connections
- Query performance
- Storage volume status

**Nginx Metrics**
- Total requests handled
- Active client connections
- Connection states (reading, writing, waiting)
- Response status codes
- 5xx error rates

### Available Metrics

### Running Pods

```bash
kubectl get pods
```

Expected output:
```
NAME                         READY   STATUS    RESTARTS   AGE
wordpress-xxxxxxxxxx-xxxxx   1/1     Running   0          5m
mysql-xxxxxxxxxx-xxxxx       1/1     Running   0          5m
nginx-xxxxxxxxxx-xxxxx       2/2     Running   0          5m
```

### Persistent Volumes

```bash
kubectl get pv,pvc
```

Verify all PVCs are **Bound**.

### Services

```bash
kubectl get svc
```

Ensure all services have ClusterIP assigned.

### Prometheus Targets

```bash
kubectl port-forward service/prometheus 9090:9090
```

Navigate to **Status → Targets** and verify all endpoints are **UP**.

### Grafana Dashboards

```bash
kubectl port-forward service/grafana 3000:3000
```

Login and verify dashboards show metrics flowing.

### Nginx Metrics

```bash
kubectl exec -it deployment/nginx -- curl localhost:9113/metrics
```

Should return Prometheus-formatted metrics.

---

Access metrics directly:

```bash
curl http://localhost:9114/metrics | grep nginx_
```

Key metrics exposed:
- `nginx_http_requests_total` — Total HTTP requests
- `nginx_connections_active` — Current active connections
- `nginx_connections_waiting` — Idle keepalive connections
- `nginx_up` — Exporter health check
- `nginx_http_requests_total{status="5xx"}` — Server errors

### Alert Rules

Two critical alerts are configured:

**High CPU Usage Alert**  
Triggers when any pod consistently uses excessive CPU, indicating performance issues or resource constraints.

**Nginx 5xx Error Alert**  
Fires when server errors spike, signaling application problems or misconfigurations.

Configuration files:
- `charts/monitoring/templates/alert-rules.yaml`
- `charts/monitoring/templates/servicemonitor-nginx.yaml`

## Project Structure

```
.
├── charts/
│   ├── wordpress/              # Main application Helm chart
│   │   ├── templates/
│   │   │   ├── nginx-deployment.yaml
│   │   │   ├── wordpress-deployment.yaml
│   │   │   ├── mysql-deployment.yaml
│   │   │   └── ...
│   │   └── values.yaml
│   └── monitoring/             # Prometheus & Grafana setup
│       └── templates/
│           ├── alert-rules.yaml
│           └── servicemonitor-nginx.yaml
├── docker/
│   ├── Dockerfile.nginx        # Custom Nginx build
│   ├── Dockerfile.wordpress    # Custom WordPress build
│   ├── Dockerfile.mysql        # Custom MySQL build
│   ├── nginx.conf              # Nginx configuration
│   └── lua/                    # Lua scripts for Nginx
└── screenshots/                # Verification screenshots
```

## Lua Integration

OpenResty enables running Lua scripts directly within Nginx, allowing:
- Custom request/response manipulation
- Advanced routing logic
- Real-time metrics collection
- Performance optimizations

Lua scripts live in `docker/lua/` and are loaded by the Nginx configuration.

## Key Features Implemented

✅ **Helm-Based Deployment** — Infrastructure as code with easy rollbacks  
✅ **Persistent Storage** — Data survives pod failures  
✅ **Custom Containers** — Full control over the runtime environment  
✅ **Reverse Proxy** — Centralized traffic management  
✅ **Metrics Collection** — Comprehensive observability  
✅ **Visual Dashboards** — Real-time system insights  
✅ **Automated Alerts** — Proactive issue detection  
✅ **Production Ready** — Follows Kubernetes best practices  



**Built with** ☸️ Kubernetes • 🐳 Docker • 📊 Prometheus • 📈 Grafana • ⚙️ Helm
