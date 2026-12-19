# Trivy Scan Report

<!-- scan-source-ref: refs/heads/release-1.35 -->
<!-- scan-source-desc: branch 'release-1.35' -->
<!-- suse-cvss-rescore: enabled -->
> Go binary CVE severities reflect SUSE's CVSS re-scoring where it differs from Trivy.

## Images Scanned

- `registry.rancher.com/rancher/hardened-flannel:v0.28.11-build20261209`
- `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261209`
- `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-traefik:v3.8.1-build20261209`
- `registry.rancher.com/rancher/hardened-kubernetes:v1.35.12-rke2r1-build20261209`
- `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261208`
- `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261208`
- `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r2-build20261208`
- `registry.rancher.com/rancher/hardened-etcd:v3.6.17-k3s1-build20261210`
- `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.1-build20261208`
- `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261208`
- `registry.rancher.com/rancher/klipper-helm:v0.14.2-build20261207`
- `registry.rancher.com/rancher/klipper-lb:v0.4.18`
- `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime8`
- `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime8`
- `registry.rancher.com/rancher/rke2-cloud-provider:v1.35-r3-build20261210`
- `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.1-build20261208`

## Runtime Image Tarball

- `/tmp/tmp.ayRK892RNU/rke2/build/images/rke2-images.linux-amd64.tar`
- Source: built from source for branch 'release-1.35' (commit bebfe41a)
- Source Link: https://github.com/rancher/rke2/commit/bebfe41adaad39b0b0d1ceb3a7a8a7779a959d32

## Scan Results: `registry.rancher.com/rancher/hardened-flannel:v0.28.11-build20261209`

```text

registry.rancher.com/rancher/hardened-flannel:v0.28.11-build20261209 (sles 16.0)
================================================================================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬──────────────────────┬──────────┬────────┬───────────────────┬───────────────────┬─────────────────────────────┐
│ Library │    Vulnerability     │ Severity │ Status │ Installed Version │   Fixed Version   │            Title            │
├─────────┼──────────────────────┼──────────┼────────┼───────────────────┼───────────────────┼─────────────────────────────┤
│ busybox │ SUSE-SU-2026:25344-1 │ HIGH     │ fixed  │ 1.37.0-160000.8.1 │ 1.37.0-160000.9.1 │ Security update for busybox │
└─────────┴──────────────────────┴──────────┴────────┴───────────────────┴───────────────────┴─────────────────────────────┘

opt/bin/flanneld (gobinary)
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

## Scan Results: `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261209`

```text

usr/bin/calico (gobinary)
=========================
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

usr/bin/csi-node-driver-registrar (gobinary)
============================================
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

## Scan Results: `registry.rancher.com/rancher/hardened-traefik:v3.8.1-build20261209`

```text

traefik (gobinary)
==================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.63.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-kubernetes:v1.35.12-rke2r1-build20261209`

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

## Scan Results: `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261208`

```text

coredns (gobinary)
==================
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

## Scan Results: `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261208`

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

## Scan Results: `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r2-build20261208`

```text

node-cache (gobinary)
=====================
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

## Scan Results: `registry.rancher.com/rancher/hardened-etcd:v3.6.17-k3s1-build20261210`

```text

usr/local/bin/etcd (gobinary)
=============================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌───────────────────────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│            Library            │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├───────────────────────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/klauspost/compress │ CVE-2026-116591 │ HIGH     │ fixed  │ v1.18.7           │ 1.20.2        │ github.com/klauspost/compress/zstd: klauspost/compress:      │
│                               │                 │          │        │                   │               │ Denial of Service via crafted zstd compressed input          │
│                               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-116591                  │
├───────────────────────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net              │ CVE-2026-97044  │          │        │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                               │                 │          │        │                   │               │ DNS label length in...                                       │
│                               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                               ├─────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                               │ CVE-2026-97047  │          │        │                   │               │ A malicious backend returning a very large number of         │
│                               │                 │          │        │                   │               │ trailers could ca...                                         │
│                               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└───────────────────────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

usr/local/bin/etcdctl (gobinary)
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

## Scan Results: `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.1-build20261208`

```text

metrics-server (gobinary)
=========================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.0           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.60.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │               │ DNS label length in...                                       │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │               │ trailers could ca...                                         │
│                                      │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261208`

```text

pod_nanny (gobinary)
====================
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

## Scan Results: `registry.rancher.com/rancher/klipper-helm:v0.14.2-build20261207`

```text

registry.rancher.com/rancher/klipper-helm:v0.14.2-build20261207 (alpine 3.24.4)
===============================================================================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌───────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬───────────────────────────────────────────────────────────┐
│    Library    │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                           Title                           │
├───────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼───────────────────────────────────────────────────────────┤
│ busybox       │ CVE-2026-124747 │ HIGH     │ fixed  │ 1.37.0-r32        │ 1.37.0-r35    │ busybox: Heap buffer overflow in wget FTP resume when the │
│               │                 │          │        │                   │               │ resume offset...                                          │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124747               │
│               ├─────────────────┤          │        │                   ├───────────────┼───────────────────────────────────────────────────────────┤
│               │ CVE-2026-38754  │          │        │                   │ 1.37.0-r33    │ busybox: Busybox: Denial of Service via heap overflow in  │
│               │                 │          │        │                   │               │ ifsbreakup() function                                     │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-38754                │
├───────────────┼─────────────────┤          │        │                   ├───────────────┼───────────────────────────────────────────────────────────┤
│ busybox-binsh │ CVE-2026-124747 │          │        │                   │ 1.37.0-r35    │ busybox: Heap buffer overflow in wget FTP resume when the │
│               │                 │          │        │                   │               │ resume offset...                                          │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124747               │
│               ├─────────────────┤          │        │                   ├───────────────┼───────────────────────────────────────────────────────────┤
│               │ CVE-2026-38754  │          │        │                   │ 1.37.0-r33    │ busybox: Busybox: Denial of Service via heap overflow in  │
│               │                 │          │        │                   │               │ ifsbreakup() function                                     │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-38754                │
└───────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴───────────────────────────────────────────────────────────┘

home/klipper-helm/.local/share/helm/plugins/helm-mapkubeapis/bin/mapkubeapis (gobinary)
=======================================================================================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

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
│                  ├────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97050 │          │        │                   │ 1.27.5          │ When using the ReportErrorsWithLegacySemantics(true) option  │
│                  │                │          │        │                   │                 │ (always se ...                                               │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97050                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

home/klipper-helm/.local/share/helm/plugins/helm-set-status/helm-set-status (gobinary)
======================================================================================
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

usr/bin/helm (gobinary)
=======================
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

## Scan Results: `registry.rancher.com/rancher/klipper-lb:v0.4.18`

```text

registry.rancher.com/rancher/klipper-lb:v0.4.18 (alpine 3.24.4)
===============================================================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌───────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬───────────────────────────────────────────────────────────┐
│    Library    │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                           Title                           │
├───────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼───────────────────────────────────────────────────────────┤
│ busybox       │ CVE-2026-124747 │ HIGH     │ fixed  │ 1.37.0-r31        │ 1.37.0-r35    │ busybox: Heap buffer overflow in wget FTP resume when the │
│               │                 │          │        │                   │               │ resume offset...                                          │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124747               │
│               ├─────────────────┤          │        │                   ├───────────────┼───────────────────────────────────────────────────────────┤
│               │ CVE-2026-38754  │          │        │                   │ 1.37.0-r33    │ busybox: Busybox: Denial of Service via heap overflow in  │
│               │                 │          │        │                   │               │ ifsbreakup() function                                     │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-38754                │
├───────────────┼─────────────────┤          │        │                   ├───────────────┼───────────────────────────────────────────────────────────┤
│ busybox-binsh │ CVE-2026-124747 │          │        │                   │ 1.37.0-r35    │ busybox: Heap buffer overflow in wget FTP resume when the │
│               │                 │          │        │                   │               │ resume offset...                                          │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124747               │
│               ├─────────────────┤          │        │                   ├───────────────┼───────────────────────────────────────────────────────────┤
│               │ CVE-2026-38754  │          │        │                   │ 1.37.0-r33    │ busybox: Busybox: Denial of Service via heap overflow in  │
│               │                 │          │        │                   │               │ ifsbreakup() function                                     │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-38754                │
└───────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴───────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime8`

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

## Scan Results: `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime8`

```text

registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime8 (sles 16.0)
================================================================================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌────────────────────────────┬──────────────────────┬──────────┬────────┬───────────────────┬───────────────────┬───────────────────────────────┐
│          Library           │    Vulnerability     │ Severity │ Status │ Installed Version │   Fixed Version   │             Title             │
├────────────────────────────┼──────────────────────┼──────────┼────────┼───────────────────┼───────────────────┼───────────────────────────────┤
│ libopenssl-3-fips-provider │ SUSE-SU-2026:25443-1 │ HIGH     │ fixed  │ 3.5.0-160000.11.1 │ 3.5.0-160000.12.1 │ Security update for openssl-3 │
├────────────────────────────┤                      │          │        │                   │                   │                               │
│ libopenssl3                │                      │          │        │                   │                   │                               │
├────────────────────────────┤                      │          │        │                   │                   │                               │
│ openssl-3                  │                      │          │        │                   │                   │                               │
└────────────────────────────┴──────────────────────┴──────────┴────────┴───────────────────┴───────────────────┴───────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/rke2-cloud-provider:v1.35-r3-build20261210`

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

## Scan Results: Runtime Image Tarball: rke2-images.linux-amd64.tar

Source: built from source for branch 'release-1.35' (commit bebfe41a)

Source Link: https://github.com/rancher/rke2/commit/bebfe41adaad39b0b0d1ceb3a7a8a7779a959d32

```text

bin/containerd (gobinary)
=========================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌──────────────────────────┬────────────────┬──────────┬────────┬──────────────────────┬───────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│         Library          │ Vulnerability  │ Severity │ Status │  Installed Version   │             Fixed Version             │                            Title                             │
├──────────────────────────┼────────────────┼──────────┼────────┼──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/docker/docker │ CVE-2026-92542 │ HIGH     │ fixed  │ v27.3.1+incompatible │ 25.0.19-0.20260930191804-250d0dd1b699 │ github.com/moby/moby: Moby: Unauthorized traffic injection   │
│                          │                │          │        │                      │                                       │ via forged VXLAN datagrams                                   │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92542                   │
├──────────────────────────┼────────────────┤          │        ├──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/mod         │ CVE-2026-56865 │          │        │ v0.38.0              │ 0.40.0                                │ golang.org/x/mod/sumdb/tlog: golang.org/x/mod/sumdb/tlog:    │
│                          │                │          │        │                      │                                       │ Supply chain compromise via transparency log tile            │
│                          │                │          │        │                      │                                       │ verification bypass                                          │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-56865                   │
├──────────────────────────┼────────────────┤          │        ├──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net         │ CVE-2026-97044 │          │        │ v0.62.0              │ 0.64.0                                │ net/http: golang: golang: Denial of Service via unrestricted │
│                          │                │          │        │                      │                                       │ DNS label length in...                                       │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                          ├────────────────┤          │        │                      │                                       ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-97047 │          │        │                      │                                       │ A malicious backend returning a very large number of         │
│                          │                │          │        │                      │                                       │ trailers could ca...                                         │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────────────┴────────────────┴──────────┴────────┴──────────────────────┴───────────────────────────────────────┴──────────────────────────────────────────────────────────────┘

bin/containerd-shim-runc-v2 (gobinary)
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

bin/crictl (gobinary)
=====================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────────────┬────────────────┬──────────┬────────┬──────────────────────┬───────────────────────────────────────┬──────────────────────────────────────────────────────────────┐
│         Library          │ Vulnerability  │ Severity │ Status │  Installed Version   │             Fixed Version             │                            Title                             │
├──────────────────────────┼────────────────┼──────────┼────────┼──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/docker/docker │ CVE-2026-92542 │ HIGH     │ fixed  │ v27.1.1+incompatible │ 25.0.19-0.20260930191804-250d0dd1b699 │ github.com/moby/moby: Moby: Unauthorized traffic injection   │
│                          │                │          │        │                      │                                       │ via forged VXLAN datagrams                                   │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-92542                   │
├──────────────────────────┼────────────────┤          │        ├──────────────────────┼───────────────────────────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net         │ CVE-2026-97044 │          │        │ v0.62.0              │ 0.64.0                                │ net/http: golang: golang: Denial of Service via unrestricted │
│                          │                │          │        │                      │                                       │ DNS label length in...                                       │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                          ├────────────────┤          │        │                      │                                       ├──────────────────────────────────────────────────────────────┤
│                          │ CVE-2026-97047 │          │        │                      │                                       │ A malicious backend returning a very large number of         │
│                          │                │          │        │                      │                                       │ trailers could ca...                                         │
│                          │                │          │        │                      │                                       │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────────────┴────────────────┴──────────┴────────┴──────────────────────┴───────────────────────────────────────┴──────────────────────────────────────────────────────────────┘

bin/ctr (gobinary)
==================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/mod │ CVE-2026-56865 │ HIGH     │ fixed  │ v0.38.0           │ 0.40.0        │ golang.org/x/mod/sumdb/tlog: golang.org/x/mod/sumdb/tlog:    │
│                  │                │          │        │                   │               │ Supply chain compromise via transparency log tile            │
│                  │                │          │        │                   │               │ verification bypass                                          │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-56865                   │
├──────────────────┼────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │               │ DNS label length in...                                       │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │               ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │               │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │               │ trailers could ca...                                         │
│                  │                │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘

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

bin/runc (gobinary)
===================
Total: 2 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 2, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.63.0           │ 0.64.0        │ net/http: golang: golang: Denial of Service via unrestricted │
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
| HIGH | 277 |
| **Total** | **277** |

### Optional Images with CVEs (30)

| Image | CRITICAL | HIGH |
| --- | ---: | ---: |
| `registry.rancher.com/rancher/mirrored-cilium-certgen:v0.4.14` | 0 | 7 |
| `registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.5` | 0 | 68 |
| `registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1794557904-dee711ff0e84b106edd0abcdd71961af1b870359` | 0 | 5 |
| `registry.rancher.com/rancher/mirrored-cilium-clustermesh-apiserver:v1.20.5` | 0 | 18 |
| `registry.rancher.com/rancher/mirrored-cilium-hubble-relay:v1.20.5` | 0 | 11 |
| `registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.6` | 0 | 9 |
| `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.6` | 0 | 19 |
| `registry.rancher.com/rancher/mirrored-cilium-operator-aws:v1.20.5` | 0 | 11 |
| `registry.rancher.com/rancher/mirrored-cilium-operator-azure:v1.20.5` | 0 | 11 |
| `registry.rancher.com/rancher/mirrored-cilium-operator-generic:v1.20.5` | 0 | 11 |
| `registry.rancher.com/rancher/hardened-calico-operator:v1.44.1-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-calico-calico:v3.33.1-build20261209` | 0 | 4 |
| `registry.rancher.com/rancher/hardened-calico-node:v3.33.1-build20261209` | 0 | 28 |
| `registry.rancher.com/rancher/hardened-calico-envoy-gateway:v3.33.1-build20261209` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-calico-envoy-ratelimit:v3.33.1-build20261209` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-calico-third-party-cni-plugins:v3.33.1-build20261209` | 0 | 26 |
| `registry.rancher.com/rancher/hardened-calico-whisker:v3.33.1-build20261209` | 0 | 3 |
| `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.35.1-build20261208` | 0 | 2 |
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
| `registry.rancher.com/rancher/hardened-whereabouts:v0.9.4-build20261208` | 0 | 8 |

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
- `registry.rancher.com/rancher/hardened-calico-operator:v1.44.1-build20261208`
- `registry.rancher.com/rancher/hardened-calico-calico:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-calico-node:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-calico-envoy-gateway:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-calico-envoy-proxy:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-calico-envoy-ratelimit:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-calico-third-party-cni-plugins:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-calico-whisker:v3.33.1-build20261209`
- `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.35.1-build20261208`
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
- `registry.rancher.com/rancher/hardened-whereabouts:v0.9.4-build20261208`
- `registry.rancher.com/rancher/mirrored-library-busybox:1.38.0`

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-certgen:v0.4.14`

```text

usr/bin/cilium-certgen (gobinary)
=================================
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

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-cilium:v1.20.5`

```text

cni/loopback (gobinary)
=======================
Total: 1 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 1, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                        Title                         │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97047 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ A malicious backend returning a very large number of │
│         │                │          │        │                   │                 │ trailers could ca...                                 │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047           │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────┘

opt/cni/bin/cilium-cni (gobinary)
=================================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-agent (gobinary)
===============================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-bugtool (gobinary)
=================================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-dbg (gobinary)
=============================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-envoy-bootstrap-locality (gobinary)
==================================================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-health (gobinary)
================================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-health-responder (gobinary)
==========================================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-mount (gobinary)
===============================
Total: 6 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 6, CRITICAL: 0)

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
│ stdlib           │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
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
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/cilium-sysctlfix (gobinary)
===================================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/gops (gobinary)
=======================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/hubble (gobinary)
=========================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-cilium-envoy:v1.39.6-1794557904-dee711ff0e84b106edd0abcdd71961af1b870359`

```text

usr/bin/cilium-envoy-healthcheck (gobinary)
===========================================
Total: 5 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 5, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.27.4           │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
│         ├────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97050 │          │        │                   │ 1.27.5          │ When using the ReportErrorsWithLegacySemantics(true) option  │
│         │                │          │        │                   │                 │ (always se ...                                               │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97050                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-clustermesh-apiserver:v1.20.5`

```text

usr/bin/clustermesh-apiserver (gobinary)
========================================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/etcd (gobinary)
=======================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│     Library      │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net │ CVE-2026-97044 │ HIGH     │ fixed  │ v0.61.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                │          │        │                   │                 │ DNS label length in...                                       │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                  │                │          │        │                   │                 │ trailers could ca...                                         │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib           │ CVE-2026-97044 │          │        │ v1.26.10          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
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
│                  │ CVE-2026-97054 │          │        │                   │ 1.26.11, 1.27.4 │ net/http: golang: net/http: Denial of Service via race       │
│                  │                │          │        │                   │                 │ condition when handling oversized...                         │
│                  │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97054                   │
└──────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/gops (gobinary)
=======================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-relay:v1.20.5`

```text

usr/bin/gops (gobinary)
=======================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/hubble-relay (gobinary)
===============================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.6`

```text

registry.rancher.com/rancher/mirrored-cilium-hubble-ui:v0.13.6 (alpine 3.24.1)
==============================================================================
Total: 9 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 9, CRITICAL: 0)

┌───────────────┬─────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│    Library    │  Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├───────────────┼─────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ busybox       │ CVE-2026-124747 │ HIGH     │ fixed  │ 1.37.0-r31        │ 1.37.0-r35    │ busybox: Heap buffer overflow in wget FTP resume when the    │
│               │                 │          │        │                   │               │ resume offset...                                             │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124747                  │
│               ├─────────────────┤          │        │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│               │ CVE-2026-38754  │          │        │                   │ 1.37.0-r33    │ busybox: Busybox: Denial of Service via heap overflow in     │
│               │                 │          │        │                   │               │ ifsbreakup() function                                        │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-38754                   │
├───────────────┼─────────────────┤          │        │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│ busybox-binsh │ CVE-2026-124747 │          │        │                   │ 1.37.0-r35    │ busybox: Heap buffer overflow in wget FTP resume when the    │
│               │                 │          │        │                   │               │ resume offset...                                             │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124747                  │
│               ├─────────────────┤          │        │                   ├───────────────┼──────────────────────────────────────────────────────────────┤
│               │ CVE-2026-38754  │          │        │                   │ 1.37.0-r33    │ busybox: Busybox: Denial of Service via heap overflow in     │
│               │                 │          │        │                   │               │ ifsbreakup() function                                        │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-38754                   │
├───────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ musl          │ CVE-2026-107891 │          │        │ 1.2.6-r2          │ 1.2.6-r3      │ musl: musl: Arbitrary code execution via integer overflow in │
│               │                 │          │        │                   │               │ regcomp                                                      │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-107891                  │
├───────────────┤                 │          │        │                   │               │                                                              │
│ musl-utils    │                 │          │        │                   │               │                                                              │
│               │                 │          │        │                   │               │                                                              │
│               │                 │          │        │                   │               │                                                              │
├───────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ pcre2         │ CVE-2026-103111 │          │        │ 10.48-r0          │ 10.49-r0      │ pcre2: pcre2: Out-of-bounds write via crafted regular        │
│               │                 │          │        │                   │               │ expression                                                   │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-103111                  │
├───────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ ssl_client    │ CVE-2026-124747 │          │        │ 1.37.0-r31        │ 1.37.0-r35    │ busybox: Heap buffer overflow in wget FTP resume when the    │
│               │                 │          │        │                   │               │ resume offset...                                             │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-124747                  │
├───────────────┼─────────────────┤          │        ├───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ zlib          │ CVE-2026-85091  │          │        │ 1.3.2-r0          │ 1.3.2-r1      │ zlib: zlib: Heap buffer overflow in gz_vacate() allows       │
│               │                 │          │        │                   │               │ arbitrary code execution                                     │
│               │                 │          │        │                   │               │ https://avd.aquasec.com/nvd/cve-2026-85091                   │
└───────────────┴─────────────────┴──────────┴────────┴───────────────────┴───────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-hubble-ui-backend:v0.13.6`

```text

usr/bin/backend (gobinary)
==========================
Total: 19 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 19, CRITICAL: 0)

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
│                  ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97044  │          │        │                   │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                 │          │        │                   │                 │ DNS label length in...                                       │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047  │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                  │                 │          │        │                   │                 │ trailers could ca...                                         │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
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
│                  │ CVE-2026-97044  │          │        │                   │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                  │                 │          │        │                   │                 │ DNS label length in...                                       │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97047  │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                  │                 │          │        │                   │                 │ trailers could ca...                                         │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97048  │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                  │                 │          │        │                   │                 │ header could ...                                             │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                  ├─────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97049  │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                  │                 │          │        │                   │                 │ file name ...                                                │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
│                  ├─────────────────┤          │        │                   ├─────────────────┼──────────────────────────────────────────────────────────────┤
│                  │ CVE-2026-97050  │          │        │                   │ 1.27.5          │ When using the ReportErrorsWithLegacySemantics(true) option  │
│                  │                 │          │        │                   │                 │ (always se ...                                               │
│                  │                 │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97050                   │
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
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/gops (gobinary)
=======================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-azure:v1.20.5`

```text

usr/bin/cilium-operator-azure (gobinary)
========================================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/gops (gobinary)
=======================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/mirrored-cilium-operator-generic:v1.20.5`

```text

usr/bin/cilium-operator-generic (gobinary)
==========================================
Total: 7 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 7, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.26.1           │ 0.27.1          │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │                 │ anchor/alias expansion in YAMLToJSON ("billion...            │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-85280                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ golang.org/x/net                     │ CVE-2026-97044 │          │        │ v0.62.0           │ 0.64.0          │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
├──────────────────────────────────────┼────────────────┤          │        ├───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib                               │ CVE-2026-97044 │          │        │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│                                      │                │          │        │                   │                 │ DNS label length in...                                       │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│                                      │                │          │        │                   │                 │ trailers could ca...                                         │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│                                      │                │          │        │                   │                 │ header could ...                                             │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│                                      ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│                                      │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│                                      │                │          │        │                   │                 │ file name ...                                                │
│                                      │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└──────────────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘

usr/bin/gops (gobinary)
=======================
Total: 4 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 4, CRITICAL: 0)

┌─────────┬────────────────┬──────────┬────────┬───────────────────┬─────────────────┬──────────────────────────────────────────────────────────────┐
│ Library │ Vulnerability  │ Severity │ Status │ Installed Version │  Fixed Version  │                            Title                             │
├─────────┼────────────────┼──────────┼────────┼───────────────────┼─────────────────┼──────────────────────────────────────────────────────────────┤
│ stdlib  │ CVE-2026-97044 │ HIGH     │ fixed  │ v1.26.11          │ 1.26.12, 1.27.5 │ net/http: golang: golang: Denial of Service via unrestricted │
│         │                │          │        │                   │                 │ DNS label length in...                                       │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97044                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97047 │          │        │                   │                 │ A malicious backend returning a very large number of         │
│         │                │          │        │                   │                 │ trailers could ca...                                         │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97047                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97048 │          │        │                   │                 │ A maliciously-crafted Content-Type or Content-Disposition    │
│         │                │          │        │                   │                 │ header could ...                                             │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97048                   │
│         ├────────────────┤          │        │                   │                 ├──────────────────────────────────────────────────────────────┤
│         │ CVE-2026-97049 │          │        │                   │                 │ A Content-Disposition header containing a small field and/or │
│         │                │          │        │                   │                 │ file name ...                                                │
│         │                │          │        │                   │                 │ https://avd.aquasec.com/nvd/cve-2026-97049                   │
└─────────┴────────────────┴──────────┴────────┴───────────────────┴─────────────────┴──────────────────────────────────────────────────────────────┘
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

## Scan Results: `registry.rancher.com/rancher/hardened-calico-calico:v3.33.1-build20261209`

```text

usr/bin/calico (gobinary)
=========================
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

usr/bin/csi-node-driver-registrar (gobinary)
============================================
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

## Scan Results: `registry.rancher.com/rancher/hardened-calico-node:v3.33.1-build20261209`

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

usr/bin/calico (gobinary)
=========================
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

## Scan Results: `registry.rancher.com/rancher/hardened-calico-envoy-gateway:v3.33.1-build20261209`

```text

usr/local/bin/envoy-gateway (gobinary)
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

## Scan Results: `registry.rancher.com/rancher/hardened-calico-envoy-proxy:v3.33.1-build20261209`

```text
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-envoy-ratelimit:v3.33.1-build20261209`

```text

usr/bin/ratelimit (gobinary)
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
```

## Scan Results: `registry.rancher.com/rancher/hardened-calico-third-party-cni-plugins:v3.33.1-build20261209`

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

## Scan Results: `registry.rancher.com/rancher/hardened-calico-whisker:v3.33.1-build20261209`

```text

registry.rancher.com/rancher/hardened-calico-whisker:v3.33.1-build20261209 (sles 16.1)
======================================================================================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌───────────┬──────────────────────┬──────────┬────────┬───────────────────┬───────────────────┬─────────────────────────────┐
│  Library  │    Vulnerability     │ Severity │ Status │ Installed Version │   Fixed Version   │            Title            │
├───────────┼──────────────────────┼──────────┼────────┼───────────────────┼───────────────────┼─────────────────────────────┤
│ libexpat1 │ SUSE-SU-2026:25727-1 │ HIGH     │ fixed  │ 2.10.0-160100.1.1 │ 2.10.0-160100.2.1 │ Security update for expat   │
│           ├──────────────────────┤          │        │                   │                   │                             │
│           │ SUSE-SU-2026:25824-1 │          │        │                   │                   │                             │
├───────────┼──────────────────────┤          │        ├───────────────────┼───────────────────┼─────────────────────────────┤
│ libxml2-2 │ SUSE-SU-2026:25247-1 │          │        │ 2.13.8-160100.2.1 │ 2.13.8-160100.3.1 │ Security update for libxml2 │
└───────────┴──────────────────────┴──────────┴────────┴───────────────────┴───────────────────┴─────────────────────────────┘
```

## Scan Results: `registry.rancher.com/rancher/hardened-cloud-provider-vsphere:v1.35.1-build20261208`

```text

vsphere-cloud-controller-manager (gobinary)
===========================================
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

## Scan Results: `registry.rancher.com/rancher/hardened-vsphere-csi-driver:v3.8.1-build20261208`

```text

vsphere-csi (gobinary)
======================
Total: 3 (UNKNOWN: 0, LOW: 0, MEDIUM: 0, HIGH: 3, CRITICAL: 0)

┌──────────────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┬──────────────────────────────────────────────────────────────┐
│               Library                │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │                            Title                             │
├──────────────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┼──────────────────────────────────────────────────────────────┤
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.25.5           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...            │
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
│ github.com/go-openapi/swag/yamlutils │ CVE-2026-85280 │ HIGH     │ fixed  │ v0.25.5           │ 0.27.1        │ go-openapi swag: Uncontrolled resource consumption via YAML  │
│                                      │                │          │        │                   │               │ anchor/alias expansion in YAMLToJSON ("billion...            │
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

## Scan Results: `registry.rancher.com/rancher/hardened-whereabouts:v0.9.4-build20261208`

```text

ip-control-loop (gobinary)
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

ip-reconciler (gobinary)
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

node-slice-controller (gobinary)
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

whereabouts (gobinary)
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

## Scan Results: `registry.rancher.com/rancher/mirrored-library-busybox:1.38.0`

```text
```

<!--OPTIONAL-END-->

## Summary

### CVEs by Severity

| Severity | Count |
| --- | ---: |
| CRITICAL | 0 |
| HIGH | 114 |
| **Total** | **114** |

### Images with CVEs (17)

| Image | CRITICAL | HIGH |
| --- | ---: | ---: |
| `registry.rancher.com/rancher/hardened-flannel:v0.28.11-build20261209` | 0 | 3 |
| `registry.rancher.com/rancher/hardened-cni-plugins:v1.10.0-build20261209` | 0 | 26 |
| `registry.rancher.com/rancher/hardened-calico:v3.33.1-build20261209` | 0 | 4 |
| `registry.rancher.com/rancher/hardened-traefik:v3.8.1-build20261209` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-kubernetes:v1.35.12-rke2r1-build20261209` | 0 | 12 |
| `registry.rancher.com/rancher/hardened-coredns:v1.14.7-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-cluster-autoscaler:v1.11.0-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-dns-node-cache:1.27.2-r2-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/hardened-etcd:v3.6.17-k3s1-build20261210` | 0 | 5 |
| `registry.rancher.com/rancher/hardened-k8s-metrics-server:v0.9.1-build20261208` | 0 | 3 |
| `registry.rancher.com/rancher/hardened-addon-resizer:1.8.24-build20261208` | 0 | 2 |
| `registry.rancher.com/rancher/klipper-helm:v0.14.2-build20261207` | 0 | 23 |
| `registry.rancher.com/rancher/klipper-lb:v0.4.18` | 0 | 4 |
| `registry.rancher.com/rancher/kube-webhook-certgen:v1.15.2-prime8` | 0 | 1 |
| `registry.rancher.com/rancher/nginx-ingress-controller:v1.15.2-prime8` | 0 | 3 |
| `registry.rancher.com/rancher/hardened-snapshot-controller:v8.7.1-build20261208` | 0 | 2 |
| `Runtime Image Tarball: rke2-images.linux-amd64.tar` | 0 | 18 |

### CVE-free Images (1)

- `registry.rancher.com/rancher/rke2-cloud-provider:v1.35-r3-build20261210`

