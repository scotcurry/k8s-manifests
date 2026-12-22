# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview
These are plain Kubernetes YAML manifests for the single-node MicroK8s cluster at `ubuntu-microk8s.curryware.org`.
The remote is `github.com/scotcurry/k8s-manifests`, and the default branch is `main`. There is no Helm chart,
Kustomize or templating. Each file is applied as is.

## Deployment Model (GitOps)
- Argo CD watches this repo and syncs the cluster from it. The Argo CD `Application` definitions are **not** in this
  repo. The `argocd/` folder only holds Argo CD's own ingress, TLS and config.
- Each service repo's GitHub Actions build bumps the image tag here automatically, so most commits look like
  `Committed <file-or-service> <timestamp> - Short SHA: <sha>`. Pull before editing (`git pull origin main`) to
  avoid conflicts with these CI commits.
- A deployment's image tag and its `tags.datadoghq.com/version` labels must match. CI updates both, and a manual
  bump must update all three places: the image, the Deployment labels and the pod template labels.

## Layout
| Folder | Contents |
|---|---|
| `curryware-fantasy/` | App workloads in the `curryware` namespace: yahoo-api (8087), java-api-server (8080), kafka-go-processor (no Service), front-end (Next.js, Service 80 → 3000), the `curryware-nflverse-stats` CronJob, the `curryware-available-players-838859`/`-523652` CronJobs (same image), and the `curryware-draft-analysis-838859`/`-523652` CronJobs (`curlimages/curl`, Tuesdays in season: the Yahoo API's `LoadDraftResults` then `LoadPlayerWeekPoints`; the game and league ids change each season) |
| `traefik-ingress/` | Traefik itself is the MicroK8s addon's Helm release `traefik` (chart traefik/traefik 39.0.8); its full values, including the HTTP→HTTPS redirect and JSON/access logging, are in `traefik-helm-values.yaml`. Change Traefik with `helm upgrade` using that file (command in its header), never `kubectl edit`. Gateway API ingress: `traefik` GatewayClass, `traefik-gateway` in namespace `ingress` (HTTP 8000, HTTPS 8443), the strip-prefix Middleware, and the cert-manager Let's Encrypt Issuer. There is no Certificate manifest: the gateway's `cert-manager.io/issuer` annotation makes cert-manager create and own the `ubuntu-microk8s-tls` Certificate. Don't add a second Certificate for that secret |
| `argocd/` | Argo CD namespace, HTTPRoute, TLS cert, and the `server.insecure` ConfigMap (TLS ends at the gateway) |
| `datadog/` | Datadog Operator and Helm setup (`deploy-ddagent.sh`, `ddagent-operator.yaml`, `helm-values.yaml`) and a host-agent config template |
| `postgresql/` | Old in-cluster Postgres (local PV at `/var/curryware-db`). The apps now use the external `postgres.curryware.org` |
| `additional-projects/` | Unrelated side projects and an old nginx IngressClass |

## Routing
External traffic reaches `https://ubuntu-microk8s.curryware.org` and goes through `traefik-gateway`, then an
HTTPRoute per service:
- `/cw_api/*` → `curryware-yahoo-api:8087`
- `/java/*` → `curryware-java-api-server-service:8080`
- `/argocd/*` → `argocd-server:80` (not stripped: `server.rootpath: /argocd` in `argocd-insecure-server-configmap.yaml`)
- `/` → `curryware-front-end:80`, the catch-all for anything the longer prefixes don't match

The `strip-cwapi-java-prefix` Middleware removes both `/cw_api` and `/java`. A new path prefix must be added to
that Middleware as well as to the HTTPRoute. Only namespaces labeled `shared-gateway-access: "true"` can attach
routes to the gateway.

Some older files (`argocd/curryware-argocd-ingress-controller.yaml`, the `ingressClassName: nginx` Issuers,
`additional-projects/curryware-nginx-ingress-class.yaml`) come from the nginx-ingress setup that came before Traefik.
Gateway API with Traefik is the current approach.

## Cluster DNS (CoreDNS)
`kafka.curryware.org` and `postgres.curryware.org` are LAN-only names (not in public DNS). CoreDNS forwards to the
node's upstream resolver, which serves those records only some of the time, so pods failed with "Name or service not
known": the Yahoo API dropped Kafka publishes (while still returning 200) and the available-players CronJobs failed
to reach Postgres. Since 2026-11-28/29 both names are pinned in the Corefile:
```
    hosts {
      192.168.11.182 kafka.curryware.org
      192.168.11.183 postgres.curryware.org
      fallthrough
    }
```
- This lives only in the cluster (ConfigMap `coredns` in `kube-system`, from the MicroK8s `dns` addon). It is
  **not** managed by Argo CD or this repo, and disabling/re-enabling the addon or a MicroK8s upgrade can reset it.
  After either, check `kubectl -n kube-system get configmap coredns -o jsonpath='{.data.Corefile}'` and re-add the
  block after `ready` with `kubectl -n kube-system edit configmap coredns`. The `reload` plugin applies it within
  about a minute (CoreDNS logs `Reloading complete`).
- The IPs are hard-coded. If the Kafka or Postgres machine gets a new address, update the block, and keep DHCP
  reservations for both on the router.
- To verify, resolve from a throwaway pod, e.g.
  `kubectl -n default run dns-probe --rm -it --image=busybox:1.37 --restart=Never -- nslookup kafka.curryware.org`.

## Secrets
`*secrets*` files are gitignored and must never be committed. They are applied to the cluster by hand. Workloads
read the Postgres login from the `curryware-postgres-secrets` Secret (`postgres-username`, `postgres-password`).
Non-secret DB settings are set inline: `POSTGRES_SERVER=postgres.curryware.org`, `POSTGRES_PORT=5432`,
`POSTGRES_DATABASE=currywarefantasy`. The nflverse CronJob is different: it uses `POSTGRES_HOST`/`POSTGRES_USER`
and also pulls in a `curryware-postgres` Secret through `envFrom`.

## Datadog Conventions
All workloads use Datadog single-step instrumentation through the admission controller, so no tracer is built into
the images:
- Pod label `admission.datadoghq.com/enabled: "true"`. Pin the tracer version with an
  `admission.datadoghq.com/<lang>-lib.version` annotation (java, dotnet, js).
- Unified service tags `tags.datadoghq.com/{env,service,version}` go on both the Deployment and the pod template.
- The common `DD_*` env vars are `DD_LOGS_INJECTION`, `DD_RUNTIME_METRICS_ENABLED`, `DD_APPSEC_ENABLED`, and
  `DD_DATA_STREAMS_ENABLED` for the Kafka producer and consumer.
- The Go processor sends traces over the UDS socket at `/var/run/datadog/apm.socket`, mounted from the host.

## Commands
```bash
kubectl apply --dry-run=server -f <file>.yaml   # validate against the cluster's API (catches bad apiVersion/kind)
kubectl diff -f <file>.yaml                     # see what a change would do before Argo CD syncs it
kubectl apply -f <file>.yaml                    # apply by hand (secrets, or resources Argo CD does not manage)
```
