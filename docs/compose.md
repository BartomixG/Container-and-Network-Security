# How we configured the store in Docker Compose

[Back to the offensive phase](../README.md)

I found it easiest to understand our setup by following a single request. Suppose a customer opens the product list. Which containers take part in handling that request, and why did we need a fourth one?

## From the browser to MySQL

Nginx served the React frontend. When the browser requested the product list, Nginx forwarded the request to `backend:8080`. Spring Boot then read the products from `mysql:3306` and returned the result through Nginx.

All four services shared a Docker network called `pcyb_proj`. Within this network, containers could use service names to reach each other. VirtualBox handled communication between the three virtual machines.

### Why does the diagram show two ports for MySQL?

The excerpt below shows the relevant entries from our original `compose.yaml`. We left out credentials, build settings and the health check definition.

```yaml
services:
  mysql:
    image: mysql:8.4
    ports:
      - "3307:3306"
    volumes:
      - mysql_prod_data:/var/lib/mysql

  backend:
    depends_on:
      mysql:
        condition: service_healthy
    expose:
      - "8080"
```

The left side of `3307:3306` refers to the Docker host. The right side refers to MySQL inside its container. The backend already had access to MySQL through the Docker network, so it didn't need the published port. We could remove that mapping and still serve the product list.

The backend had a different configuration. We listed port `8080` under `expose` and did not publish it on the host. Nginx could reach it over the shared network. The `service_healthy` condition made Compose wait for the database health check to pass before starting the backend.

## What did the containers share?

| Resource | Who used it? | Why did it matter? |
| --- | --- | --- |
| `mysql_prod_data` | MySQL | Database files stayed in a named volume when we recreated the container. |
| `fishery_uploads` | Spring Boot and Nginx | The backend saved uploaded files. Nginx only needed to read them, so its mount was read-only. |
| `vector.yaml` | Vector | We mounted the configuration file read-only. It selected the source of the logs. |
| `docker.sock` | The Vector container and the host's Docker daemon | Programs with permission to use this socket could communicate directly with the daemon. |

### What did the read-only flag apply to?

One of the mounts under `vector.volumes` looked like this.

```yaml
- ./vector.yaml:/etc/vector/vector.yaml:ro
```

The `:ro` flag applied to this configuration file. The Docker socket had its own entry. File mount permissions and Docker API permissions served different purposes.

The following fragment comes from `vector.yaml`.

```yaml
sources:
  nginx_docker_logs:
    type: docker_logs
    include_containers:
      - sklep_web
```

Here, `web` was the Compose service name and `sklep_web` was the container name. That is why the two files used different names for the same part of the store.

The filter told Vector which container to monitor. In the defensive phase, we had to answer another question. **Which Docker operations did Vector actually need to collect those logs?**

## What did the Compose file reveal?

The MySQL service contained separate passwords for the application account and the database administrator. The backend also had its database password in its environment settings. Anyone who could read the manifest could see those values. This is why we treated access to the host's files and the way we stored secrets as two separate problems.

## Sources

- Our PCYB project report, sections 4.3–4.4 and 10, pages 8–10 and 22–23.
- The lab version of `compose.yaml`, `nginx.conf` and `vector.yaml` in `BartomixG/Cybersecurity_project_on_Fishing_store`, revision `7b54101b`.
- Docker documentation on [networking in Compose](https://docs.docker.com/compose/how-tos/networking/) and [the permissions of the Docker daemon](https://docs.docker.com/engine/security/#docker-daemon-attack-surface).

The diagrams and terminal screenshots in the README come from pages 8–9 and 22–23 of our report. The diagram labels are in Polish. The directory listing ends before the lines that show the lab passwords.
