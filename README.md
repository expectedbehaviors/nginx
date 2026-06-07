# NGINX Ingress Controller

Helm chart wrapping the [Kubernetes ingress-nginx](https://github.com/kubernetes/ingress-nginx) controller for the homelab. Provides a single, default ingress class with TLS, global OIDC auth, and optional IP-based bypass. **Managed by Argo CD** — the application is synced from git; no manual `helm install`/`upgrade` required.

---

## 📦 Chart contents

| Component | Description |
|-----------|-------------|
| **Ingress controller** | Kubernetes NGINX Ingress Controller (ingress-nginx). Serves ingress resources and TLS termination. |

---

## 🙏 Credits

| Upstream | Repo / author |
|----------|----------------|
| **Kubernetes ingress-nginx** | [kubernetes/ingress-nginx](https://github.com/kubernetes/ingress-nginx) (Kubernetes org) |
| **Helm chart** | [ingress-nginx chart](https://github.com/kubernetes/ingress-nginx/tree/main/charts/ingress-nginx) |

---

## 📚 Upstream documentation

| Resource | Link | Description |
|----------|------|-------------|
| **Ingress NGINX docs** | [ingress-nginx docs](https://kubernetes.github.io/ingress-nginx/) | Deployment, configuration, annotations |
| **Configuration** | [ConfigMap and annotations](https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/) | Nginx config and ingress annotations |
| **Helm chart** | [ingress-nginx Helm](https://github.com/kubernetes/ingress-nginx/tree/main/charts/ingress-nginx) | Values and parameters |

---

## Features

- **Default ingress class** with TLS 1.3 and a default wildcard certificate (cert-manager).
- **Global external auth** via oauth2-proxy; unauthenticated requests are redirected to the IdP. Bypass per-ingress with annotations where needed.
- **Local network bypass** — requests from a configured CIDR (e.g. `172.28.254.0/24`) skip auth; all others go through OIDC.
- **Security hardening** — CSP `frame-ancestors`, HSTS (including preload), `X-Content-Type-Options`, `Referrer-Policy`, and stripping of `X-Powered-By` / `Server` from upstream responses.

## Requirements

- cert-manager and a ClusterIssuer (e.g. Let's Encrypt) for the default TLS cert.
- oauth2-proxy deployed and reachable at the URL set in `global-auth-url` / `global-auth-signin`.
- PureLB (or equivalent) if using the chart's service annotations; adjust `proxy-real-ip-cidr` to match your load balancer so client IP is correct for the bypass allowlist.

## Configuration

Key values live in `values.yaml` under `nginx.controller`:

| Area | What to set |
|------|-------------|
| **Default cert** | `extraArgs.default-ssl-certificate` (e.g. `cert-manager/expectedbehaviors.com-tls`). |
| **Global auth** | `config.enable-global-auth`, `global-auth-url`, `global-auth-signin`, and optionally `global-auth-response-headers`. |
| **IP bypass** | `config.server-snippet` (allow/deny) and `config.proxy-real-ip-cidr` so `$remote_addr` is the real client. |
| **Security headers** | `addHeaders` and `config` (e.g. `hide-headers`, `hsts-preload`). |

To disable global auth for a specific Ingress, use the annotation `nginx.ingress.kubernetes.io/enable-global-auth: "false"` or override with `auth-url` / `auth-signin`.

## 🚀 Argo CD

This chart is intended to be deployed as an Argo CD Application (Helm, from this repo). Sync is driven by Argo CD; changes to `values.yaml` or `Chart.yaml` in git are applied on sync (or auto-sync if enabled).

- **Changing config:** Edit `values.yaml` (and/or app-specific values in Argo CD), commit and push. Argo CD will sync and upgrade the release.
- **Upgrading the ingress-nginx chart:** Bump the `ingress-nginx` dependency version in `Chart.yaml`, run `helm dependency update` in this repo, commit the updated `Chart.lock` and any `charts/` changes, then push. Argo CD will apply the new version on sync.
