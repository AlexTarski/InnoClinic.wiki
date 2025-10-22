> [!WARNING]
> To use the Documents API features, you must provide your own AWS S3–compatible storage ([MinIO](https://www.min.io/) for example), and we strongly recommend sticking with it for the best results.

> [!IMPORTANT]
> This guide covers only the case of starting containers locally. You can also run this application on a remote [server](https://github.com/AlexTarski/InnoClinic/wiki/Containerized-launch-on-the-remote-server) or even directly on your [local machine](https://github.com/AlexTarski/InnoClinic/wiki/Local-development-setup) without containers.

## Containerized launch setup:
### Install dependencies
- Install and configure Docker

### Configure environment
#### Setup docker-compose

- **Use the _`docker-compose.local.yml`_ file**<br>
It is already preconfigured for a fire-and-forget startup. If you want to modify it, create a copy and work with that copy.

- **Make a copy of the _`.env.example`_ file**<br>
Rename it to the _`.env.local`_ to provide the _`docker-compose.local.yml`_ file with the necessary variables. Replace the placeholder values with real ones inside this file. Don’t forget to exclude it from Git tracking.

#### Configure reverse proxy

- **Create the required DNS names**<br>
Create the required DNS names, based on the services defined in the _`docker-compose.local.yml`_ file. This alignment is necessary for proper service discovery and communication.

- **Update your system’s _`hosts`_ file (on Windows, and similarly on macOS/Linux)**<br>
So that your DNS names resolve to the correct IP address.

- **Install reverse proxy**<br>
[Nginx Proxy Manager](https://nginxproxymanager.com/) for example.

### Obtain SSL certificates
Obtain valid SSL certificates for your DNS names. This is required to enable secure HTTPS communication between SPAs and APIs.

### Run with docker compose
``` bash
docker compose -f docker-compose.local.yml --env-file .env.local up -d --build
```