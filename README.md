# Signal Server Local Startup Guide

## Prerequisites

Ensure the following services are installed and running (Ubuntu 24.04):

### 1. Start FoundationDB

```bash
sudo systemctl start foundationdb
fdbcli --exec "status minimal"
# Expected: The database is available.
```

### 2. Start Redis

```bash
sudo systemctl start redis-server
redis-cli ping
# Expected: PONG
```

### 3. Start DynamoDB Local (Docker)

```bash
docker start dynamodb-local
docker ps | grep dynamodb
# If the container doesn't exist, create one:
# docker run -d --name dynamodb-local -p 8000:8000 amazon/dynamodb-local
```

## Start Signal Server

```bash
cd ~/repos/Signal-Server
./mvnw integration-test -Ptest-server -DskipTests=true
```

> The server runs in the foreground and will not exit automatically.  
> Press `Ctrl+C` to stop the server.

## Verify Server Status

Open another terminal:

```bash
# Health check
curl http://localhost:8081/healthcheck
# Expected: {"deadlocks":{"healthy":true,...}}

# Port check
ss -tlnp | grep -E "8080|8081|50051"
# Expected:
#   8080 (HTTP app port)    - bound to * (all interfaces)
#   8081 (Admin port)       - bound to * (all interfaces)
#   50051 (gRPC port)       - bound to 127.0.0.1 (localhost only)
```

## Network Information

```bash
# Check server IP (for external device connections)
ip addr show | grep "inet " | grep -v 127.0.0.1
# Current IP: 172.24.153.62
```

External device access URL: `http://172.24.153.62:8080`

## Register a Test Account

Run on Windows (requires Node.js + @signalapp/libsignal-client):

```powershell
cd C:\Users\chens\App-SignalResearch
node register.js http://172.24.153.62:8080 +11234567890
```

### Test Mode Features

- Captcha: use `noop.noop.registration.noop` (auto-pass)
- Phone verification code: any string (auto-pass)

### Registered Test Account

| Field | Value |
|-------|-------|
| UUID | `96e5caa6-2213-4404-a7d0-fc14927fc329` |
| PNI | `86dfcad3-068a-4b80-a222-1361ea14afa7` |
| Phone | `+11234567890` |
| Password | `testpassword123` |

Verify account:

```bash
curl -u "+11234567890:testpassword123" http://172.24.153.62:8080/v1/accounts/whoami
```

## Troubleshooting

### S3 Error `UnknownHostException: a-bucket.s3.a-region.amazonaws.com`

This is expected. The test configuration uses fake S3 addresses. It does not affect core functionality.

### FoundationDB Storage Engine is `memory`

Currently using the memory engine — **data is lost on restart**. To persist data:

```bash
# Option 1: Gradual migration
fdbcli --exec "configure perpetual_storage_wiggle=1 storage_migration_type=gradual ssd"

# Option 2: Wipe and rebuild (recommended for dev)
sudo systemctl stop foundationdb
sudo rm -rf /var/lib/foundationdb/data/*
sudo systemctl start foundationdb
fdbcli --exec "configure new single ssd"
```

### Server Not Running / Port Unreachable

```bash
# Check Java process
ps aux | grep java | grep -v grep

# Restart
cd ~/repos/Signal-Server
./mvnw integration-test -Ptest-server -DskipTests=true
```

### DynamoDB Local Not Running

```bash
docker start dynamodb-local
# If the container was deleted:
docker run -d --name dynamodb-local -p 8000:8000 amazon/dynamodb-local
```

## Quick Start Script

```bash
#!/bin/bash
# start-signal-server.sh

echo "=== Starting dependencies ==="
sudo systemctl start foundationdb
sudo systemctl start redis-server
docker start dynamodb-local 2>/dev/null || docker run -d --name dynamodb-local -p 8000:8000 amazon/dynamodb-local

echo "=== Checking dependencies ==="
fdbcli --exec "status minimal"
redis-cli ping
docker ps | grep dynamodb

echo "=== Starting Signal Server ==="
cd ~/repos/Signal-Server
./mvnw integration-test -Ptest-server -DskipTests=true
```

Save as `~/start-signal-server.sh`, then run `chmod +x ~/start-signal-server.sh` to make it executable.
