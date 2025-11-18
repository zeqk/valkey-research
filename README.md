# Start Valkey

```bash
# Run server
docker run --name my-valkey-bundle -d -p 6379:6379 valkey/valkey-bundle:8.1.0-alpine

# Run CLI
docker exec -it my-valkey-bundle valkey-cli -h localhost -p 6379 -3

```

Commands

```
INFO modules

SET myKey "Hello"

GET myKey

KEYS *
```
https://valkey.io/commands/  
https://redis.io/learn/howtos/quick-start/cheat-sheet

# Cluster

```bash
docker compose up -d


docker exec -it valkey-node1 valkey-cli --cluster create \
  valkey-node1:6379 valkey-node2:6379 valkey-node3:6379 \
  valkey-replica1:6379 valkey-replica2:6379 valkey-replica3:6379 \
  --cluster-replicas 1 --cluster-yes

docker exec -it valkey-node1 valkey-cli -h localhost -p 6379 -3
```


