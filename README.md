# Logs & Metrics Server

A self-hosted logging and metrics stack designed to aggregate, store, and visualize structured JSON logs and system metrics from multiple applications.

## Services Included

1. **[grafana-loki-nginx](file:///C:/Users/gonza/OneDrive/Desktop/localhost/logs-server/grafana-loki-nginx)** (Grafana + Loki + Promtail + Newt):
   - **Grafana**: Web interface to query and visualize logs.
   - **Loki**: Log database.
   - **Promtail**: Scrapes container stdout and centralized application files.
   - **Newt**: The client tunnel linking Grafana to your **Pangolin** zero-trust gateway.
2. **[grafana-prometheus](file:///C:/Users/gonza/OneDrive/Desktop/localhost/logs-server/grafana-prometheus)** (Grafana + Prometheus):
   - Used for application and host metrics monitoring.

---

## Getting Started: Log Server Setup

Follow these steps to clone, configure, and start the logs stack:

### Step 1: Clone the Repository
Clone the repository to your server or local machine:
```bash
git clone https://github.com/TheMrCorvy/logs-server.git
cd logs-server
```

### Step 2: Configure Environment Variables
1. Navigate to the logging directory:
   ```bash
   cd grafana-loki-nginx
   ```
2. Copy the template environment file:
   ```bash
   cp .env.example .env
   ```
3. Open `.env` and fill in the parameters:
   ```env
   # Pangolin Tunnel Configuration (For remote web access)
   PANGOLIN_ENDPOINT=https://your-pangolin-domain.com
   NEWT_ID=your-newt-site-id
   NEWT_SECRET=your-newt-site-secret

   # Centralized directory on the host where apps write their logs
   # On Windows (dev), point to your local localhost/logs directory:
   HOST_LOGS_DIR=C:/Users/gonza/OneDrive/Desktop/localhost/logs
   
   # On Ubuntu (prod), point to a system-wide logs path:
   # HOST_LOGS_DIR=/var/log/apps
   ```

### Step 3: Launch the Logs Server
Run the services in the background using Docker Compose:
```bash
docker-compose up -d
```
To verify the containers are running:
```bash
docker-compose ps
```

---

## Integrating Your Applications

To ship logs to this server, your applications should write structured JSON logs (using a library like **Pino**) to the directory defined in `HOST_LOGS_DIR`.

### Example App Config:
Inside each of your individual application `.env` files, point `LOG_FILE_PATH` to the shared directory, naming the file uniquely:

```env
LOG_FILE_PATH=C:/Users/gonza/OneDrive/Desktop/localhost/logs/my-app-name.log
```

Promtail will automatically monitor `C:/Users/gonza/OneDrive/Desktop/localhost/logs/**/*.log` and feed them directly to Loki.

---

## Visualizing Logs in Grafana

1. Open Grafana (securely exposed via your **Pangolin** domain, or locally at `http://localhost:3000`).
2. Go to **Connections -> Data sources -> Add data source**.
3. Choose **Loki**.
4. Set the URL to: `http://loki:3100`.
5. Click **Save & Test**.
6. Navigate to the **Explore** tab to query your logs using LogQL:
   - File log query: `{job="app_files"} | json`
   - Docker container stdout query: `{job="docker"} | json`
