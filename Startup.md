> [!WARNING]
> To use the Documents API features, you must provide your own AWS S3–compatible storage ([MinIO](https://www.min.io/) for example), and we strongly recommend sticking with it for the best results.

> [!IMPORTANT]
> This guide covers only the case of starting containers locally. You can also run this application on a remote [server](https://github.com/AlexTarski/InnoClinic/wiki/Containerized-launch-on-the-remote-server) or even directly on your [local machine](https://github.com/AlexTarski/InnoClinic/wiki/Local-development-setup) without containers.

## Containerized launch setup:

### Install and configure Docker

### Use the _`docker-compose.local.yml`_ file
It is already preconfigured for a fire-and-forget startup. If you want to modify it, create a copy and work with that copy.

### Make a copy of the _`.env.example`_ file
Rename it to the _`.env.local`_ to provide the _`docker-compose.local.yml`_ file with the necessary variables. Replace the placeholder values with real ones inside this file. Don’t forget to exclude it from Git tracking. 

### Update your system’s _`hosts`_ file (on Windows, and similarly on macOS/Linux)
So that your DNS names resolve to the correct IP address.

### Configure and run reverse proxy
[Nginx Proxy Manager](https://nginxproxymanager.com/) for example.

### Create the required DNS names
Based on the services defined in the _`docker-compose.local.yml`_ file. This alignment is necessary for proper service discovery and communication.

### Obtain valid SSL certificates for your DNS names
This is required to enable secure HTTPS communication between SPAs and APIs.

### Run with docker compose
``` bash
docker compose -f docker-compose.local.yml --env-file .env.local up -d --build
```