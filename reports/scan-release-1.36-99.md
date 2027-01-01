# Trivy Scan Report

<!-- scan-source-ref: refs/heads/release-1.36 -->
<!-- scan-source-desc: branch 'release-1.36' -->
<!-- suse-cvss-rescore: enabled -->
> Go binary CVE severities reflect SUSE's CVSS re-scoring where it differs from Trivy.

## Images Scanned

- `registry.rancher.com/rancher/hardened-kubernetes:v1.36.8-rke2r1-build20261209`
- `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261223`
- `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261222`
- `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r2-build20261211`
- `registry.rancher.com/rancher/hardened-etcd:v3.6.17-k3s1-build20261222`
- `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.2-build20261218`
- `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261229`
- `registry.rancher.com/rancher/klipper-helm:v0.14.3-build20261222`
- `registry.rancher.com/rancher/klipper-lb:v0.4.18`
- `registry.rancher.com/rancher/rke2-cloud-provider:v1.36-r3-build20261210`
- `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.1-build20261208`
- `registry.rancher.com/rancher/hardened-traefik:v3.8.1-build20261217`
- `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261217`
- `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-flannel:v0.29.0-build20261221`
- `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime9`
- `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime9`

## Runtime Image Tarball

- `/tmp/tmp.T4FZPQKEPC/rke2/build/images/rke2-images.linux-amd64.tar`
- Source: built from source for branch 'release-1.36' (commit 2b441baa)
- Source Link: https://github.com/rancher/rke2/commit/2b441baa0cc2e432cf41e722b4aa3fb80917697a

## Scan Results: `registry.rancher.com/rancher/hardened-kubernetes:v1.36.8-rke2r1-build20261209`

```text

usr/local/bin/kube-apiserver (gobinary)
=======================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/local/bin/kube-controller-manager (gobinary)
================================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/local/bin/kube-proxy (gobinary)
===================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/local/bin/kube-scheduler (gobinary)
=======================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/local/bin/kubectl (gobinary)
================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/local/bin/kubelet (gobinary)
================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261223`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261222`

```text

cluster-proportional-autoscaler (gobinary)
==========================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.60.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r2-build20261211`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-etcd:v3.6.17-k3s1-build20261222`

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

## Scan Results: `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.2-build20261218`

```text

metrics-server (gobinary)
=========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.60.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261229`

```text
```

## Scan Results: `registry.rancher.com/rancher/klipper-helm:v0.14.3-build20261222`

```text
```

## Scan Results: `registry.rancher.com/rancher/klipper-lb:v0.4.18`

```text
```

## Scan Results: `registry.rancher.com/rancher/rke2-cloud-provider:v1.36-r3-build20261210`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.1-build20261208`

```text

snapshot-controller (gobinary)
==============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.60.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-traefik:v3.8.1-build20261217`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261217`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-flannel:v0.29.0-build20261221`

```text
```

## Scan Results: `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime9`

```text
```

## Scan Results: `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime9`

```text
```

## Scan Results: Runtime Image Tarball: rke2-images.linux-amd64.tar

Source: built from source for branch 'release-1.36' (commit 2b441baa)

Source Link: https://github.com/rancher/rke2/commit/2b441baa0cc2e432cf41e722b4aa3fb80917697a

```text

bin/containerd (gobinary)
=========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────────────┬────────────────┬──────────┬──────────┬──────────────────────┬───────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│         Library          │ Vulnerability  │ Severity │  Status  │  Installed Version   │             Fixed Version             │                           Title                            │
├──────────────────────────┼────────────────┼──────────┼──────────┼──────────────────────┼───────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ github.com/docker/docker │ CVE-2026-92542 │ HIGH     │ fixed    │ v27.3.1+incompatible │ 25.0.19-0.20260930191804-250d0dd1b699 │ github.com/moby/moby: Moby: Unauthorized traffic injection │
│                          │                │          │          │                      │                                       │ via forged VXLAN datagrams                                 │
│                          │                │          │          │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92542                 │
│                          ├────────────────┤          ├──────────┤                      ├───────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-92543 │          │ affected │                      │                                       │ github.com/moby/moby: Docker Engine: Certificate           │
│                          │                │          │          │                      │                                       │ verification bypass via flawed registry DNS check          │
│                          │                │          │          │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92543                 │
└──────────────────────────┴────────────────┴──────────┴──────────┴──────────────────────┴───────────────────────────────────────┴────────────────────────────────────────────────────────────┘

bin/crictl (gobinary)
=====================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────────────┬────────────────┬──────────┬──────────┬──────────────────────┬───────────────────────────────────────┬────────────────────────────────────────────────────────────┐
│         Library          │ Vulnerability  │ Severity │  Status  │  Installed Version   │             Fixed Version             │                           Title                            │
├──────────────────────────┼────────────────┼──────────┼──────────┼──────────────────────┼───────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│ github.com/docker/docker │ CVE-2026-92542 │ HIGH     │ fixed    │ v27.1.1+incompatible │ 25.0.19-0.20260930191804-250d0dd1b699 │ github.com/moby/moby: Moby: Unauthorized traffic injection │
│                          │                │          │          │                      │                                       │ via forged VXLAN datagrams                                 │
│                          │                │          │          │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92542                 │
│                          ├────────────────┤          ├──────────┤                      ├───────────────────────────────────────┼────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-92543 │          │ affected │                      │                                       │ github.com/moby/moby: Docker Engine: Certificate           │
│                          │                │          │          │                      │                                       │ verification bypass via flawed registry DNS check          │
│                          │                │          │          │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92543                 │
└──────────────────────────┴────────────────┴──────────┴──────────┴──────────────────────┴───────────────────────────────────────┴────────────────────────────────────────────────────────────┘

bin/kubectl (gobinary)
======================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

bin/kubelet (gobinary)
======================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

<!--OPTIONAL-START-->

## Optional Add-on Images (Not in Default Tarball)

> ⚠️ The images in this section are **not** part of the default RKE2 airgap tarball (`images-core` + `images-canal`). They ship with optional add-ons — Cilium, Calico, vSphere, and Multus. Use the toggle above to show or hide them.

### Optional CVEs by Severity

| Severity | Count |
| --- | ---: |
| CRITICAL | 0 |
| HIGH | 67 |
| **Total** | **67** |

### Optional Images with CVEs (15)

| Image | CRITICAL | HIGH |
| --- | ---: | ---: |
| `registry.rancher.com/rancher/mirrored-cilium-certgen:v0.4.15` | 0 | 2 |
| `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.7` | 0 | 7 |
| `registry.rancher.com/rancher/hardened-calico-operator:v1.44.1-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.1-build20261208` | 0 | 3 |
| `registry.rancher.com/rancher/hardened-vsphere-csi-syncer:v3.8.1-build20261208` | 0 | 3 |
| `registry.rancher.com/rancher/hardened-csi-node-driver-registrar:v2.14.0-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-csi-resizer:v2.0.0-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-livenessprobe:v2.17.0-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-csi-attacher:v4.10.0-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-csi-provisioner:v4.0.1-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-csi-snapshotter:v8.7.1-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-multus-cni:v4.3.2-build20261208` | 0 | 6 |
| `registry.rancher.com/rancher/hardened-multus-thick:v4.3.2-build20261208` | 0 | 4 |
| `registry.rancher.com/rancher/hardened-multus-dynamic-networks-controller:v0.3.9-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261209` | 0 | 26 |

### Images Scanned (Optional)

- `registry.rancher.com/rancher/mirrored-cilium-certgen:v0.4.15`
- `registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.6`
- `registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1797429936-be3ad306cce229ce1db92133f22896ce20ebaae8`
- `registry.rancher.com/rancher/mirrored-cilium-clustermesh-apiserver:v1.20.6`
- `registry.rancher.com/rancher/mirrored-cilium-hubble-relay:v1.20.6`
- `registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.7`
- `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.7`
- `registry.rancher.com/rancher/mirrored-cilium-operator-aws:v1.20.6`
- `registry.rancher.com/rancher/mirrored-cilium-operator-azure:v1.20.6`
- `registry.rancher.com/rancher/mirrored-cilium-operator-generic:v1.20.6`
- `registry.rancher.com/rancher/hardened-calico-operator:v1.44.1-build20261208`
- `registry.rancher.com/rancher/hardened-calico-calico:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-calico-node:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-calico-envoy-gateway:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-calico-envoy-proxy:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-calico-envoy-ratelimit:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-calico-third-party-cni-plugins:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-calico-whisker:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.36.0-build20261211`
- `registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.1-build20261208`
- `registry.rancher.com/rancher/hardened-vsphere-csi-syncer:v3.8.1-build20261208`
- `registry.rancher.com/rancher/hardened-csi-node-driver-registrar:v2.14.0-build20261208`
- `registry.rancher.com/rancher/hardened-csi-resizer:v2.0.0-build20261208`
- `registry.rancher.com/rancher/hardened-livenessprobe:v2.17.0-build20261208`
- `registry.rancher.com/rancher/hardened-csi-attacher:v4.10.0-build20261208`
- `registry.rancher.com/rancher/hardened-csi-provisioner:v4.0.1-build20261208`
- `registry.rancher.com/rancher/hardened-csi-snapshotter:v8.7.1-build20261208`
- `registry.rancher.com/rancher/hardened-multus-cni:v4.3.2-build20261208`
- `registry.rancher.com/rancher/hardened-multus-thick:v4.3.2-build20261208`
- `registry.rancher.com/rancher/hardened-multus-dynamic-networks-controller:v0.3.9-build20261208`
- `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261209`
- `registry.rancher.com/rancher/hardened-whereabouts:v0.9.4-build20261211`
- `registry.rancher.com/rancher/mirrored-library-busybox:1.38.0`

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-certgen:v0.4.15`

```text

usr/bin/cilium-certgen (gobinary)
=================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.6`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1797429936-be3ad306cce229ce1db92133f22896ce20ebaae8`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-clustermesh-apiserver:v1.20.6`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-relay:v1.20.6`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.7`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.7`

```text

usr/bin/backend (gobinary)
==========================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │                 │ DNS label length in...                                       │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │                 │ trailers could ca...                                         │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib           │ CVE-2026-97044 │          │        │ v1.27.4           │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │                 │ DNS label length in...                                       │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │                 │ trailers could ca...                                         │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                  ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                  │                │          │        │                   │                 │ header could ...                                             │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                  ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                  │                │          │        │                   │                 │ file name ...                                                │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
│                  ├────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97050 │          │        │                   │ 1.27.5          │ When using the ReportErrorsWithLegacySemantics(true) option  │
│                  │                │          │        │                   │                 │ (always se ...                                               │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97050                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-aws:v1.20.6`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-azure:v1.20.6`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-generic:v1.20.6`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-operator:v1.44.1-build20261208`

```text

usr/local/bin/operator (gobinary)
=================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-calico:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-node:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-envoy-gateway:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-envoy-proxy:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-envoy-ratelimit:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-third-party-cni-plugins:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-whisker:v3.33.1-build20261228`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.36.0-build20261211`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.1-build20261208`

```text

vsphere-csi (gobinary)
======================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.25.5           │ 0.27.1        │ CVE-2026-85280 affecting package kubevirt-openvmm for        │
│                                      │                │          │        │                   │               │ versions less than 1.9.0-5                                   │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │               │ DNS label length in...                                       │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │               │ trailers could ca...                                         │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-vsphere-csi-syncer:v3.8.1-build20261208`

```text

syncer (gobinary)
=================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.25.5           │ 0.27.1        │ CVE-2026-85280 affecting package kubevirt-openvmm for        │
│                                      │                │          │        │                   │               │ versions less than 1.9.0-5                                   │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │               │ DNS label length in...                                       │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │               │ trailers could ca...                                         │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-node-driver-registrar:v2.14.0-build20261208`

```text

csi-node-driver-registrar (gobinary)
====================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-resizer:v2.0.0-build20261208`

```text

csi-resizer (gobinary)
======================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-livenessprobe:v2.17.0-build20261208`

```text

livenessprobe (gobinary)
========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-attacher:v4.10.0-build20261208`

```text

csi-attacher (gobinary)
=======================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-provisioner:v4.0.1-build20261208`

```text

csi-provisioner (gobinary)
==========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-csi-snapshotter:v8.7.1-build20261208`

```text

csi-snapshotter (gobinary)
==========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.60.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-multus-cni:v4.3.2-build20261208`

```text

cert-approver (gobinary)
========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

kubeconfig_generator (gobinary)
===============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/src/multus-cni/bin/multus (gobinary)
========================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-multus-thick:v4.3.2-build20261208`

```text

usr/src/multus-cni/bin/multus-daemon (gobinary)
===============================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/src/multus-cni/bin/multus-shim (gobinary)
=============================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-multus-dynamic-networks-controller:v0.3.9-build20261208`

```text

dynamic-networks-controller (gobinary)
======================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261209`

```text

opt/cni/bin/bandwidth (gobinary)
================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/bridge (gobinary)
=============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/dhcp (gobinary)
===========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/dummy (gobinary)
============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/firewall (gobinary)
===============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/host-device (gobinary)
==================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/host-local (gobinary)
=================================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/ipvlan (gobinary)
=============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/macvlan (gobinary)
==============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/portmap (gobinary)
==============================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/ptp (gobinary)
==========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/tap (gobinary)
==========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

opt/cni/bin/vlan (gobinary)
===========================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-whereabouts:v0.9.4-build20261211`

```text
```

## Scan Results: `registry.rancher.com/rancher/mirrored-library-busybox:1.38.0`

```text
```

<!--OPTIONAL-END-->

## Summary

### CVEs by Severity

| Severity | Count |
| --- | ---: |
| CRITICAL | 0 |
| HIGH | 27 |
| **Total** | **27** |

### Images with CVEs (6)

| Image | CRITICAL | HIGH |
| --- | ---: | ---: |
| `registry.rancher.com/rancher/hardened-kubernetes:v1.36.8-rke2r1-build20261209` | 0 | 12 |
| `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261222` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-etcd:v3.6.17-k3s1-build20261222` | 0 | 1 |
| `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.2-build20261218` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.1-build20261208` | 0 | 2 |
| `Runtime Image Tarball: rke2-images.linux-amd64.tar` | 0 | 8 |

### CVE-free Images (12)

- `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261223`
- `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r2-build20261211`
- `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261229`
- `registry.rancher.com/rancher/klipper-helm:v0.14.3-build20261222`
- `registry.rancher.com/rancher/klipper-lb:v0.4.18`
- `registry.rancher.com/rancher/rke2-cloud-provider:v1.36-r3-build20261210`
- `registry.rancher.com/rancher/hardened-traefik:v3.8.1-build20261217`
- `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261217`
- `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261228`
- `registry.rancher.com/rancher/hardened-flannel:v0.29.0-build20261221`
- `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime9`
- `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime9`

