Create a `docker-compose.override.yml` file:

```yml
services:
  study-edit:
    command: sh
  db:
    ports:
      - "5433:5432"
  jupyter:
    platform: "linux/amd64" # might be needed when running on a an apple silicon mac
networks:
  web:
    external: true
```

You will need to start the study-edit server manually using `docker compose exec -it study-edit yarn docker-start`