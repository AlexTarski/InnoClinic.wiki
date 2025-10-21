### Install and configure Docker

### Install Docker [Buildx](https://docs.docker.com/reference/cli/docker/buildx/) (if necessary)

### Make a copy of the original _`docker-compose.yml`_ file
Place it to your remote machine and work only with that copy. **Do not modify the original file!**

The current version is configured for the CD pipeline. We strongly recommend preserving the original file structure in your copy. Don’t forget to update the reference to your file in the docker compose command listed below.

### Make a copy of the _`.env.example`_ file
Rename it to the _`.env.local`_ and place it to your remote machine to provide the _`docker-compose.yml`_ file with the necessary variables. Replace the placeholder values with real ones inside it.

### Update your system’s _`hosts`_ file (on Windows, and similarly on macOS/Linux)
So that your DNS names resolve to the correct IP address.

### Configure and run reverse proxy
[Nginx Proxy Manager](https://nginxproxymanager.com/) for example.

### Create the required DNS names
Based on the services defined in the _`docker-compose.yml`_ file. This alignment is necessary for proper service discovery and communication.

### Obtain valid SSL certificates for your DNS names
This is required to enable secure HTTPS communication between SPAs and APIs

### Build images and push them to your remote image repository (DockerHub / GitHub Container Registry (GHCR))
- For each API (run from the repository root folder):
``` bash
docker buildx build --push -f InnoClinic.API_NAME.API/Dockerfile -t YOU_REMOTE_REPOSITORY/innoclinic-API_NAME-api .
```
- For each Angular SPA (run from each of SPA folder):
``` bash
docker buildx build --push -t YOU_REMOTE_REPOSITORY/innoclinic-employee-ui .
```
``` bash
docker buildx build --push -t YOU_REMOTE_REPOSITORY/innoclinic-client-ui .
```

### Run with docker compose
On your remote server:
``` bash
docker compose --env-file /PATH_TO_ENV_FILE/.env.local -f /PATH_TO_DOCKER_COMPOSE_FILE/docker-compose.yml up -d
```
