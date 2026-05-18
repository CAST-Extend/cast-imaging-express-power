# Server Setup — Docker Deployment

This steering file guides the agent through deploying the CAST Imaging MCP server locally using Docker Compose when no remote server is available.

## When to Use

- The user reports that the MCP server is unreachable or not installed
- A `list_applications` call fails with a connection error
- The user explicitly asks to deploy the server locally

## Prerequisites

- **Docker Engine** or **Podman** with Docker Compose support installed
- **A CAST Imaging Neo4j database** accessible from the machine (bolt protocol)
- The Neo4j instance must already contain scanned application data

## Deployment Steps

### 1. Create the .env File

Copy the template and fill in the Neo4j connection details:

```bash
cd <power-directory>/powers/cast-imaging
cp .env.template .env
```

At minimum, the user must configure:
- `NEO4J_URI` — bolt URI of the CAST Imaging Neo4j instance (e.g., `bolt://192.168.1.50:7687`)
- `NEO4J_PASSWORD` — password for the Neo4j user

All other variables have sensible defaults.

### 2. Start the Server

```bash
docker compose up -d
```

The server starts on port 8288 by default (configurable via `MCP_SERVER_PORT` in `.env`).

### 3. Verify Health

```bash
docker compose ps
# Should show "healthy" status

# Or check the healthcheck endpoint directly:
curl http://localhost:8288/mcp/healthcheck
```

### 4. Update Kiro MCP Config

Ensure `~/.kiro/settings/mcp.json` points to the local server:

```json
{
  "mcpServers": {
    "talk-2-imaging": {
      "url": "http://localhost:8288/mcp",
      "trust": true
    }
  }
}
```

If the user changed `MCP_SERVER_PORT`, the URL must reflect the custom port.

### 5. Reconnect in Kiro

After updating the MCP config, the server reconnects automatically. If not, the user can restart Kiro or use the MCP Server view to reconnect.

## Troubleshooting

### Container exits immediately
- Check logs: `docker compose logs text2graph-mcp-server`
- Most common cause: Neo4j URI is unreachable from inside the container
- If Neo4j runs on the host machine, use `host.docker.internal` instead of `localhost` in `NEO4J_URI`:
  ```
  NEO4J_URI=bolt://host.docker.internal:7687
  ```

### Healthcheck fails
- The server needs ~10-30 seconds to start and connect to Neo4j
- Check that the Neo4j credentials are correct
- Verify Neo4j is accepting bolt connections on the configured port

### Port conflict
- If port 8288 is already in use, change `MCP_SERVER_PORT` in `.env` and restart:
  ```bash
  docker compose down
  docker compose up -d
  ```

### Container can't reach Neo4j on host network
- **Linux:** Use `host.docker.internal` (Docker 20.10+) or add `extra_hosts: ["host.docker.internal:host-gateway"]`
- **Windows/macOS:** `host.docker.internal` works out of the box
- **Alternative:** Uncomment `network_mode: host` in docker-compose.yml (Linux only, bypasses port mapping)

## Agent Behavior

When the agent detects a connection failure to the MCP server:

1. Ask the user if they want to deploy the server locally using Docker
2. If yes, guide them through the .env configuration (ask for Neo4j URI and password)
3. Suggest running `docker compose up -d` from the power directory
4. Wait for the healthcheck to pass before retrying the MCP connection
