# Grafana Loki + Promtail + Newt Tunnel

This is a self-hosted logging stack that runs:
1. **Grafana**: To visualize logs and query them using LogQL.
2. **Loki**: The log database.
3. **Promtail**: The agent that collects logs and ships them to Loki. It is configured to:
   - Scrape stdout logs from all Docker containers on the host via the Docker socket.
   - Scrape log files from a centralized log directory (`./logs/apps` mapped to `/var/log/apps` in Promtail).
4. **Newt**: The tunnel client that connects your local server to your public **Pangolin** zero-trust proxy/VPN, allowing you to access Grafana remotely without opening ports.

## Getting Started

1. Copy `.env.example` to `.env`:
   ```bash
   cp .env.example .env
   ```
2. Configure your Pangolin tunnel credentials in `.env`:
   - `PANGOLIN_ENDPOINT`: Your public Pangolin portal URL.
   - `NEWT_ID`: Site ID created in your Pangolin dashboard.
   - `NEWT_SECRET`: Site Secret created in your Pangolin dashboard.
3. Start the stack:
   ```bash
   docker-compose up -d
   ```
4. Configure Grafana to connect to Loki:
   - Inside Grafana (accessed securely via your Pangolin domain), add a new Data Source.
   - Choose **Loki**.
   - Set the URL to `http://loki:3100`.
   - Save and test!
