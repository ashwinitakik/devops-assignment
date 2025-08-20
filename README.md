# NextAstra DevOps Assignment — CI/CD + NGINX SSL + Monitoring

This repo is a ready-to-run baseline that satisfies the assignment requirements:

- Jenkins CI/CD pipeline (`Jenkinsfile`) that pulls code, installs deps, runs tests, builds (no-op), and deploys.
- Node.js sample app with `/health` and `/metrics`.
- NGINX reverse proxy and Let's Encrypt SSL helper.
- Matrix-based security instructions for Jenkins.
- Monitoring via `node_exporter` + Prometheus (optional Grafana).
- Bash scripts for installation and deployment.

## Quick Start (Ubuntu 22.04 on a VM/EC2)
1. Update OS:
   ```bash
   sudo apt update && sudo apt -y upgrade
   sudo apt -y install git curl rsync
   ```
2. Clone this repo:
   ```bash
   git clone <your repo url> nextastra-devops-assignment
   cd nextastra-devops-assignment
   ```
3. Install Node.js (once per machine):
   ```bash
   ./scripts/install_node.sh 18
   ```
4. Run the app manually (for validation):
   ```bash
   cd app
   npm ci
   npm test
   npm start  # listens on :3000
   ```
   Open `http://SERVER_IP:3000/health` → `{"status":"ok"}`

## Jenkins
1. Install Jenkins:
   ```bash
   ./scripts/install_jenkins.sh
   ```
2. Visit `http://SERVER_IP:8080/`, enter the initial password, install suggested plugins, create an **admin** user.
3. Create a *Pipeline* job:
   - Pipeline from SCM → Git → your repo URL → branch `main` → Script Path `Jenkinsfile`.
4. (Optional) Allow Jenkins to deploy without password prompts:
   ```bash
   echo "jenkins ALL=(ALL) NOPASSWD: /bin/systemctl restart nodeapp, /usr/bin/rsync, /bin/cp" | sudo tee /etc/sudoers.d/jenkins-nopasswd
   sudo visudo -cf /etc/sudoers.d/jenkins-nopasswd
   ```

## Matrix-Based Security in Jenkins
- *Manage Jenkins* → *Configure Global Security*:
  - Security Realm: **Jenkins’ own user database** (create users `admin`, `developer`).
  - Authorization: **Matrix-based security**.
  - Grant **admin** full permissions; **developer**: Job Read/Build/Workspace/SCM, Overall Read.
  - **Disable Anonymous** user permissions.
- (Alternative for true roles) install **Role-based Authorization Strategy** plugin and create roles *admin*, *developer*.

## NGINX Reverse Proxy + Let's Encrypt
1. Pick a DuckDNS name (e.g., `nextastra-demo.duckdns.org`) and point it to your server public IP.
   - One-off update:
     ```bash
     ./scripts/duckdns/update.sh <sub> <token>
     ```
2. Configure NGINX + SSL:
   ```bash
   sudo ./scripts/setup_nginx_ssl.sh nextastra-demo.duckdns.org you@example.com
   ```
   Browse to `https://nextastra-demo.duckdns.org`

## Systemd Service + Deploy Script
- The pipeline calls `scripts/deploy.sh` which syncs the app to `/opt/nodeapp` and restarts `nodeapp.service`.
- Service file: `systemd/nodeapp.service`

## Monitoring
1. Node Exporter (system metrics):
   ```bash
   ./scripts/monitoring/install_node_exporter.sh
   # Check http://SERVER_IP:9100/metrics
   ```
2. Prometheus (scrapes both Node Exporter and the app `/metrics`):
   ```bash
   ./scripts/monitoring/install_prometheus.sh
   # Check http://SERVER_IP:9090/targets
   ```
3. (Optional) Grafana for dashboards:
   - Install from https://grafana.com/docs/grafana/latest/setup-grafana/ and add Prometheus as a data source.

## NGINX config path
- Template: `configs/nginx/devlogin.conf` (replaced with your DuckDNS domain by the SSL script).

## What to Submit
- GitHub repo with: source code, configs, scripts, **README**, screenshots of Jenkins pipeline run and the site over HTTPS.

---
**Note:** If you need `devlogin.nextastra.com`, you must control the `nextastra.com` DNS. For the assignment/demo, use a DuckDNS subdomain like `something.duckdns.org`.
