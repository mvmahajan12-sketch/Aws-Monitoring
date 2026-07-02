# AWS Server Monitoring with Prometheus & Grafana

A real-time server monitoring solution built on **AWS EC2**, using **Prometheus**, **Node Exporter**, and **Grafana** to track and visualize live CPU usage (and other system metrics) of a client server through interactive dashboards.

![Grafana Dashboard](screenshots/grafana-dashboard.png)

## 📌 Overview

This project sets up an end-to-end monitoring pipeline on AWS using 2 EC2 instances:

- **Client server** — the target instance being monitored, running **Node Exporter** to expose system-level metrics (CPU, memory, disk, network, etc.).
- **Monitor Team server** — runs **Prometheus** (scrapes and stores metrics) and **Grafana** (visualizes metrics on live, interactive dashboards).

Whenever CPU usage on the client server goes up or down, the change is reflected live on the Grafana dashboard — making it easy to observe server health and performance at a glance.

## 🏗️ Architecture

```
                 ┌─────────────────────────┐
                 │   EC2 Instance: Client Server │
                 │   (t3.micro, ap-south-1)      │
                 │                                │
                 │   Node Exporter :9100          │◄── exposes system metrics
                 └───────────────┬────────────────┘
                                 │  scrapes metrics
                                 ▼
                 ┌─────────────────────────────┐
                 │   EC2 Instance: Monitor Team    │
                 │   (t3.micro, ap-south-1)        │
                 │                                  │
                 │   Prometheus :9090                │◄── stores & queries metrics
                 │   Grafana :3000                    │◄── visualizes dashboards
                 └─────────────────────────────┘
```

## 🛠️ Tech Stack

- **AWS EC2** — 2 x t3.micro instances (Client server + Monitor Team server), region: `ap-south-1` (Mumbai)
- **Prometheus** — metrics collection and storage
- **Node Exporter** — exposes hardware/OS metrics from the client server
- **Grafana** — dashboarding and visualization (using the community **Node Exporter Full** dashboard)
- **Linux** — base OS on both EC2 instances, managed via shell/SSH commands

## ✨ Features

- Real-time monitoring of CPU, memory, disk, and network usage
- Interactive, auto-refreshing Grafana dashboards (1-minute refresh interval)
- Lightweight setup using Node Exporter (no heavy agents)
- Fully deployed on AWS free-tier-friendly EC2 instances
- Secured with EC2 Security Group rules limiting access to required ports only
- Easily extendable to monitor multiple client servers

## 📋 Prerequisites

- An AWS account
- 2 EC2 instances (Linux-based, t3.micro or similar)
- Basic knowledge of Linux commands and SSH
- Security groups configured to allow the required ports (see below)

## 🔌 Ports & Security Group Rules

Based on the inbound rules configured for this project:

| Port | Protocol | Purpose                          |
|------|----------|-----------------------------------|
| 22   | TCP      | SSH access                        |
| 80   | TCP      | HTTP (Grafana reverse proxy / web) |
| 443  | TCP      | HTTPS                             |
| 9090 | TCP      | Prometheus web UI                 |
| 9100 | TCP      | Node Exporter metrics endpoint    |

![Security Group Rules](screenshots/security-group-rules.png)

> Grafana's default UI port (3000) should also be opened if accessing it directly rather than through a reverse proxy on port 80/443.

## 🖥️ EC2 Instances

Two `t3.micro` instances were launched in the `ap-south-1` (Mumbai) region:

| Name          | Role                          | Instance Type |
|---------------|-------------------------------|----------------|
| Monitor Team  | Prometheus + Grafana server   | t3.micro       |
| Client server | Server being monitored (Node Exporter) | t3.micro |

![EC2 Instances](screenshots/ec2-instances.png)

## 🚀 Setup & Installation

### 1. Launch 2 EC2 Instances

- **Client server**: the instance you want to monitor
- **Monitor Team**: the instance that runs Prometheus + Grafana

### 2. Install Node Exporter (on Client server)

```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.8.0/node_exporter-1.8.0.linux-amd64.tar.gz
tar -xvzf node_exporter-1.8.0.linux-amd64.tar.gz
cd node_exporter-1.8.0.linux-amd64
./node_exporter &
```

Node Exporter will now expose metrics at `http://<client-ec2-public-ip>:9100/metrics`.

### 3. Install Prometheus (on Monitor Team server)

```bash
wget https://github.com/prometheus/prometheus/releases/download/v2.53.0/prometheus-2.53.0.linux-amd64.tar.gz
tar -xvzf prometheus-2.53.0.linux-amd64.tar.gz
cd prometheus-2.53.0.linux-amd64
```

Edit `prometheus.yml` to add the client instance as a scrape target:

```yaml
scrape_configs:
  - job_name: 'node_exporter'
    static_configs:
      - targets: ['<client-ec2-private-ip>:9100']
```

Start Prometheus:

```bash
./prometheus --config.file=prometheus.yml &
```

Prometheus UI will be available at `http://<monitor-ec2-public-ip>:9090`.

### 4. Install Grafana (on Monitor Team server)

```bash
sudo apt-get install -y software-properties-common
sudo add-apt-repository "deb https://packages.grafana.com/oss/deb stable main"
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
sudo apt-get update
sudo apt-get install grafana
sudo systemctl start grafana-server
sudo systemctl enable grafana-server
```

Grafana will be available at `http://<monitor-ec2-public-ip>:3000` (default login: `admin` / `admin`).

### 5. Connect Grafana to Prometheus

1. Log in to Grafana.
2. Go to **Connections → Data Sources → Add data source**.
3. Select **Prometheus**.
4. Set the URL to `http://localhost:9090`.
5. Click **Save & Test**.

### 6. Import the Node Exporter Dashboard

- Go to **Dashboards → Import**.
- Use the community **Node Exporter Full** dashboard (ID `1860`).
- Select `prometheus` as the data source and the `node_exporter` job.

## 📊 Result

Once set up, the Grafana dashboard shows live, interactive graphs of the client server's CPU, memory, network, and uptime. Any spike or drop in CPU load is immediately reflected on the dashboard:

![Client Server CPU Monitoring](screenshots/client-server-monitoring.png)

The AWS CloudWatch monitoring tab on the Monitor Team instance itself also shows resource usage during dashboard operation:

![Monitor Team Instance Metrics](screenshots/monitor-server-instance.png)

## 🔮 Future Improvements

- Add Alertmanager for automated alerts (e.g., email/Slack notification on high CPU)
- Add more client servers to a single monitoring dashboard
- Secure Grafana and Prometheus with HTTPS and authentication (beyond default admin credentials)
- Automate the entire setup using a shell script or Terraform
- Set up Grafana behind an Nginx reverse proxy on ports 80/443

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Your Name
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [Your Name](https://linkedin.com/in/yourprofile)
