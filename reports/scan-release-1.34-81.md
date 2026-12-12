# Trivy Scan Report

<!-- scan-source-ref: refs/heads/release-1.34 -->
<!-- scan-source-desc: branch 'release-1.34' -->
<!-- suse-cvss-rescore: enabled -->
> Go binary CVE severities reflect SUSE's CVSS re-scoring where it differs from Trivy.

## Images Scanned

- `registry.rancher.com/rancher/hardened-kubernetes:v1.34.13-rke2r1-build20261029`
- `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261110`
- `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261110`
- `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r1-build20261110`
- `registry.rancher.com/rancher/hardened-etcd:v3.6.14-k3s3-build20261119`
- `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.1-build20261119`
- `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261110`
- `registry.rancher.com/rancher/klipper-helm:v0.14.0-build20261117`
- `registry.rancher.com/rancher/klipper-lb:v0.4.18`
- `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime7`
- `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime7`
- `registry.rancher.com/rancher/rke2-cloud-provider:v1.34-r2-build20261116`
- `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.0-build20261126`
- `registry.rancher.com/rancher/hardened-traefik:v3.7.20-build20261125`
- `registry.rancher.com/rancher/hardened-flannel:v0.28.11-build20261126`
- `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261126`
- `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261130`

## Runtime Image Tarball

- `/tmp/tmp.LKZQw59b9R/rke2/build/images/rke2-images.linux-amd64.tar`
- Source: built from source for branch 'release-1.34' (commit 0e14f88b)
- Source Link: https://github.com/rancher/rke2/commit/0e14f88b7dedd4c03cc87269de0052031ae8cc44

## Scan Results: `registry.rancher.com/rancher/hardened-kubernetes:v1.34.13-rke2r1-build20261029`

```text

usr/local/bin/kube-apiserver (gobinary)
=======================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘

usr/local/bin/kube-controller-manager (gobinary)
================================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘

usr/local/bin/kube-proxy (gobinary)
===================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘

usr/local/bin/kube-scheduler (gobinary)
=======================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘

usr/local/bin/kubectl (gobinary)
================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘

usr/local/bin/kubelet (gobinary)
================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261110`

```text

coredns (gobinary)
==================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                          Title                          │
├───────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │ HIGH     │ fixed  │ v1.19.1           │ 1.20.2        │ github.com/klauspost/compress/zstd: klauspost/compress: │
│                               │                 │          │        │                   │               │ Denial of Service via crafted zstd compressed input     │
│                               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-116591             │
└───────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261110`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r1-build20261110`

```text

node-cache (gobinary)
=====================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                          Title                          │
├───────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │ HIGH     │ fixed  │ v1.19.1           │ 1.20.2        │ github.com/klauspost/compress/zstd: klauspost/compress: │
│                               │                 │          │        │                   │               │ Denial of Service via crafted zstd compressed input     │
│                               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-116591             │
└───────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-etcd:v3.6.14-k3s3-build20261119`

```text

usr/local/bin/etcd (gobinary)
=============================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                          Title                          │
├───────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │ HIGH     │ fixed  │ v1.18.7           │ 1.20.2        │ github.com/klauspost/compress/zstd: klauspost/compress: │
│                               │                 │          │        │                   │               │ Denial of Service via crafted zstd compressed input     │
│                               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-116591             │
└───────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.1-build20261119`

```text

metrics-server (gobinary)
=========================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.0           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261110`

```text
```

## Scan Results: `registry.rancher.com/rancher/klipper-helm:v0.14.0-build20261117`

```text
```

## Scan Results: `registry.rancher.com/rancher/klipper-lb:v0.4.18`

```text
```

## Scan Results: `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime7`

```text

kube-webhook-certgen (gobinary)
===============================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.25.5           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime7`

```text
```

## Scan Results: `registry.rancher.com/rancher/rke2-cloud-provider:v1.34-r2-build20261116`

```text

usr/local/bin/rke2-cloud-provider (gobinary)
============================================
Total: 16 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 16, CRITICAL: 0)

┌──────────────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280  │ HIGH     │ fixed  │ v0.25.4           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                 │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress        │ CVE-2026-116591 │          │        │ v1.20.0           │ 1.20.2        │ github.com/klauspost/compress/zstd: klauspost/compress:      │
│                                      │                 │          │        │                   │               │ Denial of Service via crafted zstd compressed input          │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-116591                  │
├──────────────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/crypto                  │ CVE-2026-39828  │          │        │ v0.47.0           │ 0.52.0        │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh:            │
│                                      │                 │          │        │                   │               │ Unauthorized command execution via discarded SSH permissions │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-39828                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39829  │          │        │                   │               │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                                      │                 │          │        │                   │               │ Service via crafted public key with excessive parameters...  │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-39829                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39831  │          │        │                   │               │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Security   │
│                                      │                 │          │        │                   │               │ key bypass due to missing user presence check                │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-39831                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39832  │          │        │                   │               │ golang.org/x/crypto/ssh/agent:                               │
│                                      │                 │          │        │                   │               │ golang.org/x/crypto/ssh/agent: Security bypass due to        │
│                                      │                 │          │        │                   │               │ improper handling of key restrictions                        │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-39832                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39833  │          │        │                   │               │ golang.org/x/crypto/ssh/agent:                               │
│                                      │                 │          │        │                   │               │ golang.org/x/crypto/ssh/agent: Security bypass due to        │
│                                      │                 │          │        │                   │               │ unenforced key confirmation                                  │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-39833                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39834  │          │        │                   │               │ golang.org/x/crypto/ssh: golang: golang.org/x/crypto/ssh:    │
│                                      │                 │          │        │                   │               │ Denial of Service due to integer overflow in SSH...          │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-39834                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39835  │          │        │                   │               │ golang.org/x/crypto/ssh: golang: golang.org/x/crypto/ssh:    │
│                                      │                 │          │        │                   │               │ Denial of Service via crafted SSH certificate                │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-39835                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-42508  │          │        │                   │               │ golang.org/x/crypto/ssh/knownhosts: golang:                  │
│                                      │                 │          │        │                   │               │ golang.org/x/crypto/ssh/knownhosts: Revocation bypass via    │
│                                      │                 │          │        │                   │               │ unchecked SignatureKey                                       │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-42508                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-46595  │          │        │                   │               │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh:            │
│                                      │                 │          │        │                   │               │ Authorization bypass due to skipped source-address           │
│                                      │                 │          │        │                   │               │ validation                                                   │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-46595                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-46597  │          │        │                   │               │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                                      │                 │          │        │                   │               │ Service via crafted AES-GCM packet decoder inputs            │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-46597                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-46598  │          │        │                   │               │ golang.org/x/crypto/ssh/agent: golang:                       │
│                                      │                 │          │        │                   │               │ golang.org/x/crypto/ssh/agent: Denial of Service via         │
│                                      │                 │          │        │                   │               │ malformed input                                              │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-46598                   │
│                                      ├─────────────────┤          │        │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56854  │          │        │                   │ 0.55.0        │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh:            │
│                                      │                 │          │        │                   │               │ Authentication bypass due to unenforced source-address       │
│                                      │                 │          │        │                   │               │ restrictions                                                 │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-56854                   │
│                                      ├─────────────────┤          │        │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56855  │          │        │                   │ 0.56.0        │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                                      │                 │          │        │                   │               │ Service via crafted messages                                 │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-56855                   │
│                                      ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78662  │          │        │                   │               │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                                      │                 │          │        │                   │               │ Service via channel request flooding                         │
│                                      │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78662                   │
└──────────────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.0-build20261126`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-traefik:v3.7.20-build20261125`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-flannel:v0.28.11-build20261126`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261126`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261130`

```text
```

## Scan Results: Runtime Image Tarball: rke2-images.linux-amd64.tar

Source: built from source for branch 'release-1.34' (commit 0e14f88b)

Source Link: https://github.com/rancher/rke2/commit/0e14f88b7dedd4c03cc87269de0052031ae8cc44

```text

bin/containerd (gobinary)
=========================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬──────────────────────┬───────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │  Installed Version   │             Fixed Version             │                            Title                             │
├───────────────────────────────┼─────────────────┼──────────┼────────┼──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/docker/docker      │ CVE-2026-92542  │ HIGH     │ fixed  │ v27.3.1+incompatible │ 25.0.19-0.20260930191804-250d0dd1b699 │ github.com/moby/moby: Moby: Unauthorized traffic injection   │
│                               │                 │          │        │                      │                                       │ via forged VXLAN datagrams                                   │
│                               │                 │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92542                   │
├───────────────────────────────┼─────────────────┤          │        ├──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │          │        │ v1.18.5              │ 1.20.2                                │ github.com/klauspost/compress/zstd: klauspost/compress:      │
│                               │                 │          │        │                      │                                       │ Denial of Service via crafted zstd compressed input          │
│                               │                 │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-116591                  │
│                               ├─────────────────┤          │        │                      ├───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-63209  │          │        │                      │ 1.18.7                                │ github.com/klauspost/compress: klauspost/compress: Denial of │
│                               │                 │          │        │                      │                                       │ Service via integer overflow in dictionary processing        │
│                               │                 │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-63209                   │
├───────────────────────────────┼─────────────────┤          │        ├──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/text             │ CVE-2026-56851  │          │        │ v0.39.0              │ 0.41.0                                │ golang.org/x/text: golang.org/x/text: Denial of Service via  │
│                               │                 │          │        │                      │                                       │ out-of-bounds slice error in Nickname profile...             │
│                               │                 │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-56851                   │
├───────────────────────────────┼─────────────────┤          │        ├──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                        │ CVE-2026-97054  │          │        │ v1.26.10             │ 1.26.11, 1.27.4                       │ net/http: golang: net/http: Denial of Service via race       │
│                               │                 │          │        │                      │                                       │ condition when handling oversized...                         │
│                               │                 │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└───────────────────────────────┴─────────────────┴──────────┴────────┴──────────────────────┴───────────────────────────────────────┴──────────────────────────────────────────────────────────────┘

bin/containerd-shim-runc-v2 (gobinary)
======================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌───────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬─────────────────────────────────────────────────────────────┐
│      Library      │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                            │
├───────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ golang.org/x/text │ CVE-2026-56851 │ HIGH     │ fixed  │ v0.39.0           │ 0.41.0          │ golang.org/x/text: golang.org/x/text: Denial of Service via │
│                   │                │          │        │                   │                 │ out-of-bounds slice error in Nickname profile...            │
│                   │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56851                  │
├───────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ stdlib            │ CVE-2026-97054 │          │        │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race      │
│                   │                │          │        │                   │                 │ condition when handling oversized...                        │
│                   │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                  │
└───────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴─────────────────────────────────────────────────────────────┘

bin/crictl (gobinary)
=====================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────────────┬────────────────┬──────────┬────────┬──────────────────────┬───────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│         Library          │ Vulnerability  │ Severity │ Status │  Installed Version   │             Fixed Version             │                           Title                            │
├──────────────────────────┼────────────────┼──────────┼────────┼──────────────────────┼───────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ github.com/docker/docker │ CVE-2026-92542 │ HIGH     │ fixed  │ v27.1.1+incompatible │ 25.0.19-0.20260930191804-250d0dd1b699 │ github.com/moby/moby: Moby: Unauthorized traffic injection │
│                          │                │          │        │                      │                                       │ via forged VXLAN datagrams                                 │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92542                 │
├──────────────────────────┼────────────────┤          │        ├──────────────────────┼───────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ stdlib                   │ CVE-2026-97054 │          │        │ v1.26.10             │ 1.26.11, 1.27.4                       │ net/http: golang: net/http: Denial of Service via race     │
│                          │                │          │        │                      │                                       │ condition when handling oversized...                       │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-97054                 │
└──────────────────────────┴────────────────┴──────────┴────────┴──────────────────────┴───────────────────────────────────────┴────────────────────────────────────────────────────────────┘

bin/ctr (gobinary)
==================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├───────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │ HIGH     │ fixed  │ v1.18.5           │ 1.20.2          │ github.com/klauspost/compress/zstd: klauspost/compress:      │
│                               │                 │          │        │                   │                 │ Denial of Service via crafted zstd compressed input          │
│                               │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-116591                  │
│                               ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-63209  │          │        │                   │ 1.18.7          │ github.com/klauspost/compress: klauspost/compress: Denial of │
│                               │                 │          │        │                   │                 │ Service via integer overflow in dictionary processing        │
│                               │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-63209                   │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/text             │ CVE-2026-56851  │          │        │ v0.39.0           │ 0.41.0          │ golang.org/x/text: golang.org/x/text: Denial of Service via  │
│                               │                 │          │        │                   │                 │ out-of-bounds slice error in Nickname profile...             │
│                               │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56851                   │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                        │ CVE-2026-97054  │          │        │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race       │
│                               │                 │          │        │                   │                 │ condition when handling oversized...                         │
│                               │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└───────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

bin/kubectl (gobinary)
======================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘

bin/kubelet (gobinary)
======================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘
```

<!--OPTIONAL-START-->

## Optional Add-on Images (Not in Default Tarball)

> ⚠️ The images in this section are **not** part of the default RKE2 airgap tarball (`images-core` + `images-canal`). They ship with optional add-ons — Cilium, Calico, vSphere, Multus, and Harvester. Use the toggle above to show or hide them.

### Optional CVEs by Severity

| Severity | Count |
| --- | ---: |
| CRITICAL | 7 |
| HIGH | 338 |
| **Total** | **345** |

### Optional Images with CVEs (34)

| Image | CRITICAL | HIGH |
| --- | ---: | ---: |
| `registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.5` | 0 | 10 |
| `registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1794557904-dee711ff0e84b106edd0abcdd71961af1b870359` | 0 | 2 |
| `registry.rancher.com/rancher/mirrored-cilium-clustermesh-apiserver:v1.20.5` | 0 | 2 |
| `registry.rancher.com/rancher/mirrored-cilium-hubble-relay:v1.20.5` | 0 | 1 |
| `registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.6` | 0 | 4 |
| `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.6` | 0 | 12 |
| `registry.rancher.com/rancher/mirrored-cilium-operator-aws:v1.20.5` | 0 | 1 |
| `registry.rancher.com/rancher/mirrored-cilium-operator-azure:v1.20.5` | 0 | 1 |
| `registry.rancher.com/rancher/mirrored-cilium-operator-generic:v1.20.5` | 0 | 1 |
| `registry.rancher.com/rancher/mirrored-calico-operator:v1.42.6` | 0 | 14 |
| `registry.rancher.com/rancher/mirrored-calico-ctl:v3.32.2` | 1 | 16 |
| `registry.rancher.com/rancher/mirrored-calico-kube-controllers:v3.32.2` | 0 | 8 |
| `registry.rancher.com/rancher/mirrored-calico-typha:v3.32.2` | 0 | 5 |
| `registry.rancher.com/rancher/mirrored-calico-node:v3.32.2` | 2 | 21 |
| `registry.rancher.com/rancher/mirrored-calico-pod2daemon-flexvol:v3.32.2` | 0 | 9 |
| `registry.rancher.com/rancher/mirrored-calico-cni:v3.32.2` | 0 | 9 |
| `registry.rancher.com/rancher/mirrored-calico-apiserver:v3.32.2` | 0 | 5 |
| `registry.rancher.com/rancher/mirrored-calico-csi:v3.32.2` | 1 | 14 |
| `registry.rancher.com/rancher/mirrored-calico-node-driver-registrar:v3.32.2` | 1 | 16 |
| `registry.rancher.com/rancher/mirrored-calico-envoy-gateway:v3.32.2` | 1 | 22 |
| `registry.rancher.com/rancher/mirrored-calico-envoy-ratelimit:v3.32.2` | 1 | 16 |
| `registry.rancher.com/rancher/mirrored-calico-goldmane:v3.32.2` | 0 | 10 |
| `registry.rancher.com/rancher/mirrored-calico-whisker-backend:v3.32.2` | 0 | 5 |
| `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.34.0-build20261030` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.0-build20261111` | 0 | 4 |
| `registry.rancher.com/rancher/hardened-vsphere-csi-syncer:v3.8.0-build20261111` | 0 | 1 |
| `registry.rancher.com/rancher/hardened-csi-snapshotter:v8.6.0-build20261026` | 0 | 2 |
| `registry.rancher.com/rancher/harvester-cloud-provider:v0.2.10` | 0 | 2 |
| `registry.rancher.com/rancher/mirrored-kube-vip-kube-vip-iptables:v1.2.4` | 0 | 13 |
| `registry.rancher.com/rancher/mirrored-longhornio-csi-node-driver-registrar:v2.16.0-20260428` | 0 | 20 |
| `registry.rancher.com/rancher/mirrored-longhornio-csi-resizer:v2.1.0-20260428` | 0 | 23 |
| `registry.rancher.com/rancher/mirrored-longhornio-csi-provisioner:v5.3.0-20260428` | 0 | 22 |
| `registry.rancher.com/rancher/mirrored-longhornio-csi-attacher:v4.11.0-20260428` | 0 | 22 |
| `registry.rancher.com/rancher/mirrored-longhornio-csi-snapshotter:v8.5.0-20260428` | 0 | 23 |

### Images Scanned (Optional)

- `registry.rancher.com/rancher/mirrored-cilium-certgen:v0.4.14`
- `registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.5`
- `registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1794557904-dee711ff0e84b106edd0abcdd71961af1b870359`
- `registry.rancher.com/rancher/mirrored-cilium-clustermesh-apiserver:v1.20.5`
- `registry.rancher.com/rancher/mirrored-cilium-hubble-relay:v1.20.5`
- `registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.6`
- `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.6`
- `registry.rancher.com/rancher/mirrored-cilium-operator-aws:v1.20.5`
- `registry.rancher.com/rancher/mirrored-cilium-operator-azure:v1.20.5`
- `registry.rancher.com/rancher/mirrored-cilium-operator-generic:v1.20.5`
- `registry.rancher.com/rancher/mirrored-calico-operator:v1.42.6`
- `registry.rancher.com/rancher/mirrored-calico-ctl:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-kube-controllers:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-typha:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-node:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-pod2daemon-flexvol:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-cni:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-apiserver:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-csi:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-node-driver-registrar:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-envoy-gateway:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-envoy-proxy:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-envoy-ratelimit:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-goldmane:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-whisker:v3.32.2`
- `registry.rancher.com/rancher/mirrored-calico-whisker-backend:v3.32.2`
- `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.34.0-build20261030`
- `registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.0-build20261111`
- `registry.rancher.com/rancher/hardened-vsphere-csi-syncer:v3.8.0-build20261111`
- `registry.rancher.com/rancher/hardened-csi-node-driver-registrar:v2.14.0-build20261110`
- `registry.rancher.com/rancher/hardened-csi-resizer:v2.0.0-build20261110`
- `registry.rancher.com/rancher/hardened-livenessprobe:v2.17.0-build20261110`
- `registry.rancher.com/rancher/hardened-csi-attacher:v4.10.0-build20261110`
- `registry.rancher.com/rancher/hardened-csi-provisioner:v4.0.1-build20261110`
- `registry.rancher.com/rancher/hardened-csi-snapshotter:v8.6.0-build20261026`
- `registry.rancher.com/rancher/hardened-multus-cni:v4.3.2-build20261126`
- `registry.rancher.com/rancher/hardened-multus-thick:v4.3.2-build20261126`
- `registry.rancher.com/rancher/hardened-multus-dynamic-networks-controller:v0.3.9-build20261120`
- `registry.rancher.com/rancher/hardened-whereabouts:v0.9.4-build20261127`
- `registry.rancher.com/rancher/mirrored-library-busybox:1.38.0`
- `registry.rancher.com/rancher/harvester-cloud-provider:v0.2.10`
- `registry.rancher.com/rancher/mirrored-kube-vip-kube-vip-iptables:v1.2.4`
- `registry.rancher.com/rancher/harvester-csi-driver:v0.2.12`
- `registry.rancher.com/rancher/mirrored-longhornio-csi-node-driver-registrar:v2.16.0-20260428`
- `registry.rancher.com/rancher/mirrored-longhornio-csi-resizer:v2.1.0-20260428`
- `registry.rancher.com/rancher/mirrored-longhornio-csi-provisioner:v5.3.0-20260428`
- `registry.rancher.com/rancher/mirrored-longhornio-csi-attacher:v4.11.0-20260428`
- `registry.rancher.com/rancher/mirrored-longhornio-csi-snapshotter:v8.5.0-20260428`

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-certgen:v0.4.14`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.5`

```text

registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.5 (ubuntu 26.04)
==========================================================================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬─────────────────┬─────────────────────────────────────────────────────────┐
│         Library          │  Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                          Title                          │
├──────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼─────────────────┼─────────────────────────────────────────────────────────┤
│ libc-bin                 │ CVE-2026-136270 │ HIGH     │ fixed  │ 2.43-2ubuntu2.7   │ 2.43-2ubuntu2.8 │ glibc: Privilege escalation in AT_SECURE programs using │
│                          │                 │          │        │                   │                 │ OUTPUT_CHARSET environment variable                     │
│                          │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-136270             │
├──────────────────────────┤                 │          │        │                   │                 │                                                         │
│ libc-gconv-modules-extra │                 │          │        │                   │                 │                                                         │
│                          │                 │          │        │                   │                 │                                                         │
│                          │                 │          │        │                   │                 │                                                         │
├──────────────────────────┤                 │          │        │                   │                 │                                                         │
│ libc6                    │                 │          │        │                   │                 │                                                         │
│                          │                 │          │        │                   │                 │                                                         │
│                          │                 │          │        │                   │                 │                                                         │
└──────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴─────────────────┴─────────────────────────────────────────────────────────┘

opt/cni/bin/cilium-cni (gobinary)
=================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘

usr/bin/cilium-agent (gobinary)
===============================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘

usr/bin/cilium-bugtool (gobinary)
=================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘

usr/bin/cilium-dbg (gobinary)
=============================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘

usr/bin/cilium-envoy-bootstrap-locality (gobinary)
==================================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘

usr/bin/cilium-health (gobinary)
================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘

usr/bin/hubble (gobinary)
=========================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1794557904-dee711ff0e84b106edd0abcdd71961af1b870359`

```text

registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1794557904-dee711ff0e84b106edd0abcdd71961af1b870359 (ubuntu 24.04)
====================================================================================================================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────┬─────────────────┬──────────┬────────┬───────────────────┬──────────────────┬─────────────────────────────────────────────────────────┐
│ Library  │  Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version   │                          Title                          │
├──────────┼─────────────────┼──────────┼────────┼───────────────────┼──────────────────┼─────────────────────────────────────────────────────────┤
│ libc-bin │ CVE-2026-136270 │ HIGH     │ fixed  │ 2.39-0ubuntu8.12  │ 2.39-0ubuntu8.13 │ glibc: Privilege escalation in AT_SECURE programs using │
│          │                 │          │        │                   │                  │ OUTPUT_CHARSET environment variable                     │
│          │                 │          │        │                   │                  │ https://avd.aquasec.com/nvd/cve-2026-136270             │
├──────────┤                 │          │        │                   │                  │                                                         │
│ libc6    │                 │          │        │                   │                  │                                                         │
│          │                 │          │        │                   │                  │                                                         │
│          │                 │          │        │                   │                  │                                                         │
└──────────┴─────────────────┴──────────┴────────┴───────────────────┴──────────────────┴─────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-clustermesh-apiserver:v1.20.5`

```text

usr/bin/clustermesh-apiserver (gobinary)
========================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘

usr/bin/etcd (gobinary)
=======================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-relay:v1.20.5`

```text

usr/bin/hubble-relay (gobinary)
===============================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.6`

```text

registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.6 (alpine 3.24.1)
==============================================================================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│  Library   │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ musl       │ CVE-2026-107891 │ HIGH     │ fixed  │ 1.2.6-r2          │ 1.2.6-r3      │ musl: musl: Arbitrary code execution via integer overflow in │
│            │                 │          │        │                   │               │ regcomp                                                      │
│            │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-107891                  │
├────────────┤                 │          │        │                   │               │                                                              │
│ musl-utils │                 │          │        │                   │               │                                                              │
│            │                 │          │        │                   │               │                                                              │
│            │                 │          │        │                   │               │                                                              │
├────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ pcre2      │ CVE-2026-103111 │          │        │ 10.48-r0          │ 10.49-r0      │ pcre2: pcre2: Out-of-bounds write via crafted regular        │
│            │                 │          │        │                   │               │ expression                                                   │
│            │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-103111                  │
├────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ zlib       │ CVE-2026-85091  │          │        │ 1.3.2-r0          │ 1.3.2-r1      │ zlib: zlib: Heap buffer overflow in gz_vacate() allows       │
│            │                 │          │        │                   │               │ arbitrary code execution                                     │
│            │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85091                   │
└────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.6`

```text

usr/bin/backend (gobinary)
==========================
Total: 12 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 12, CRITICAL: 0)

┌──────────────────┬─────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │  Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────┼─────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-78659  │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0          │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                  │                 │          │        │                   │                 │ of Service via HTTP/2 trailer header memory...               │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78660  │          │        │                   │                 │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                  │                 │          │        │                   │                 │ response smuggling via malformed HTTP/2 framing headers...   │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78669  │          │        │                   │                 │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                  │                 │          │        │                   │                 │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                  │                 │          │        │                   │                 │ frames...                                                    │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├──────────────────┼─────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib           │ CVE-2026-111943 │          │        │ v1.27.1           │ 1.26.10, 1.27.3 │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                  │                 │          │        │                   │                 │ via untrusted intermediate certificates                      │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                  ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2  │ net/http: golang: golang: Cross-user response poisoning via  │
│                  │                 │          │        │                   │                 │ desynchronized HTTP CONNECT connections                      │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78659  │          │        │                   │                 │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                  │                 │          │        │                   │                 │ of Service via HTTP/2 trailer header memory...               │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78660  │          │        │                   │                 │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                  │                 │          │        │                   │                 │ response smuggling via malformed HTTP/2 framing headers...   │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78667  │          │        │                   │                 │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                  │                 │          │        │                   │                 │ Range headers                                                │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78669  │          │        │                   │                 │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                  │                 │          │        │                   │                 │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                  │                 │          │        │                   │                 │ frames...                                                    │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-94440  │          │        │                   │                 │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                  │                 │          │        │                   │                 │ Service via memory limit bypass in...                        │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97031  │          │        │                   │                 │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                  │                 │          │        │                   │                 │ multiple ECH outer extension references...                   │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                  ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race       │
│                  │                 │          │        │                   │                 │ condition when handling oversized...                         │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└──────────────────┴─────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-aws:v1.20.5`

```text

usr/bin/cilium-operator-aws (gobinary)
======================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-azure:v1.20.5`

```text

usr/bin/cilium-operator-azure (gobinary)
========================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-generic:v1.20.5`

```text

usr/bin/cilium-operator-generic (gobinary)
==========================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-operator:v1.42.6`

```text

usr/bin/operator (gobinary)
===========================
Total: 14 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 14, CRITICAL: 0)

┌─────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│       Library       │  Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/crypto │ CVE-2026-56855  │ HIGH     │ fixed  │ v0.55.0           │ 0.56.0          │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                     │                 │          │        │                   │                 │ Service via crafted messages                                 │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56855                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78662  │          │        │                   │                 │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                     │                 │          │        │                   │                 │ Service via channel request flooding                         │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78662                   │
├─────────────────────┼─────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net    │ CVE-2026-78659  │          │        │ v0.58.0           │ 0.60.0          │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                     │                 │          │        │                   │                 │ of Service via HTTP/2 trailer header memory...               │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78660  │          │        │                   │                 │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                     │                 │          │        │                   │                 │ response smuggling via malformed HTTP/2 framing headers...   │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78669  │          │        │                   │                 │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                     │                 │          │        │                   │                 │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                     │                 │          │        │                   │                 │ frames...                                                    │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├─────────────────────┼─────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib              │ CVE-2026-111943 │          │        │ v1.26.7           │ 1.26.10, 1.27.3 │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                     │                 │          │        │                   │                 │ via untrusted intermediate certificates                      │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                     ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2  │ net/http: golang: golang: Cross-user response poisoning via  │
│                     │                 │          │        │                   │                 │ desynchronized HTTP CONNECT connections                      │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78659  │          │        │                   │                 │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                     │                 │          │        │                   │                 │ of Service via HTTP/2 trailer header memory...               │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78660  │          │        │                   │                 │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                     │                 │          │        │                   │                 │ response smuggling via malformed HTTP/2 framing headers...   │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78667  │          │        │                   │                 │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                     │                 │          │        │                   │                 │ Range headers                                                │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78669  │          │        │                   │                 │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                     │                 │          │        │                   │                 │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                     │                 │          │        │                   │                 │ frames...                                                    │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-94440  │          │        │                   │                 │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                     │                 │          │        │                   │                 │ Service via memory limit bypass in...                        │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                     ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-97031  │          │        │                   │                 │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                     │                 │          │        │                   │                 │ multiple ECH outer extension references...                   │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                     ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race       │
│                     │                 │          │        │                   │                 │ condition when handling oversized...                         │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└─────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-ctl:v3.32.2`

```text

usr/bin/calicoctl (gobinary)
============================
Total: 17 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 16, CRITICAL: 1)

┌────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│        Library         │  Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                            Title                             │
├────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/crypto    │ CVE-2026-56855  │ HIGH     │ fixed  │ v0.55.0           │ 0.56.0                                                    │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                        │                 │          │        │                   │                                                           │ Service via crafted messages                                 │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56855                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78662  │          │        │                   │                                                           │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                        │                 │          │        │                   │                                                           │ Service via channel request flooding                         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78662                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659  │          │        │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├────────────────────────┼─────────────────┼──────────┤        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84303  │ CRITICAL │        │ v1.82.1           │ 1.83.1                                                    │ github.com/grpc/grpc-go: gRPC-Go: RBAC policy bypass and     │
│                        │                 │          │        │                   │                                                           │ validation evasion via mixed-case header matching...         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84303                   │
│                        ├─────────────────┼──────────┤        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84304  │ HIGH     │        │                   │                                                           │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                              │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445  │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                       │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                 │ CVE-2026-111943 │          │        │ v1.25.14          │ 1.26.10, 1.27.3                                           │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                        │                 │          │        │                   │                                                           │ via untrusted intermediate certificates                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2                                            │ net/http: golang: golang: Cross-user response poisoning via  │
│                        │                 │          │        │                   │                                                           │ desynchronized HTTP CONNECT connections                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659  │          │        │                   │                                                           │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78667  │          │        │                   │                                                           │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                        │                 │          │        │                   │                                                           │ Range headers                                                │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-94440  │          │        │                   │                                                           │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                        │                 │          │        │                   │                                                           │ Service via memory limit bypass in...                        │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97031  │          │        │                   │                                                           │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                        │                 │          │        │                   │                                                           │ multiple ECH outer extension references...                   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4                                           │ net/http: golang: net/http: Denial of Service via race       │
│                        │                 │          │        │                   │                                                           │ condition when handling oversized...                         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-kube-controllers:v3.32.2`

```text

usr/bin/kube-controllers (gobinary)
===================================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│        Library         │ Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                           Title                            │
├────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                        │                │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...             │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660 │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                        │                │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers... │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669 │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                        │                │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                        │                │          │        │                   │                                                           │ frames...                                                  │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
├────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84304 │          │        │ v1.82.1           │ 1.83.1                                                    │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                            │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                 │
│                        ├────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445 │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                     │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                 │
└────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────┘

usr/bin/wrapper (gobinary)
==========================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                           Title                            │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0        │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                  │                │          │        │                   │               │ of Service via HTTP/2 trailer header memory...             │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                  ├────────────────┤          │        │                   │               ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78660 │          │        │                   │               │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                  │                │          │        │                   │               │ response smuggling via malformed HTTP/2 framing headers... │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                  ├────────────────┤          │        │                   │               ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78669 │          │        │                   │               │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                  │                │          │        │                   │               │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                  │                │          │        │                   │               │ frames...                                                  │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-typha:v3.32.2`

```text

usr/bin/calico-typha (gobinary)
===============================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│        Library         │ Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                           Title                            │
├────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                        │                │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...             │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660 │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                        │                │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers... │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669 │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                        │                │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                        │                │          │        │                   │                                                           │ frames...                                                  │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
├────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84304 │          │        │ v1.82.1           │ 1.83.1                                                    │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                            │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                 │
│                        ├────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445 │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                     │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                 │
└────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-node:v3.32.2`

```text

registry.rancher.com/rancher/mirrored-calico-node:v3.32.2 (redhat 9.8)
======================================================================
Total: 6 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 1)

┌────────────────────────┬─────────────────┬──────────┬────────┬───────────────────────────┬───────────────────────────────┬──────────────────────────────────────────────────────────────┐
│        Library         │  Vulnerability  │ Severity │ Status │     Installed Version     │         Fixed Version         │                            Title                             │
├────────────────────────┼─────────────────┼──────────┼────────┼───────────────────────────┼───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ ca-certificates        │ CVE-2026-114406 │ CRITICAL │ fixed  │ 2025.2.80_v9.0.305-91.el9 │ 2026.2.92_v9.0.319-90.3.el9_8 │ ca-certificates: Distrust eMudhra intermediate CA            │
│                        │                 │          │        │                           │                               │ certificates due to security concerns                        │
│                        │                 │          │        │                           │                               │ https://avd.aquasec.com/nvd/cve-2026-114406                  │
├────────────────────────┼─────────────────┼──────────┤        ├───────────────────────────┼───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ glibc                  │ CVE-2026-136270 │ HIGH     │        │ 2.34-275.el9_8            │ 2.34-290.el9_9.2              │ glibc: Privilege escalation in AT_SECURE programs using      │
│                        │                 │          │        │                           │                               │ OUTPUT_CHARSET environment variable                          │
│                        │                 │          │        │                           │                               │ https://avd.aquasec.com/nvd/cve-2026-136270                  │
├────────────────────────┤                 │          │        │                           │                               │                                                              │
│ glibc-common           │                 │          │        │                           │                               │                                                              │
│                        │                 │          │        │                           │                               │                                                              │
│                        │                 │          │        │                           │                               │                                                              │
├────────────────────────┤                 │          │        │                           │                               │                                                              │
│ glibc-minimal-langpack │                 │          │        │                           │                               │                                                              │
│                        │                 │          │        │                           │                               │                                                              │
│                        │                 │          │        │                           │                               │                                                              │
├────────────────────────┼─────────────────┤          │        ├───────────────────────────┼───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ openssl-libs           │ CVE-2026-84782  │          │        │ 1:3.5.5-6.el9_8           │ 1:3.5.8-2.el9_8               │ openssl: compat-openssl: openssl: Information disclosure via │
│                        │                 │          │        │                           │                               │ DTLS handshake retransmission                                │
│                        │                 │          │        │                           │                               │ https://avd.aquasec.com/nvd/cve-2026-84782                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────────────┼───────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ util-linux-core        │ CVE-2026-53613  │          │        │ 2.37.4-25.el9             │ 2.37.4-28.el9_9               │ util-linux: TOCTOU in the mount program via ancestor         │
│                        │                 │          │        │                           │                               │ directory swap on target...                                  │
│                        │                 │          │        │                           │                               │ https://avd.aquasec.com/nvd/cve-2026-53613                   │
└────────────────────────┴─────────────────┴──────────┴────────┴───────────────────────────┴───────────────────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/calico-node (gobinary)
==============================
Total: 17 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 16, CRITICAL: 1)

┌────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│        Library         │  Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                            Title                             │
├────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/crypto    │ CVE-2026-56855  │ HIGH     │ fixed  │ v0.55.0           │ 0.56.0                                                    │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                        │                 │          │        │                   │                                                           │ Service via crafted messages                                 │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56855                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78662  │          │        │                   │                                                           │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                        │                 │          │        │                   │                                                           │ Service via channel request flooding                         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78662                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659  │          │        │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├────────────────────────┼─────────────────┼──────────┤        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84303  │ CRITICAL │        │ v1.82.1           │ 1.83.1                                                    │ github.com/grpc/grpc-go: gRPC-Go: RBAC policy bypass and     │
│                        │                 │          │        │                   │                                                           │ validation evasion via mixed-case header matching...         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84303                   │
│                        ├─────────────────┼──────────┤        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84304  │ HIGH     │        │                   │                                                           │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                              │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445  │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                       │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                 │ CVE-2026-111943 │          │        │ v1.25.14          │ 1.26.10, 1.27.3                                           │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                        │                 │          │        │                   │                                                           │ via untrusted intermediate certificates                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2                                            │ net/http: golang: golang: Cross-user response poisoning via  │
│                        │                 │          │        │                   │                                                           │ desynchronized HTTP CONNECT connections                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659  │          │        │                   │                                                           │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78667  │          │        │                   │                                                           │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                        │                 │          │        │                   │                                                           │ Range headers                                                │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-94440  │          │        │                   │                                                           │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                        │                 │          │        │                   │                                                           │ Service via memory limit bypass in...                        │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97031  │          │        │                   │                                                           │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                        │                 │          │        │                   │                                                           │ multiple ECH outer extension references...                   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4                                           │ net/http: golang: net/http: Denial of Service via race       │
│                        │                 │          │        │                   │                                                           │ condition when handling oversized...                         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-pod2daemon-flexvol:v3.32.2`

```text

usr/local/bin/flexvol (gobinary)
================================
Total: 9 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 9, CRITICAL: 0)

┌─────────┬─────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │  Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼─────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-111943 │ HIGH     │ fixed  │ v1.25.14          │ 1.26.10, 1.27.3 │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│         │                 │          │        │                   │                 │ via untrusted intermediate certificates                      │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│         ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2  │ net/http: golang: golang: Cross-user response poisoning via  │
│         │                 │          │        │                   │                 │ desynchronized HTTP CONNECT connections                      │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│         ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-78659  │          │        │                   │                 │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│         │                 │          │        │                   │                 │ of Service via HTTP/2 trailer header memory...               │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│         ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-78660  │          │        │                   │                 │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│         │                 │          │        │                   │                 │ response smuggling via malformed HTTP/2 framing headers...   │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│         ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-78667  │          │        │                   │                 │ net/http: golang: golang: Denial of Service via crafted HTTP │
│         │                 │          │        │                   │                 │ Range headers                                                │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│         ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-78669  │          │        │                   │                 │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│         │                 │          │        │                   │                 │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│         │                 │          │        │                   │                 │ frames...                                                    │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│         ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-94440  │          │        │                   │                 │ net/textproto: mime/multipart: golang: golang: Denial of     │
│         │                 │          │        │                   │                 │ Service via memory limit bypass in...                        │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│         ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97031  │          │        │                   │                 │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│         │                 │          │        │                   │                 │ multiple ECH outer extension references...                   │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│         ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race       │
│         │                 │          │        │                   │                 │ condition when handling oversized...                         │
│         │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└─────────┴─────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-cni:v3.32.2`

```text

opt/cni/bin/calico (gobinary)
=============================
Total: 6 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 6, CRITICAL: 0)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                           Title                            │
├───────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │ HIGH     │ fixed  │ v1.18.0           │ 1.20.2                                                    │ github.com/klauspost/compress/zstd: klauspost/compress:    │
│                               │                 │          │        │                   │                                                           │ Denial of Service via crafted zstd compressed input        │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-116591                │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net              │ CVE-2026-78659  │          │        │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                               │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...             │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                               ├─────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                               │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers... │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                               ├─────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                               │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                               │                 │          │        │                   │                                                           │ frames...                                                  │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc        │ CVE-2026-84304  │          │        │ v1.82.1           │ 1.83.1                                                    │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                               │                 │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                            │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                 │
│                               ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-84445  │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                               │                 │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                     │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                 │
└───────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────┘

opt/cni/bin/install (gobinary)
==============================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                           Title                            │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0        │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                  │                │          │        │                   │               │ of Service via HTTP/2 trailer header memory...             │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                  ├────────────────┤          │        │                   │               ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78660 │          │        │                   │               │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                  │                │          │        │                   │               │ response smuggling via malformed HTTP/2 framing headers... │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                  ├────────────────┤          │        │                   │               ├────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-78669 │          │        │                   │               │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                  │                │          │        │                   │               │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                  │                │          │        │                   │               │ frames...                                                  │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-apiserver:v3.32.2`

```text

code/apiserver (gobinary)
=========================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│        Library         │ Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                           Title                            │
├────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                        │                │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...             │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660 │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                        │                │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers... │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669 │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                        │                │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                        │                │          │        │                   │                                                           │ frames...                                                  │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
├────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84304 │          │        │ v1.82.1           │ 1.83.1                                                    │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                            │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                 │
│                        ├────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445 │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                     │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                 │
└────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-csi:v3.32.2`

```text

usr/bin/csi-driver (gobinary)
=============================
Total: 15 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 14, CRITICAL: 1)

┌────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│        Library         │  Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                            Title                             │
├────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659  │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├────────────────────────┼─────────────────┼──────────┤        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84303  │ CRITICAL │        │ v1.82.1           │ 1.83.1                                                    │ github.com/grpc/grpc-go: gRPC-Go: RBAC policy bypass and     │
│                        │                 │          │        │                   │                                                           │ validation evasion via mixed-case header matching...         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84303                   │
│                        ├─────────────────┼──────────┤        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84304  │ HIGH     │        │                   │                                                           │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                              │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445  │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                       │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                 │ CVE-2026-111943 │          │        │ v1.25.14          │ 1.26.10, 1.27.3                                           │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                        │                 │          │        │                   │                                                           │ via untrusted intermediate certificates                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2                                            │ net/http: golang: golang: Cross-user response poisoning via  │
│                        │                 │          │        │                   │                                                           │ desynchronized HTTP CONNECT connections                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659  │          │        │                   │                                                           │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78667  │          │        │                   │                                                           │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                        │                 │          │        │                   │                                                           │ Range headers                                                │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-94440  │          │        │                   │                                                           │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                        │                 │          │        │                   │                                                           │ Service via memory limit bypass in...                        │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97031  │          │        │                   │                                                           │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                        │                 │          │        │                   │                                                           │ multiple ECH outer extension references...                   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4                                           │ net/http: golang: net/http: Denial of Service via race       │
│                        │                 │          │        │                   │                                                           │ condition when handling oversized...                         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-node-driver-registrar:v3.32.2`

```text

usr/bin/node-driver-registrar (gobinary)
========================================
Total: 17 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 16, CRITICAL: 1)

┌────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│        Library         │  Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                            Title                             │
├────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-39821  │ HIGH     │ fixed  │ v0.56.0           │ 0.57.0                                                    │ golang.org/x/net/idna: golang: net/http:                     │
│                        │                 │          │        │                   │                                                           │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                        │                 │          │        │                   │                                                           │ Punycode label processing                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659  │          │        │                   │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/text      │ CVE-2026-56851  │          │        │ v0.39.0           │ 0.41.0                                                    │ golang.org/x/text: golang.org/x/text: Denial of Service via  │
│                        │                 │          │        │                   │                                                           │ out-of-bounds slice error in Nickname profile...             │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56851                   │
├────────────────────────┼─────────────────┼──────────┤        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84303  │ CRITICAL │        │ v1.82.1           │ 1.83.1                                                    │ github.com/grpc/grpc-go: gRPC-Go: RBAC policy bypass and     │
│                        │                 │          │        │                   │                                                           │ validation evasion via mixed-case header matching...         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84303                   │
│                        ├─────────────────┼──────────┤        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84304  │ HIGH     │        │                   │                                                           │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                              │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445  │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                       │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                 │ CVE-2026-111943 │          │        │ v1.25.14          │ 1.26.10, 1.27.3                                           │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                        │                 │          │        │                   │                                                           │ via untrusted intermediate certificates                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2                                            │ net/http: golang: golang: Cross-user response poisoning via  │
│                        │                 │          │        │                   │                                                           │ desynchronized HTTP CONNECT connections                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659  │          │        │                   │                                                           │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78667  │          │        │                   │                                                           │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                        │                 │          │        │                   │                                                           │ Range headers                                                │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-94440  │          │        │                   │                                                           │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                        │                 │          │        │                   │                                                           │ Service via memory limit bypass in...                        │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97031  │          │        │                   │                                                           │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                        │                 │          │        │                   │                                                           │ multiple ECH outer extension references...                   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4                                           │ net/http: golang: net/http: Denial of Service via race       │
│                        │                 │          │        │                   │                                                           │ condition when handling oversized...                         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-envoy-gateway:v3.32.2`

```text

usr/local/bin/envoy-gateway (gobinary)
======================================
Total: 23 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 22, CRITICAL: 1)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                            Title                             │
├───────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-jose/go-jose/v4 │ CVE-2026-116585 │ HIGH     │ fixed  │ v4.1.4            │ 4.1.5                                                     │ github.com/go-jose/go-jose: go-jose: Denial of Service via   │
│                               │                 │          │        │                   │                                                           │ empty ciphertext buffer during JWE decryption...             │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-116585                  │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-116586 │          │        │                   │                                                           │ github.com/go-jose/go-jose: go-jose: Denial of Service via   │
│                               │                 │          │        │                   │                                                           │ deeply nested JSON parsing                                   │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-116586                  │
│                               ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-116587 │          │        │                   │ 4.1.6                                                     │ github.com/go-jose/go-jose: go-jose: Denial of Service via   │
│                               │                 │          │        │                   │                                                           │ crafted RSA parameters in JWKs                               │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-116587                  │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │          │        │ v1.19.0           │ 1.20.2                                                    │ github.com/klauspost/compress/zstd: klauspost/compress:      │
│                               │                 │          │        │                   │                                                           │ Denial of Service via crafted zstd compressed input          │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-116591                  │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/crypto           │ CVE-2026-56854  │          │        │ v0.54.0           │ 0.55.0                                                    │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh:            │
│                               │                 │          │        │                   │                                                           │ Authentication bypass due to unenforced source-address       │
│                               │                 │          │        │                   │                                                           │ restrictions                                                 │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56854                   │
│                               ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-56855  │          │        │                   │ 0.56.0                                                    │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                               │                 │          │        │                   │                                                           │ Service via crafted messages                                 │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56855                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78662  │          │        │                   │                                                           │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of  │
│                               │                 │          │        │                   │                                                           │ Service via channel request flooding                         │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78662                   │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net              │ CVE-2026-78659  │          │        │ v0.57.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                               │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                               │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                               │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                               │                 │          │        │                   │                                                           │ frames...                                                    │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/text             │ CVE-2026-56851  │          │        │ v0.40.0           │ 0.41.0                                                    │ golang.org/x/text: golang.org/x/text: Denial of Service via  │
│                               │                 │          │        │                   │                                                           │ out-of-bounds slice error in Nickname profile...             │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56851                   │
├───────────────────────────────┼─────────────────┼──────────┤        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc        │ CVE-2026-84303  │ CRITICAL │        │ v1.82.1           │ 1.83.1                                                    │ github.com/grpc/grpc-go: gRPC-Go: RBAC policy bypass and     │
│                               │                 │          │        │                   │                                                           │ validation evasion via mixed-case header matching...         │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84303                   │
│                               ├─────────────────┼──────────┤        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-84304  │ HIGH     │        │                   │                                                           │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                               │                 │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                              │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                               ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-84445  │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                               │                 │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                       │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                   │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                        │ CVE-2026-111943 │          │        │ v1.26.6           │ 1.26.10, 1.27.3                                           │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                               │                 │          │        │                   │                                                           │ via untrusted intermediate certificates                      │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                               ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2                                            │ net/http: golang: golang: Cross-user response poisoning via  │
│                               │                 │          │        │                   │                                                           │ desynchronized HTTP CONNECT connections                      │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78659  │          │        │                   │                                                           │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                               │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                               │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78667  │          │        │                   │                                                           │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                               │                 │          │        │                   │                                                           │ Range headers                                                │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                               │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                               │                 │          │        │                   │                                                           │ frames...                                                    │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-94440  │          │        │                   │                                                           │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                               │                 │          │        │                   │                                                           │ Service via memory limit bypass in...                        │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                               ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-97031  │          │        │                   │                                                           │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                               │                 │          │        │                   │                                                           │ multiple ECH outer extension references...                   │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                               ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4                                           │ net/http: golang: net/http: Denial of Service via race       │
│                               │                 │          │        │                   │                                                           │ condition when handling oversized...                         │
│                               │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└───────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-envoy-proxy:v3.32.2`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-envoy-ratelimit:v3.32.2`

```text

bin/ratelimit (gobinary)
========================
Total: 17 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 16, CRITICAL: 1)

┌────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│        Library         │  Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                            Title                             │
├────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-39821  │ HIGH     │ fixed  │ v0.56.0           │ 0.57.0                                                    │ golang.org/x/net/idna: golang: net/http:                     │
│                        │                 │          │        │                   │                                                           │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                        │                 │          │        │                   │                                                           │ Punycode label processing                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659  │          │        │                   │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/text      │ CVE-2026-56851  │          │        │ v0.39.0           │ 0.41.0                                                    │ golang.org/x/text: golang.org/x/text: Denial of Service via  │
│                        │                 │          │        │                   │                                                           │ out-of-bounds slice error in Nickname profile...             │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56851                   │
├────────────────────────┼─────────────────┼──────────┤        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84303  │ CRITICAL │        │ v1.82.1           │ 1.83.1                                                    │ github.com/grpc/grpc-go: gRPC-Go: RBAC policy bypass and     │
│                        │                 │          │        │                   │                                                           │ validation evasion via mixed-case header matching...         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84303                   │
│                        ├─────────────────┼──────────┤        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84304  │ HIGH     │        │                   │                                                           │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                              │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445  │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                 │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                       │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                   │
├────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                 │ CVE-2026-111943 │          │        │ v1.26.6           │ 1.26.10, 1.27.3                                           │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                        │                 │          │        │                   │                                                           │ via untrusted intermediate certificates                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2                                            │ net/http: golang: golang: Cross-user response poisoning via  │
│                        │                 │          │        │                   │                                                           │ desynchronized HTTP CONNECT connections                      │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659  │          │        │                   │                                                           │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                 │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...               │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660  │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                 │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78667  │          │        │                   │                                                           │ net/http: golang: golang: Denial of Service via crafted HTTP │
│                        │                 │          │        │                   │                                                           │ Range headers                                                │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78667                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669  │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                 │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                 │          │        │                   │                                                           │ frames...                                                    │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-94440  │          │        │                   │                                                           │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                        │                 │          │        │                   │                                                           │ Service via memory limit bypass in...                        │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                        ├─────────────────┤          │        │                   │                                                           ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97031  │          │        │                   │                                                           │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                        │                 │          │        │                   │                                                           │ multiple ECH outer extension references...                   │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                        ├─────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4                                           │ net/http: golang: net/http: Denial of Service via race       │
│                        │                 │          │        │                   │                                                           │ condition when handling oversized...                         │
│                        │                 │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-goldmane:v3.32.2`

```text

goldmane (gobinary)
===================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│        Library         │ Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                           Title                            │
├────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                        │                │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...             │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660 │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                        │                │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers... │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669 │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                        │                │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                        │                │          │        │                   │                                                           │ frames...                                                  │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
├────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84304 │          │        │ v1.82.1           │ 1.83.1                                                    │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                            │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                 │
│                        ├────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445 │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                     │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                 │
└────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────┘

health (gobinary)
=================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│        Library         │ Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                           Title                            │
├────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                        │                │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...             │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660 │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                        │                │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers... │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669 │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                        │                │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                        │                │          │        │                   │                                                           │ frames...                                                  │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
├────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84304 │          │        │ v1.82.1           │ 1.83.1                                                    │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                            │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                 │
│                        ├────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445 │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                     │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                 │
└────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-whisker:v3.32.2`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-calico-whisker-backend:v3.32.2`

```text

whisker-backend (gobinary)
==========================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────────────────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│        Library         │ Vulnerability  │ Severity │ Status │ Installed Version │                       Fixed Version                       │                           Title                            │
├────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-78659 │ HIGH     │ fixed  │ v0.58.0           │ 0.60.0                                                    │ net/http: golang.org/x/net/http2: golang: net/http: Denial │
│                        │                │          │        │                   │                                                           │ of Service via HTTP/2 trailer header memory...             │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78659                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660 │          │        │                   │                                                           │ net/http: golang: golang.org/x/net/http2: net/http: HTTP   │
│                        │                │          │        │                   │                                                           │ response smuggling via malformed HTTP/2 framing headers... │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78660                 │
│                        ├────────────────┤          │        │                   │                                                           ├────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669 │          │        │                   │                                                           │ net/http: net/http/internal/http2: golang.org/x/net/http2: │
│                        │                │          │        │                   │                                                           │ net/http: Denial of Service via excessive HTTP/2 SETTINGS  │
│                        │                │          │        │                   │                                                           │ frames...                                                  │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-78669                 │
├────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84304 │          │        │ v1.82.1           │ 1.83.1                                                    │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │                                                           │ HTTP/2 DATA Frame Fragmentation                            │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84304                 │
│                        ├────────────────┤          │        │                   ├───────────────────────────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-84445 │          │        │                   │ 1.82.2, 1.83.2, 1.84.0-dev.0.20260825144003-d5a41119e0e3, │ google.golang.org/grpc: gRPC-Go: Denial of Service via     │
│                        │                │          │        │                   │ 1.85.0-dev.0.20260825072537-93e31b48545e                  │ malformed RPC requests                                     │
│                        │                │          │        │                   │                                                           │ https://avd.aquasec.com/nvd/cve-2026-84445                 │
└────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────────────────────────────────────────────────┴────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.34.0-build20261030`

```text

vsphere-cloud-controller-manager (gobinary)
===========================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌───────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬─────────────────────────────────────────────────────────────┐
│      Library      │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                            │
├───────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ golang.org/x/text │ CVE-2026-56851 │ HIGH     │ fixed  │ v0.39.0           │ 0.41.0          │ golang.org/x/text: golang.org/x/text: Denial of Service via │
│                   │                │          │        │                   │                 │ out-of-bounds slice error in Nickname profile...            │
│                   │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56851                  │
├───────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ stdlib            │ CVE-2026-97054 │          │        │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race      │
│                   │                │          │        │                   │                 │ condition when handling oversized...                        │
│                   │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                  │
└───────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.0-build20261111`

```text

registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.0-build20261111 (sles 16.0)
=========================================================================================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌───────────────────┬──────────────────────┬──────────┬────────┬────────────────────┬────────────────────┬────────────────────────────────────────┐
│      Library      │    Vulnerability     │ Severity │ Status │ Installed Version  │   Fixed Version    │                 Title                  │
├───────────────────┼──────────────────────┼──────────┼────────┼────────────────────┼────────────────────┼────────────────────────────────────────┤
│ libpython3_13-1_0 │ SUSE-SU-2026:25114-1 │ HIGH     │ fixed  │ 3.13.14-160000.2.1 │ 3.13.16-160000.1.1 │ Security update for python3, python313 │
├───────────────────┤                      │          │        │                    ├────────────────────┤                                        │
│ python3-base      │                      │          │        │                    │ 3.13.16-160000.3.1 │                                        │
├───────────────────┤                      │          │        │                    ├────────────────────┤                                        │
│ python313-base    │                      │          │        │                    │ 3.13.16-160000.1.1 │                                        │
└───────────────────┴──────────────────────┴──────────┴────────┴────────────────────┴────────────────────┴────────────────────────────────────────┘

vsphere-csi (gobinary)
======================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.25.5           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-vsphere-csi-syncer:v3.8.0-build20261111`

```text

syncer (gobinary)
=================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.25.5           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-node-driver-registrar:v2.14.0-build20261110`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-resizer:v2.0.0-build20261110`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-livenessprobe:v2.17.0-build20261110`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-attacher:v4.10.0-build20261110`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-provisioner:v4.0.1-build20261110`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-snapshotter:v8.6.0-build20261026`

```text

csi-snapshotter (gobinary)
==========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬─────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                            │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.0           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...           │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                  │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97054 │          │        │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race      │
│                                      │                │          │        │                   │                 │ condition when handling oversized...                        │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                  │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-multus-cni:v4.3.2-build20261126`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-multus-thick:v4.3.2-build20261126`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-multus-dynamic-networks-controller:v0.3.9-build20261120`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-whereabouts:v0.9.4-build20261127`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-library-busybox:1.38.0`

```text
```

## Scan Results: `registry.rancher.com/rancher/harvester-cloud-provider:v0.2.10`

```text

registry.rancher.com/rancher/harvester-cloud-provider:v0.2.10 (sles 16.1)
=========================================================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬──────────────────────┬──────────┬────────┬───────────────────┬─────────────────┬───────────────────────────┐
│ Library │    Vulnerability     │ Severity │ Status │ Installed Version │  Fixed Version  │           Title           │
├─────────┼──────────────────────┼──────────┼────────┼───────────────────┼─────────────────┼───────────────────────────┤
│ glibc   │ SUSE-SU-2026:24741-1 │ HIGH     │ fixed  │ 2.40-160100.3.1   │ 2.40-160100.4.1 │ Security update for glibc │
└─────────┴──────────────────────┴──────────┴────────┴───────────────────┴─────────────────┴───────────────────────────┘

usr/bin/harvester-cloud-provider (gobinary)
===========================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                         Title                          │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97054 │ HIGH     │ fixed  │ v1.26.10          │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race │
│         │                │          │        │                   │                 │ condition when handling oversized...                   │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054             │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-kube-vip-kube-vip-iptables:v1.2.4`

```text

kube-vip (gobinary)
===================
Total: 13 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 13, CRITICAL: 0)

┌─────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬─────────────────┬─────────────────────────────────────────────────────────────┐
│       Library       │  Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                            │
├─────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ golang.org/x/crypto │ CVE-2026-56855  │ HIGH     │ fixed  │ v0.55.0           │ 0.56.0          │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of │
│                     │                 │          │        │                   │                 │ Service via crafted messages                                │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56855                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78662  │          │        │                   │                 │ golang.org/x/crypto/ssh: golang.org/x/crypto/ssh: Denial of │
│                     │                 │          │        │                   │                 │ Service via channel request flooding                        │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78662                  │
├─────────────────────┼─────────────────┤          │        ├───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ golang.org/x/net    │ CVE-2026-78659  │          │        │ v0.58.0           │ 0.60.0          │ net/http: golang.org/x/net/http2: golang: net/http: Denial  │
│                     │                 │          │        │                   │                 │ of Service via HTTP/2 trailer header memory...              │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78659                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78660  │          │        │                   │                 │ net/http: golang: golang.org/x/net/http2: net/http: HTTP    │
│                     │                 │          │        │                   │                 │ response smuggling via malformed HTTP/2 framing headers...  │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78660                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78669  │          │        │                   │                 │ net/http: net/http/internal/http2: golang.org/x/net/http2:  │
│                     │                 │          │        │                   │                 │ net/http: Denial of Service via excessive HTTP/2 SETTINGS   │
│                     │                 │          │        │                   │                 │ frames...                                                   │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78669                  │
├─────────────────────┼─────────────────┤          │        ├───────────────────┼─────────────────┼─────────────────────────────────────────────────────────────┤
│ stdlib              │ CVE-2026-111943 │          │        │ v1.27.1           │ 1.26.10, 1.27.3 │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks │
│                     │                 │          │        │                   │                 │ via untrusted intermediate certificates                     │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-111943                 │
│                     ├─────────────────┤          │        │                   ├─────────────────┼─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-56866  │          │        │                   │ 1.26.9, 1.27.2  │ net/http: golang: golang: Cross-user response poisoning via │
│                     │                 │          │        │                   │                 │ desynchronized HTTP CONNECT connections                     │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-56866                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78659  │          │        │                   │                 │ net/http: golang.org/x/net/http2: golang: net/http: Denial  │
│                     │                 │          │        │                   │                 │ of Service via HTTP/2 trailer header memory...              │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78659                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78660  │          │        │                   │                 │ net/http: golang: golang.org/x/net/http2: net/http: HTTP    │
│                     │                 │          │        │                   │                 │ response smuggling via malformed HTTP/2 framing headers...  │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78660                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-78669  │          │        │                   │                 │ net/http: net/http/internal/http2: golang.org/x/net/http2:  │
│                     │                 │          │        │                   │                 │ net/http: Denial of Service via excessive HTTP/2 SETTINGS   │
│                     │                 │          │        │                   │                 │ frames...                                                   │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-78669                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-94440  │          │        │                   │                 │ net/textproto: mime/multipart: golang: golang: Denial of    │
│                     │                 │          │        │                   │                 │ Service via memory limit bypass in...                       │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-94440                  │
│                     ├─────────────────┤          │        │                   │                 ├─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-97031  │          │        │                   │                 │ crypto/tls: golang: crypto/tls: Denial of Service via       │
│                     │                 │          │        │                   │                 │ multiple ECH outer extension references...                  │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97031                  │
│                     ├─────────────────┤          │        │                   ├─────────────────┼─────────────────────────────────────────────────────────────┤
│                     │ CVE-2026-97054  │          │        │                   │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race      │
│                     │                 │          │        │                   │                 │ condition when handling oversized...                        │
│                     │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                  │
└─────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴─────────────────┴─────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/harvester-csi-driver:v0.2.12`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-longhornio-csi-node-driver-registrar:v2.16.0-20260428`

```text

csi-node-driver-registrar (gobinary)
====================================
Total: 20 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 20, CRITICAL: 0)

┌──────────────────────────┬─────────────────────┬──────────┬────────┬───────────────────┬──────────────────────────────┬──────────────────────────────────────────────────────────────┐
│         Library          │    Vulnerability    │ Severity │ Status │ Installed Version │        Fixed Version         │                            Title                             │
├──────────────────────────┼─────────────────────┼──────────┼────────┼───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ go.opentelemetry.io/otel │ CVE-2026-29181      │ HIGH     │ fixed  │ v1.40.0           │ 1.41.0                       │ github.com/open-telemetry/opentelemetry-go:                  │
│                          │                     │          │        │                   │                              │ OpenTelemetry-Go: Denial of Service via crafted multi-value  │
│                          │                     │          │        │                   │                              │ baggage headers                                              │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-29181                   │
├──────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net         │ CVE-2026-78659      │          │        │ v0.49.0           │ 0.60.0                       │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                          │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                          │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                          │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                          │                     │          │        │                   │                              │ frames...                                                    │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├──────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc   │ CVE-2026-84304      │          │        │ v1.79.3           │ 1.83.1                       │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                          │                     │          │        │                   │                              │ HTTP/2 DATA Frame Fragmentation                              │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ GHSA-hrxh-6v49-42gf │          │        │                   │ 1.82.1                       │ gRPC-Go: xDS RBAC and HTTP/2 Vulnerabilities                 │
│                          │                     │          │        │                   │                              │ https://github.com/advisories/GHSA-hrxh-6v49-42gf            │
├──────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                   │ CVE-2026-111943     │          │        │ v1.25.9           │ 1.26.10, 1.27.3              │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                          │                     │          │        │                   │                              │ via untrusted intermediate certificates                      │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-33814      │          │        │                   │ 1.25.10, 1.26.3              │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                          │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                          │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-33818      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ encoding/asn1: golang: Go encoding/asn1: Denial of Service   │
│                          │                     │          │        │                   │                              │ via excessive recursion in Unmarshal...                      │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33818                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-39821      │          │        │                   │                              │ golang.org/x/net/idna: golang: net/http:                     │
│                          │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                          │                     │          │        │                   │                              │ Punycode label processing                                    │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-39836      │          │        │                   │ 1.25.10, 1.26.3              │ net: golang: Go net package: Denial of Service via NUL byte  │
│                          │                     │          │        │                   │                              │ in...                                                        │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39836                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-56853      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ net/http: golang: Go net/http: Unencrypted HTTP/2            │
│                          │                     │          │        │                   │                              │ connections vulnerable to Denial of Service...               │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56853                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-56862      │          │        │                   │                              │ crypto/tls: golang: Golang crypto/tls: Denial of Service via │
│                          │                     │          │        │                   │                              │ indefinite KeyUpdate messages                                │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56862                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-56866      │          │        │                   │ 1.26.9, 1.27.2               │ net/http: golang: golang: Cross-user response poisoning via  │
│                          │                     │          │        │                   │                              │ desynchronized HTTP CONNECT connections                      │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78659      │          │        │                   │                              │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                          │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                          │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                          │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                          │                     │          │        │                   │                              │ frames...                                                    │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-94440      │          │        │                   │                              │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                          │                     │          │        │                   │                              │ Service via memory limit bypass in...                        │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-97031      │          │        │                   │                              │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                          │                     │          │        │                   │                              │ multiple ECH outer extension references...                   │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-97054      │          │        │                   │ 1.26.11, 1.27.4              │ net/http: golang: net/http: Denial of Service via race       │
│                          │                     │          │        │                   │                              │ condition when handling oversized...                         │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└──────────────────────────┴─────────────────────┴──────────┴────────┴───────────────────┴──────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-longhornio-csi-resizer:v2.1.0-20260428`

```text

csi-resizer (gobinary)
======================
Total: 23 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 23, CRITICAL: 0)

┌──────────────────────────────────────┬─────────────────────┬──────────┬────────┬───────────────────┬──────────────────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │    Vulnerability    │ Severity │ Status │ Installed Version │        Fixed Version         │                            Title                             │
├──────────────────────────────────────┼─────────────────────┼──────────┼────────┼───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280      │ HIGH     │ fixed  │ v0.25.4           │ 0.27.1                       │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                     │          │        │                   │                              │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-33814      │          │        │ v0.48.0           │ 0.53.0                       │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                                      │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                                      │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39821      │          │        │                   │ 0.57.0                       │ golang.org/x/net/idna: golang: net/http:                     │
│                                      │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                                      │                     │          │        │                   │                              │ Punycode label processing                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78659      │          │        │                   │ 0.60.0                       │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                                      │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                                      │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                                      │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                                      │                     │          │        │                   │                              │ frames...                                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├──────────────────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc               │ CVE-2026-84304      │          │        │ v1.79.3           │ 1.83.1                       │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                                      │                     │          │        │                   │                              │ HTTP/2 DATA Frame Fragmentation                              │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ GHSA-hrxh-6v49-42gf │          │        │                   │ 1.82.1                       │ gRPC-Go: xDS RBAC and HTTP/2 Vulnerabilities                 │
│                                      │                     │          │        │                   │                              │ https://github.com/advisories/GHSA-hrxh-6v49-42gf            │
├──────────────────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-111943     │          │        │ v1.25.9           │ 1.26.10, 1.27.3              │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                                      │                     │          │        │                   │                              │ via untrusted intermediate certificates                      │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-33814      │          │        │                   │ 1.25.10, 1.26.3              │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                                      │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                                      │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-33818      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ encoding/asn1: golang: Go encoding/asn1: Denial of Service   │
│                                      │                     │          │        │                   │                              │ via excessive recursion in Unmarshal...                      │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33818                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39821      │          │        │                   │                              │ golang.org/x/net/idna: golang: net/http:                     │
│                                      │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                                      │                     │          │        │                   │                              │ Punycode label processing                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-42499      │          │        │                   │ 1.25.10, 1.26.3              │ net/mail: golang: net/mail: Denial of Service via            │
│                                      │                     │          │        │                   │                              │ pathological email address parsing                           │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-42499                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56853      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ net/http: golang: Go net/http: Unencrypted HTTP/2            │
│                                      │                     │          │        │                   │                              │ connections vulnerable to Denial of Service...               │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56853                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56859      │          │        │                   │                              │ encoding/xml: golang: Go: Denial of Service via XML decoding │
│                                      │                     │          │        │                   │                              │ recursion depth issue...                                     │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56859                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56862      │          │        │                   │                              │ crypto/tls: golang: Golang crypto/tls: Denial of Service via │
│                                      │                     │          │        │                   │                              │ indefinite KeyUpdate messages                                │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56862                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56866      │          │        │                   │ 1.26.9, 1.27.2               │ net/http: golang: golang: Cross-user response poisoning via  │
│                                      │                     │          │        │                   │                              │ desynchronized HTTP CONNECT connections                      │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78659      │          │        │                   │                              │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                                      │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                                      │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                                      │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                                      │                     │          │        │                   │                              │ frames...                                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-94440      │          │        │                   │                              │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                                      │                     │          │        │                   │                              │ Service via memory limit bypass in...                        │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97031      │          │        │                   │                              │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                                      │                     │          │        │                   │                              │ multiple ECH outer extension references...                   │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97054      │          │        │                   │ 1.26.11, 1.27.4              │ net/http: golang: net/http: Denial of Service via race       │
│                                      │                     │          │        │                   │                              │ condition when handling oversized...                         │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└──────────────────────────────────────┴─────────────────────┴──────────┴────────┴───────────────────┴──────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-longhornio-csi-provisioner:v5.3.0-20260428`

```text

csi-provisioner (gobinary)
==========================
Total: 22 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 22, CRITICAL: 0)

┌──────────────────────────┬─────────────────────┬──────────┬────────┬───────────────────┬──────────────────────────────┬──────────────────────────────────────────────────────────────┐
│         Library          │    Vulnerability    │ Severity │ Status │ Installed Version │        Fixed Version         │                            Title                             │
├──────────────────────────┼─────────────────────┼──────────┼────────┼───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ go.opentelemetry.io/otel │ CVE-2026-29181      │ HIGH     │ fixed  │ v1.39.0           │ 1.41.0                       │ github.com/open-telemetry/opentelemetry-go:                  │
│                          │                     │          │        │                   │                              │ OpenTelemetry-Go: Denial of Service via crafted multi-value  │
│                          │                     │          │        │                   │                              │ baggage headers                                              │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-29181                   │
├──────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net         │ CVE-2026-33814      │          │        │ v0.48.0           │ 0.53.0                       │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                          │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                          │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-39821      │          │        │                   │ 0.57.0                       │ golang.org/x/net/idna: golang: net/http:                     │
│                          │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                          │                     │          │        │                   │                              │ Punycode label processing                                    │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78659      │          │        │                   │ 0.60.0                       │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                          │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                          │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                          │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                          │                     │          │        │                   │                              │ frames...                                                    │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├──────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc   │ CVE-2026-84304      │          │        │ v1.79.3           │ 1.83.1                       │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                          │                     │          │        │                   │                              │ HTTP/2 DATA Frame Fragmentation                              │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ GHSA-hrxh-6v49-42gf │          │        │                   │ 1.82.1                       │ gRPC-Go: xDS RBAC and HTTP/2 Vulnerabilities                 │
│                          │                     │          │        │                   │                              │ https://github.com/advisories/GHSA-hrxh-6v49-42gf            │
├──────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                   │ CVE-2026-111943     │          │        │ v1.25.9           │ 1.26.10, 1.27.3              │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                          │                     │          │        │                   │                              │ via untrusted intermediate certificates                      │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-33814      │          │        │                   │ 1.25.10, 1.26.3              │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                          │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                          │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-33818      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ encoding/asn1: golang: Go encoding/asn1: Denial of Service   │
│                          │                     │          │        │                   │                              │ via excessive recursion in Unmarshal...                      │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33818                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-39821      │          │        │                   │                              │ golang.org/x/net/idna: golang: net/http:                     │
│                          │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                          │                     │          │        │                   │                              │ Punycode label processing                                    │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-56853      │          │        │                   │                              │ net/http: golang: Go net/http: Unencrypted HTTP/2            │
│                          │                     │          │        │                   │                              │ connections vulnerable to Denial of Service...               │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56853                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-56859      │          │        │                   │                              │ encoding/xml: golang: Go: Denial of Service via XML decoding │
│                          │                     │          │        │                   │                              │ recursion depth issue...                                     │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56859                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-56862      │          │        │                   │                              │ crypto/tls: golang: Golang crypto/tls: Denial of Service via │
│                          │                     │          │        │                   │                              │ indefinite KeyUpdate messages                                │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56862                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-56866      │          │        │                   │ 1.26.9, 1.27.2               │ net/http: golang: golang: Cross-user response poisoning via  │
│                          │                     │          │        │                   │                              │ desynchronized HTTP CONNECT connections                      │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78659      │          │        │                   │                              │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                          │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                          │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                          │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                          │                     │          │        │                   │                              │ frames...                                                    │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-94440      │          │        │                   │                              │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                          │                     │          │        │                   │                              │ Service via memory limit bypass in...                        │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                          ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-97031      │          │        │                   │                              │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                          │                     │          │        │                   │                              │ multiple ECH outer extension references...                   │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                          ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-97054      │          │        │                   │ 1.26.11, 1.27.4              │ net/http: golang: net/http: Denial of Service via race       │
│                          │                     │          │        │                   │                              │ condition when handling oversized...                         │
│                          │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└──────────────────────────┴─────────────────────┴──────────┴────────┴───────────────────┴──────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-longhornio-csi-attacher:v4.11.0-20260428`

```text

csi-attacher (gobinary)
=======================
Total: 22 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 22, CRITICAL: 0)

┌────────────────────────┬─────────────────────┬──────────┬────────┬───────────────────┬──────────────────────────────┬──────────────────────────────────────────────────────────────┐
│        Library         │    Vulnerability    │ Severity │ Status │ Installed Version │        Fixed Version         │                            Title                             │
├────────────────────────┼─────────────────────┼──────────┼────────┼───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net       │ CVE-2026-33814      │ HIGH     │ fixed  │ v0.48.0           │ 0.53.0                       │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                        │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                        │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-39821      │          │        │                   │ 0.57.0                       │ golang.org/x/net/idna: golang: net/http:                     │
│                        │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                        │                     │          │        │                   │                              │ Punycode label processing                                    │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659      │          │        │                   │ 0.60.0                       │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                     │          │        │                   │                              │ frames...                                                    │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc │ CVE-2026-84304      │          │        │ v1.79.3           │ 1.83.1                       │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                        │                     │          │        │                   │                              │ HTTP/2 DATA Frame Fragmentation                              │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ GHSA-hrxh-6v49-42gf │          │        │                   │ 1.82.1                       │ gRPC-Go: xDS RBAC and HTTP/2 Vulnerabilities                 │
│                        │                     │          │        │                   │                              │ https://github.com/advisories/GHSA-hrxh-6v49-42gf            │
├────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                 │ CVE-2026-111943     │          │        │ v1.25.9           │ 1.26.10, 1.27.3              │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                        │                     │          │        │                   │                              │ via untrusted intermediate certificates                      │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-33814      │          │        │                   │ 1.25.10, 1.26.3              │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                        │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                        │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-33818      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ encoding/asn1: golang: Go encoding/asn1: Denial of Service   │
│                        │                     │          │        │                   │                              │ via excessive recursion in Unmarshal...                      │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33818                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-39821      │          │        │                   │                              │ golang.org/x/net/idna: golang: net/http:                     │
│                        │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                        │                     │          │        │                   │                              │ Punycode label processing                                    │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-42499      │          │        │                   │ 1.25.10, 1.26.3              │ net/mail: golang: net/mail: Denial of Service via            │
│                        │                     │          │        │                   │                              │ pathological email address parsing                           │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-42499                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56853      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ net/http: golang: Go net/http: Unencrypted HTTP/2            │
│                        │                     │          │        │                   │                              │ connections vulnerable to Denial of Service...               │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56853                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56859      │          │        │                   │                              │ encoding/xml: golang: Go: Denial of Service via XML decoding │
│                        │                     │          │        │                   │                              │ recursion depth issue...                                     │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56859                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56862      │          │        │                   │                              │ crypto/tls: golang: Golang crypto/tls: Denial of Service via │
│                        │                     │          │        │                   │                              │ indefinite KeyUpdate messages                                │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56862                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-56866      │          │        │                   │ 1.26.9, 1.27.2               │ net/http: golang: golang: Cross-user response poisoning via  │
│                        │                     │          │        │                   │                              │ desynchronized HTTP CONNECT connections                      │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78659      │          │        │                   │                              │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                        │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                        │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                        │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                        │                     │          │        │                   │                              │ frames...                                                    │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-94440      │          │        │                   │                              │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                        │                     │          │        │                   │                              │ Service via memory limit bypass in...                        │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                        ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97031      │          │        │                   │                              │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                        │                     │          │        │                   │                              │ multiple ECH outer extension references...                   │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                        ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                        │ CVE-2026-97054      │          │        │                   │ 1.26.11, 1.27.4              │ net/http: golang: net/http: Denial of Service via race       │
│                        │                     │          │        │                   │                              │ condition when handling oversized...                         │
│                        │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└────────────────────────┴─────────────────────┴──────────┴────────┴───────────────────┴──────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-longhornio-csi-snapshotter:v8.5.0-20260428`

```text

csi-snapshotter (gobinary)
==========================
Total: 23 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 23, CRITICAL: 0)

┌──────────────────────────────────────┬─────────────────────┬──────────┬────────┬───────────────────┬──────────────────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │    Vulnerability    │ Severity │ Status │ Installed Version │        Fixed Version         │                            Title                             │
├──────────────────────────────────────┼─────────────────────┼──────────┼────────┼───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280      │ HIGH     │ fixed  │ v0.25.4           │ 0.27.1                       │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                     │          │        │                   │                              │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-33814      │          │        │ v0.49.0           │ 0.53.0                       │ net/http/internal/http2: golang: golang.org/x/net: Go        │
│                                      │                     │          │        │                   │                              │ HTTP/2: Denial of Service via malformed                      │
│                                      │                     │          │        │                   │                              │ SETTINGS_MAX_FRAME_SIZE frame...                             │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33814                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39821      │          │        │                   │ 0.57.0                       │ golang.org/x/net/idna: golang: net/http:                     │
│                                      │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                                      │                     │          │        │                   │                              │ Punycode label processing                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78659      │          │        │                   │ 0.60.0                       │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                                      │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                                      │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                                      │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                                      │                     │          │        │                   │                              │ frames...                                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
├──────────────────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ google.golang.org/grpc               │ CVE-2026-84304      │          │        │ v1.79.3           │ 1.83.1                       │ google.golang.org/grpc: gRPC-Go: Denial of Service via       │
│                                      │                     │          │        │                   │                              │ HTTP/2 DATA Frame Fragmentation                              │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-84304                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ GHSA-hrxh-6v49-42gf │          │        │                   │ 1.82.1                       │ gRPC-Go: xDS RBAC and HTTP/2 Vulnerabilities                 │
│                                      │                     │          │        │                   │                              │ https://github.com/advisories/GHSA-hrxh-6v49-42gf            │
├──────────────────────────────────────┼─────────────────────┤          │        ├───────────────────┼──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-111943     │          │        │ v1.25.9           │ 1.26.10, 1.27.3              │ crypto/x509: golang: crypto/x509: Man-in-the-middle attacks  │
│                                      │                     │          │        │                   │                              │ via untrusted intermediate certificates                      │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-111943                  │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-33818      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ encoding/asn1: golang: Go encoding/asn1: Denial of Service   │
│                                      │                     │          │        │                   │                              │ via excessive recursion in Unmarshal...                      │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-33818                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39820      │          │        │                   │ 1.25.10, 1.26.3              │ net/mail: golang: Go net/mail: Denial of Service via crafted │
│                                      │                     │          │        │                   │                              │ email inputs                                                 │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39820                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-39821      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ golang.org/x/net/idna: golang: net/http:                     │
│                                      │                     │          │        │                   │                              │ golang.org/x/net/idna: Privilege escalation via incorrect    │
│                                      │                     │          │        │                   │                              │ Punycode label processing                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-39821                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-42499      │          │        │                   │ 1.25.10, 1.26.3              │ net/mail: golang: net/mail: Denial of Service via            │
│                                      │                     │          │        │                   │                              │ pathological email address parsing                           │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-42499                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56853      │          │        │                   │ 1.25.13, 1.26.6, 1.27.0-rc.3 │ net/http: golang: Go net/http: Unencrypted HTTP/2            │
│                                      │                     │          │        │                   │                              │ connections vulnerable to Denial of Service...               │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56853                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56859      │          │        │                   │                              │ encoding/xml: golang: Go: Denial of Service via XML decoding │
│                                      │                     │          │        │                   │                              │ recursion depth issue...                                     │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56859                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56862      │          │        │                   │                              │ crypto/tls: golang: Golang crypto/tls: Denial of Service via │
│                                      │                     │          │        │                   │                              │ indefinite KeyUpdate messages                                │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56862                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-56866      │          │        │                   │ 1.26.9, 1.27.2               │ net/http: golang: golang: Cross-user response poisoning via  │
│                                      │                     │          │        │                   │                              │ desynchronized HTTP CONNECT connections                      │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-56866                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78659      │          │        │                   │                              │ net/http: golang.org/x/net/http2: golang: net/http: Denial   │
│                                      │                     │          │        │                   │                              │ of Service via HTTP/2 trailer header memory...               │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78659                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78660      │          │        │                   │                              │ net/http: golang: golang.org/x/net/http2: net/http: HTTP     │
│                                      │                     │          │        │                   │                              │ response smuggling via malformed HTTP/2 framing headers...   │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78660                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-78669      │          │        │                   │                              │ net/http: net/http/internal/http2: golang.org/x/net/http2:   │
│                                      │                     │          │        │                   │                              │ net/http: Denial of Service via excessive HTTP/2 SETTINGS    │
│                                      │                     │          │        │                   │                              │ frames...                                                    │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-78669                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-94440      │          │        │                   │                              │ net/textproto: mime/multipart: golang: golang: Denial of     │
│                                      │                     │          │        │                   │                              │ Service via memory limit bypass in...                        │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-94440                   │
│                                      ├─────────────────────┤          │        │                   │                              ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97031      │          │        │                   │                              │ crypto/tls: golang: crypto/tls: Denial of Service via        │
│                                      │                     │          │        │                   │                              │ multiple ECH outer extension references...                   │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97031                   │
│                                      ├─────────────────────┤          │        │                   ├──────────────────────────────┼──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97054      │          │        │                   │ 1.26.11, 1.27.4              │ net/http: golang: net/http: Denial of Service via race       │
│                                      │                     │          │        │                   │                              │ condition when handling oversized...                         │
│                                      │                     │          │        │                   │                              │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└──────────────────────────────────────┴─────────────────────┴──────────┴────────┴───────────────────┴──────────────────────────────┴──────────────────────────────────────────────────────────────┘
```

<!--OPTIONAL-END-->

## Summary

### CVEs by Severity

| Severity | Count |
| --- | ---: |
| CRITICAL | 0 |
| HIGH | 42 |
| **Total** | **42** |

### Images with CVEs (8)

| Image | CRITICAL | HIGH |
| --- | ---: | ---: |
| `registry.rancher.com/rancher/hardened-kubernetes:v1.34.13-rke2r1-build20261029` | 0 | 6 |
| `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261110` | 0 | 1 |
| `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r1-build20261110` | 0 | 1 |
| `registry.rancher.com/rancher/hardened-etcd:v3.6.14-k3s3-build20261119` | 0 | 1 |
| `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.1-build20261119` | 0 | 1 |
| `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime7` | 0 | 1 |
| `registry.rancher.com/rancher/rke2-cloud-provider:v1.34-r2-build20261116` | 0 | 16 |
| `Runtime Image Tarball: rke2-images.linux-amd64.tar` | 0 | 15 |

### CVE-free Images (10)

- `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261110`
- `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261110`
- `registry.rancher.com/rancher/klipper-helm:v0.14.0-build20261117`
- `registry.rancher.com/rancher/klipper-lb:v0.4.18`
- `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime7`
- `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.0-build20261126`
- `registry.rancher.com/rancher/hardened-traefik:v3.7.20-build20261125`
- `registry.rancher.com/rancher/hardened-flannel:v0.28.11-build20261126`
- `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261126`
- `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261130`

