# NGINX Ingress Controller

Helm chart wrapping the [Kubernetes ingress-nginx](https://github.com/kubernetes/ingress-nginx) controller. Provides a default ingress class with TLS, optional global OIDC auth, and optional IP-based bypass.

## Features

- **Default ingress class** with TLS 1.3 and a default wildcard certificate (cert-manager).
- **Global external auth** via oauth2-proxy; unauthenticated requests redirect to the IdP. Bypass per-ingress with annotations where needed.
- **Local network bypass** — requests from configured private CIDRs can skip auth; all others go through OIDC.
- **Security hardening** — CSP `frame-ancestors`, HSTS (including preload), `X-Content-Type-Options`, `Referrer-Policy`, and stripping of `X-Powered-By` / `Server` from upstream responses.

## Requirements

- cert-manager and a ClusterIssuer (e.g. Let's Encrypt) for the default TLS cert.
- oauth2-proxy deployed and reachable at the URL set in `global-auth-url` / `global-auth-signin`.
- Load balancer (e.g. PureLB) if using service annotations; adjust `proxy-real-ip-cidr` to match your LB so client IP is correct for the bypass allowlist.

## Configuration

Key values live in `values.yaml` under `nginx.controller`:

| Area | What to set |
|------|-------------|
| **Default cert** | `extraArgs.default-ssl-certificate` (e.g. `cert-manager/example.com-tls`). |
| **Global auth** | `config.enable-global-auth`, `global-auth-url`, `global-auth-signin`, and optionally `global-auth-response-headers`. |
| **IP bypass** | `config.server-snippet` (allow/deny) and `config.proxy-real-ip-cidr` so `$remote_addr` is the real client. |
| **Security headers** | `addHeaders` and `config` (e.g. `hide-headers`, `hsts-preload`). |
| **Load balancer** | Override in your values: `service.annotations` (e.g. `purelb.io/addresses`, external-dns hostname). |

To disable global auth for a specific Ingress, use the annotation `nginx.ingress.kubernetes.io/enable-global-auth: "false"` or override with `auth-url` / `auth-signin`.

## Baseline values

This repo ships **placeholder values only** (`example.com`, generic private CIDRs). Override domain, auth URL, certificate, **PureLB/service annotations**, and IP-bypass settings in your private values repo or Argo CD Application.

## Upstream documentation

| Resource | Link |
|----------|------|
| Ingress NGINX docs | https://kubernetes.github.io/ingress-nginx/ |
| Configuration | https://kubernetes.github.io/ingress-nginx/user-guide/nginx-configuration/ |
| Helm chart | https://github.com/kubernetes/ingress-nginx/tree/main/charts/ingress-nginx |
