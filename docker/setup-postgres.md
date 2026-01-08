```bash
docker run --name postgres-container \
  -e POSTGRES_PASSWORD=postgres \
  -p 5432:5432 \
  -d postgres
```