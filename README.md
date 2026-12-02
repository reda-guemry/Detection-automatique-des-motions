# Docker notebook environment

The project can be opened in JupyterLab using Docker Compose. From the project
root, run:

```sh
docker compose up --build
```

Open [http://localhost:8888](http://localhost:8888). JupyterLab prints the
authentication URL, including its access token, in the container logs:

```sh
docker compose logs notebook
```

The project directory is mounted at `/workspace`, so notebook and file changes
are saved directly in the local repository. Stop the environment with
`docker compose down`.
