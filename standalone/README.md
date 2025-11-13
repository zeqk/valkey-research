```bash
docker compose up -d

docker exec -it valkey-master valkey-cli -h localhost -p 6379 -3
```