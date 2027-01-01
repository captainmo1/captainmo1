# Mohammed Futa

DevOps / platform engineer. I write **Go** and **Python**, and I like the layer most people treat as a black box: container runtimes, infrastructure as code, and CI/CD you can actually trust.

Upstream contributor to **runc** and the **Docker CLI**.

---

### Featured project

**[Zero-downtime Pulumi → Terraform migration on AWS](https://github.com/captainmo1/pulumi-to-terraform-migration)**
I moved a live AWS system (ALB → Graviton ASG → RDS PostgreSQL) from Pulumi to Terraform in four waves while it served traffic, and nothing was recreated.

| Measured | Result |
|---|---|
| Resources adopted, same IDs and creation timestamps | **41 / 42** |
| Server-side 5xx under constant load | **0** in 146,992 requests |
| Lost writes | **0** of 97,309 acknowledged |
| AWS cost for the whole project | **$1.38** |

Every apply goes PR → plan comment → approval → apply over GitHub OIDC. A CI gate fails any migration PR whose plan has anything besides imports and no-ops. ADRs, a runbook and per-wave evidence are all in the repo.

### Building now

**[hull](https://github.com/captainmo1/hull)**: a container runtime written from scratch in Go, to show what a container really is. So far: namespaces, `pivot_root`, a minimal `/dev`, cgroup v2 limits with OOM reporting, bridge networking with NAT over a hand-written netlink client, images on overlayfs with a hardened layer unpacker, `hull pull` from Docker Hub and other registries with every layer verified, and default hardening: dropped capabilities, `no_new_privs`, a hand-written seccomp filter and masked `/proc`. All in the standard library. Next: an eBPF device filter and rootless mode. CI starts real containers on busybox and Alpine root filesystems.

---

### Open source

**[opencontainers/runc](https://github.com/opencontainers/runc)**, the OCI runtime under Docker, containerd and Kubernetes
- ✅ [#5271](https://github.com/opencontainers/runc/pull/5271): replaced the goroutine + 100 ms timer around the exec FIFO with a `poll(2)` loop. It uses `pidfd_open(2)` to wait on init exit with no timeout, and falls back to `/proc` on older kernels. Merged, and included in the runc 1.6.0 release candidate.
- 🔄 [#5290](https://github.com/opencontainers/runc/pull/5290): an annotation that lets users choose how runc protects its own binary from a malicious container.

**[docker/cli](https://github.com/docker/cli)** and **[moby/moby](https://github.com/moby/moby)**
- ✅ [docker/cli#5818](https://github.com/docker/cli/pull/5818): fixed shell completion on `run`, `history`, `push` and `tag`. Merged.
- 🔄 [docker/cli#6035](https://github.com/docker/cli/pull/6035) and [moby#49865](https://github.com/moby/moby/pull/49865): `!=` support in `docker` filters, a long-standing feature request (moby#13533).

---

### Experience

**[Ampersand](https://github.com/amp-labs)**: built SaaS API connectors (auth, pagination, proxying) in Go for their open-source [connectors](https://github.com/amp-labs/connectors) library. 40 merged PRs.

---

### Tools I use

`Go` `Python` `AWS` `Terraform / OpenTofu` `Pulumi` `Docker` `Kubernetes` `GitHub Actions` `Linux`

📫 mohammedfuta2000@gmail.com
