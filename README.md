# Minecraft Server

Velocity proxy + two Paper backends running via Docker Compose.

## Servers
- `survival` — main survival server (port 25501), will get Geyser for Bedrock support when it updates to support 26.x
- `games` — minigames/creative server (port 25502)

## Setup
1. Clone this repo
2. Copy world data to `server1/` and `server2/`
3. `docker compose up -d`

## Connecting
- Java: `mc.joebobilly.org` (1.21.11 until Paper updates to 26.x)
- Bedrock: `mc.joebobilly.org:19132` (coming soon)

## Docker Commands

### Starting and stopping
```bash
docker compose up -d          # start all servers
docker compose down           # stop all servers
docker compose restart        # restart all servers
docker compose start velocity # start a specific server
docker compose stop minecraft1 # stop a specific server
docker compose restart minecraft2 # restart a specific server
```

### Logs
```bash
docker compose logs -f              # watch all logs
docker compose logs -f velocity     # watch velocity logs
docker compose logs -f minecraft1   # watch survival logs
docker compose logs --tail 20 minecraft1  # last 20 lines
```

### Server console
```bash
docker exec -i minecraft-minecraft1-1 rcon-cli  # survival console
docker exec -i minecraft-minecraft2-1 rcon-cli  # games console
```

### Status
```bash
docker compose ps        # check all container status
docker ps                # check all running containers system-wide
```

### Updating
```bash
docker compose pull      # pull latest images
docker compose up -d     # restart with new images
```

### Migration to new machine
1. Clone this repo
2. Copy `~/minecraft/server1/world` and `~/minecraft/server2/world` from old machine
3. Install Docker
4. `docker compose up -d`
