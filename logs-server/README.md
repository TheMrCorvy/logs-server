# Grafana Loki + Promtail

This is a self-hosted logging stack that runs:
1. **Grafana**: To visualize logs and query them using LogQL.
2. **Loki**: The log database.
3. **Promtail**: The agent that collects logs and ships them to Loki. It is configured to:
   - Scrape stdout logs from all Docker containers on the host via the Docker socket.
   - Scrape log files from a centralized log directory (`./logs/apps` mapped to `/var/log/apps` in Promtail).

## Getting Started

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Start the stack:
   ```bash
   docker compose up -d
   ```
3. Configure Grafana to connect to Loki:
   - Inside Grafana (accessed locally at `http://localhost:3050`), add a new Data Source.
   - Choose **Loki**.
   - Set the URL to `http://loki:3100`.
   - Save and test!

