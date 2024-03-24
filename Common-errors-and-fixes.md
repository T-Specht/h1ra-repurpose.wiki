This is a collection of common errors encountered during installation and usage and potential fixes.

## `Error response from daemon: network web not found`

This most likely occurs when running `docker compose up -d`.

**Fix**: Run `docker network create web` to create the network manually and then try to start the application with `docker compose up -d` again.

## Dashboard: "No configured service found!"

Try rebuild the dashboard configuration and restarting the dashboard with:
1. `docker compose up config -d --build`
2. `docker compose up dashboard -d --build`

## Jupyter Notebook fails during installation of components

Are you using an Apple Mac with an Apple Silicon processor (e.g. M1, M2, M3)? If so, try to edit the following section in the docker-compose.yml file like this. Make sure that the indentation stays consistent.

```yml
  jupyter:
    image: jupyter/datascience-notebook
    command: "start-notebook.sh --NotebookApp.token='' --NotebookApp.password=''"
    platform: "linux/amd64" # <-- This is the important change
    env_file:
      - .env
    # ports:
    #    - "10000:8888"
    volumes:
      - ./analysis:/home/jovyan/anaylsis/
```

Restart the container by executing `docker compose up -d jupyter`