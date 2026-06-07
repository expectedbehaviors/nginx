# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

## [4.11.3] - Initial homelab chart

### Added

- **Wrapper chart for Kubernetes ingress-nginx** — Depends on [ingress-nginx](https://github.com/kubernetes/ingress-nginx) Helm chart 4.11.3. Single default ingress class for the homelab; deploy via Argo CD.
- **TLS** — Default wildcard certificate via cert-manager (set `extraArgs.default-ssl-certificate` to your cert-manager Certificate).
- **Global OIDC auth** — All ingress traffic goes through oauth2-proxy unless bypassed. Configure `global-auth-url`, `global-auth-signin`; use annotation `nginx.ingress.kubernetes.io/enable-global-auth: "false"` on individual Ingresses to skip auth.
- **Local network bypass** — `server-snippet` and `proxy-real-ip-cidr` so requests from a trusted CIDR (e.g. `172.28.254.0/24`) skip auth. Requires load balancer to set `X-Forwarded-For` and `proxy-real-ip-cidr` to match the LB CIDR.
- **Security headers** — HSTS (with preload), `X-Content-Type-Options`, `Referrer-Policy`, CSP `frame-ancestors`, and stripping of `X-Powered-By` / `Server`.
- **Reloader** — ConfigMap reload annotation so changes to nginx config trigger controller reload without manual restart.

### Requirements

- cert-manager and a ClusterIssuer (e.g. Let's Encrypt) for the default TLS cert.
- oauth2-proxy deployed and reachable at the URLs set in values.
- PureLB or equivalent; set `proxy-real-ip-cidr` to match your LB so client IP is correct for bypass allowlist.
