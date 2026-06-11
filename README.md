# Logs & Metrics Server

A self-hosted logging and metrics stack designed to aggregate, store, and visualize structured JSON logs and system metrics from multiple applications.

## Services Included

1. **[grafana-loki-nginx](file:///C:/Users/gonza/OneDrive/Desktop/localhost/logs-server/grafana-loki-nginx)** (Grafana + Loki + Promtail):
   - **Grafana**: Web interface to query and visualize logs.
   - **Loki**: Log database.
   - **Promtail**: Scrapes container stdout and centralized application files.
2. **[grafana-prometheus](file:///C:/Users/gonza/OneDrive/Desktop/localhost/logs-server/grafana-prometheus)** (Grafana + Prometheus):
   - Used for application and host metrics monitoring.

---

## Getting Started: Serving the Repository

This repository contains two monitoring stacks. You can serve either or both depending on your needs.

### Prerequisites

Make sure you have [Docker](https://docs.docker.com/get-docker/) and [Docker Compose](https://docs.docker.com/compose/install/) installed and running on your system.

---

### Option A: Serving the Logging Stack (Grafana + Loki + Promtail)

Use this stack to aggregate, store, and visualize application logs.

#### Step 1: Navigate to the Logging Directory

From the root of the repository, navigate to the `grafana-loki-nginx` directory:

```bash
cd grafana-loki-nginx
```

#### Step 2: Configure Environment Variables

1. Copy the environment variables template:
   ```bash
   cp .env.example .env
   ```
2. Open the newly created `.env` file and configure the centralized logs directory to point to the directory on your host machine where your applications write their log files:
   ```env
   # On Windows (use forward slashes for Docker compatibility):
   HOST_LOGS_DIR=C:/Users/gonza/OneDrive/Desktop/localhost/logs

   # On Linux / macOS:
   # HOST_LOGS_DIR=/var/log/apps
   ```

#### Step 3: Launch the Stack

Start the containers in detached (background) mode:

```bash
docker compose up -d
```

#### Step 4: Verify Status

Verify that all containers (`grafana`, `grafana-loki`, `promtail`) are running successfully:

```bash
docker compose ps
```

---

### Accessing the Web Interfaces

Once served, you can access the dashboards via the following URLs:

| Service        | Local URL                                      | Description                                         |
| :------------- | :--------------------------------------------- | :-------------------------------------------------- |
| **Grafana**    | [http://localhost:3000](http://localhost:3000) | Visualizes your logs and metrics                    |
| **Prometheus** | [http://localhost:9090](http://localhost:9090) | Prometheus metrics dashboard and expression browser |
| **Loki**       | [http://localhost:3100](http://localhost:3100) | Loki log aggregator API endpoint                    |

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

1. Open Grafana at `http://localhost:3000`.
2. Go to **Connections -> Data sources -> Add data source**.
3. Choose **Loki**.
4. Set the URL to: `http://loki:3100`.
5. Click **Save & Test**.
6. Navigate to the **Explore** tab to query your logs using LogQL:
   - File log query: `{job="app_files"} | json`
   - Docker container stdout query: `{job="docker"} | json`
