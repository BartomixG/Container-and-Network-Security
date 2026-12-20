# From the course project to the next version of the store

[Back to the offensive phase](../README.md)

## What we tested during the course

At first, disconnecting the Docker socket from Vector seemed like the simplest solution. However, our log collector relied on the Docker API. Without a replacement, removing the socket would also stop Vector from receiving Nginx logs.

We decided to test both functions separately. We wanted to see a new Nginx log entry in Vector and a rejected request when the developer tried to create a container.

| Change | What we checked |
| --- | --- |
| Replaced Telnet with SSH | The developer could still log in, and the captured session no longer showed the commands in plain text. |
| Removed direct socket access from Vector and introduced Docker Socket Proxy | Vector continued receiving Nginx logs. The proxy rejected the request to create a container. |
| Moved the application to rootless Docker | The daemon ran under the unprivileged `sklep` account. We checked that the protected directories of `root` and `docker_host` were no longer accessible in the same test. |

The proxy limited which operations the client could request. Rootless Docker changed whose permissions the daemon used on the host. We still had to protect the store's own data because the same account managed the application containers.

These tests are documented in sections 15 and 17 of our PCYB report.

## What I plan to add

### HashiCorp Vault

I want to remove the database passwords from the Compose file and use [Vault's database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases) to issue short-lived MySQL credentials to the backend.

The part I want to test is what happens when those credentials expire. Can Spring Boot open a new connection with fresh credentials while the store is running? Can Vector collect logs without having access to the database credentials at all?

### Kubernetes

I plan to migrate the whole store to Kubernetes as a learning project. I want to repeat the same checks we used in Docker Compose and see which parts of the configuration I have to change.

| Area | Question I want to answer | How I plan to check it |
| --- | --- | --- |
| [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) | Can I make the backend the only application Pod allowed to reach MySQL? | With a network plugin that enforces policies, check that the backend can query MySQL while the frontend and log collector cannot connect to it. |
| [Role-based access control](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) | What permissions does the logging service account actually need? | Verify that log collection works and that the account cannot create Pods or read application Secrets through the Kubernetes API. |
| [Cluster-level logging](https://kubernetes.io/docs/concepts/cluster-administration/logging/) | Can I still find a request after Kubernetes replaces the web Pod? | Send a test request, replace the Pod and look up the original entry in a separate log store using its timestamp and Pod name. |

Vault and Kubernetes are planned extensions. The results in the offensive phase come from our Docker Compose lab.
