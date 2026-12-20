# Container and Network Security – Offensive Phase

## Infrastructure

For our **Fundamentals of Cybersecurity** project at Warsaw University of Technology, we used a modified version of our [online fishing store](https://github.com/BartomixG/Online-Fishing-Store-and-Reservation-System). I was responsible for the virtual machines, the Docker setup and the **Escape to Host** test.

I set up three Debian 13 virtual machines in VirtualBox. **Docker_host** ran the store, **Dev** represented a developer's workstation and **Anonymous** was the attacker's machine. We connected them to a host-only network to simulate a company's internal network. We used test accounts and synthetic data.

<details>
<summary>VirtualBox network diagram</summary>

<p align="center">
  <img src="img/host-only-network.png" width="600" alt="Docker host, Dev and Anonymous connected to the same VirtualBox host-only network">
</p>

The machines used the host-only network for the experiment and a separate NAT adapter for Internet access.

</details>

### The four services in `compose.yaml`

I used Docker Compose to run each of the store's three layers in a separate container. We then added a fourth service, `vector`, to collect logs from Nginx.

![The web container forwards requests to Spring Boot, which connects to MySQL. Vector collects the Nginx logs.](img/container-topology.png)

| Service | Role in the application | Configuration in `compose.yaml` |
| --- | --- | --- |
| `mysql` | MySQL 8.4 stored products, orders and reservations. | The backend used port `3306`. We also published the database on host port `3307`. |
| `backend` | Spring Boot handled the business logic and provided the REST API. | It waited for MySQL to pass its health check. We kept port `8080` internal to the Docker network. |
| `web` | Nginx served the React frontend and forwarded API requests to the backend. | The store was available on port `80`. Nginx had read-only access to the uploaded files. |
| `vector` | Vector collected logs only from `web`. | We gave the container direct access to the Docker socket. The same container also ran a Telnet server for the experiment. |

[How the ports, volumes and permissions worked in Compose](docs/compose.md)

## Escape to Host

When I first heard the term [Escape to Host (T1611)](https://attack.mitre.org/techniques/T1611/), I expected to end up in a shell running directly on the host. In our experiment, we still had a shell inside a container.

So what exactly did we escape from? A container normally has its own view of the file system. An escape occurs when an attacker gets past that isolation and gains access to resources on the host that should be out of reach.

### Why was this possible?

The [Docker daemon](https://docs.docker.com/engine/security/#docker-daemon-attack-surface) manages containers on the host. Vector needed to communicate with it to read the Nginx logs. We provided that connection by sharing the host's Docker socket, `/var/run/docker.sock`, with the `vector` container.

In `vector.yaml`, we told Vector to collect logs only from `sklep_web`. **This setting controlled which logs Vector read. It didn't restrict access to the Docker API.**

The `dev` account inside the container could use the same socket. It was a non-root account (UID `1000`), but the daemon ran as `root` on the host. The daemon used its own privileges to carry out the requests it accepted.

## What happened during the test?

The attacker used [Bettercap](https://github.com/bettercap/bettercap), an open-source tool, for ARP poisoning and network sniffing. Since Telnet sent the login details in plain text, the attacker could read the credentials for the `dev` account.

We logged in as `dev`. Notice the Alpine Linux welcome message below. All three virtual machines ran Debian, but our session was inside the Alpine-based `vector` container.

![The dev account logged in to the Alpine Linux environment inside the Vector container.](img/vector-session.png)

The daemon accepted a request from `dev` to create another container with access to the host's file system. A directory called `/root` can exist in a container as well. How could we tell whose files we were looking at?

![The directory listing shows the host root directory, the administrator's files and the Docker host user's home directory.](img/host-directories.png)

In the last line, we recognised the `pcyb` directory we had created in the home folder of the `docker_host` user. We could also list the contents of the host's `/root` directory and read the store's `compose.yaml`. The file contained the MySQL passwords in plain text. We had access to all of this without logging in to an account on the host.

## What did we need to fix?

What surprised me most was that we found the database credentials through a service that had no reason to communicate with MySQL. We didn't need to exploit a bug in Docker or Vector. We had given the logging container permission to do far more than read logs.

Our first goal for the defensive phase was to restrict access to `docker.sock`. **Vector still had to receive Nginx logs, and the same request to create a container had to fail.** We also needed to replace Telnet and remove the database passwords from `compose.yaml`.

For the next part of the project, I plan to use **HashiCorp Vault** to manage database credentials. I also want to migrate the store to **Kubernetes** and learn how to control traffic with NetworkPolicy, manage API permissions with RBAC and keep logs after a Pod is gone.

[What we tested in the course and what I plan to build next](docs/defense.md)
