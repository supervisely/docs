# Internal Addresses

Supervisely reads files by the links you add, connects to the storages of your teams, sends webhooks and opens apps on your Kubernetes agents. By default it does this only at public addresses. If some of these servers are in your own network, list them in `ALLOWED_INTERNAL_ADDRESSES`.

### What needs an entry

| Needs an entry when it is in your network | Works without an entry |
| --- | --- |
| Links to files (`http://` and `https://`) | The storage of the instance (`STORAGE_ENDPOINT`) |
| Storages connected by a team | Storages connected by an administrator for the whole instance, `remote_links.yml` |
| Webhooks | LDAP and OpenID servers |
| App posters and apps from your own GitLab server | Docker registries from `DOCKER_REGISTRY` |
| Kubernetes agents of teams: the cluster API and the ingress address | Kubernetes agents of the administrators' team, all Docker agents |
| Other Docker registries used by plugins | The instance's own address (`SERVER_ADDRESS`) |

### Format

A comma-separated list. An entry without a port allows every port.

| Entry | Allows |
| --- | --- |
| `minio.example.com` | this host, exactly as it is written in the link |
| `minio.example.com:9000` | this host on port 9000 |
| `10.1.2.3` | one address |
| `10.1.0.0/16` | a network |
| `10.1.0.0/16:9000` | a network on port 9000 |
| `[fd12:3456::/48]:9000` | an IPv6 network on port 9000 |

Wildcards are not supported. `localhost`, `127.0.0.0/8` and `169.254.0.0/16` can not be allowed. If an entry is wrong, the services do not start, and their log names the entry.

Teams connect Google Cloud with a service account key or a user's login (`authorized_user`); to let them use other credentials, such as workload identity federation, set `TEAM_GOOGLE_CREDENTIALS=any`.

### Find what you use

Before you update, run the new version of the `api` image next to the running one. The command only reads the database and prints the hosts that need an entry:

```bash
cd `sudo supervisely where`
DEPLOYMENT_TAG=<new tag> docker compose run --rm --no-deps -T api sly-admin addresses check
```

After an update, run it in the running container:

```bash
docker compose exec -T api sly-admin addresses check
```

It reads the newest links first, for at most 5 minutes. If the answer has `"complete": false`, run it again with more seconds, for example `sly-admin addresses check 3600`.

### Set the list

**Docker Compose.** Add the variable to the `.env` file and deploy the change with `sudo supervisely up -d`:

```bash
ALLOWED_INTERNAL_ADDRESSES=minio.example.com:9000,10.1.0.0/16
```

**Kubernetes.** Add it to your `values.yaml` and upgrade the release:

```yaml
options:
  allowedInternalAddresses: "minio.example.com:9000,10.1.0.0/16"
```

### With an HTTP proxy

These requests go through the [HTTP proxy](../http-proxy/README.md) as before, and `SLY_NO_PROXY` is respected. The proxy finds the address of a host itself, so Supervisely checks only what is written in the link: internal IP addresses and internal names, which are names without a dot and names in `.local`, `.internal` and `.svc`. List such names by name; a network entry does not cover them behind a proxy.

### If a link stops working

The error names the host and this setting. Add the host to the list and restart the services. If the link redirects to another internal host, the log of the `api` service names that host.
