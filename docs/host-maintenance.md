# Host maintenance

This guide covers the host-level changes a deployment makes outside the container:
host firewall, boot configuration, IOMMU mode, and the recurring maintenance checks
that keep those settings verifiable. Service installation and lifecycle live in
[`install-from-zero.md`](install-from-zero.md) and [`operations.md`](operations.md);
cabling, addressing, and RDMA diagnostics live in [`fabric.md`](fabric.md).

Host changes need their own authorization window. Never change them casually on a
serving cluster: the firewall guards an unauthenticated API, and boot-flag changes
require a coordinated four-rank reboot with the stack stopped.

## Host firewall

Every container uses host networking and rank 0 exposes the OpenAI-compatible API
without authentication or TLS, so the host firewall is part of the security model,
not an optional extra. The endpoint must stay reachable only from a trusted
management LAN/VPN.

### What the deployment requires

A firewall on each node must allow, at minimum:

- SSH from the workstation (management interface) for deployment, status, and
  recovery;
- traffic on the four private fabric subnets (ring links, MTU 9000) so NCCL and
  SIRCL can communicate; the repository manages these rules through the generated
  fabric iptables environment (below), not through hand-written rules;
- depending on the site's access design, the API port from the trusted client
  network only, and any VPN or funnel ports the owner uses to reach the cluster
  remotely.

Default-deny incoming policy is recommended on all nodes: the nodes need no
inbound internet access, and the runtime containers fetch nothing at service time
(artifacts are pinned and pulled or transferred during installation).

### Managed fabric rules versus the site firewall

The repository owns a narrow, generated slice of host firewalling:

- `scripts/render-netplan.sh` derives, per rank, a gitignored
  `tp4-fabric-iptables.env` under `scripts/node/etc/<alias>/` from `cluster.env`.
- `scripts/bootstrap-node.sh` installs it as `/etc/default/tp4-fabric-iptables`
  together with `/usr/local/sbin/tp4-fabric-iptables.sh` and the
  `tp4-fabric-iptables.service` unit, which applies the rules at boot.

This service manages only the fabric interfaces' rules. It does not replace or
flush the node's general firewall. Keep the site firewall (for example UFW or
nftables) as the policy owner for management and client traffic, and let the
generated service own only the private fabric subnets. Do not add the fabric
subnets' rules by hand; re-render and redeploy instead.

During the installation window, record as private site evidence (outside the
checkout):

- which management ports are open to which source ranges;
- how the API port is exposed (direct, VPN, funnel, or reverse proxy);
- any provider- or distro-specific firewall service in use.

These are site values; public documentation only needs the principle above.

### Verifying firewall state (read-only)

With the nodes in scope, the useful read-only checks are:

```sh
ssh <ALIAS_RANKn> 'sudo -n ufw status verbose'      # or the site's firewall tool
ssh <ALIAS_RANKn> 'sudo -n iptables -S INPUT | head'
ssh <ALIAS_RANKn> 'systemctl is-active tp4-fabric-iptables'
```

Expected: the management SSH path and any approved API/VPN path are allowed, the
fabric subnets are covered, and `tp4-fabric-iptables` is active and enabled.
A rollback or recovery must never "fix" connectivity by flushing the global
firewall; see the cautions in [`operations.md`](operations.md#recovery-and-rollback).

## IOMMU passthrough

The verified host baseline sets `iommu.passthrough=1` so DMA translations do not
add latency on the RDMA fabric. The setting is owned by
[`scripts/node/host/tp4-iommu.sh`](../scripts/node/host/README.md), applied through
`scripts/deploy-host.sh`, and takes effect only after a coordinated reboot of all
four ranks with the stack stopped (rank 0 last).

Check the current mode read-only at any time:

```sh
./scripts/deploy-host.sh --no-push --run tp4-iommu.sh --status
```

Expected on a fully deployed host tier: `iommu.passthrough=1`, the
`zz-tp4-perf.cfg` GRUB drop-in installed, and GRUB configuration synchronized on
all four ranks. Exit code 4 from `--revert` means GRUB was not safely regenerated:
do not reboot.

A node that reports `iommu.passthrough=0` without the drop-in either never received
the host-tier deployment (run `./scripts/deploy-host.sh --no-etc` to install host
scripts without touching `/etc` or GRUB) or had the setting deliberately reverted.
In both cases compare the report with the owner's intent before applying anything:
applying or reverting is a boot-flag change that needs its own authorized window.

## Maintenance checklist

Run these read-only checks periodically and after any host or network work; they
complement the runtime checks in [`operations.md`](operations.md#read-only-status):

| Check | Command | Expected |
| --- | --- | --- |
| Service and containers | `./scripts/tp4ctl status` | the configured container `Up` on all four ranks, `/health` 200 |
| Second-stack / foreign GPU work | unfiltered `docker ps` + `nvidia-smi` per node | only the TP4 stack uses the GPUs |
| Fabric | `./scripts/tp4ctl fabric-check` | two addressed MTU-9000 ports per rank, eight jumbo pings OK |
| Firewall | per-node firewall status + `tp4-fabric-iptables` unit state | policy present, fabric unit active, only approved exposure |
| IOMMU tier | `./scripts/deploy-host.sh --no-push --run tp4-iommu.sh --status` | consistent mode on all four ranks, GRUB in sync |
| Operational identity | `./scripts/check-f0.py` | one-line `<identity> CHECK PASS` |

Record any drift as private evidence and report it; do not repair a single rank or
change host state reactively. Host changes (firewall, GRUB, netplan, drivers) each
need their own authorization, an exact diff of the repository-owned files, and
verified recovery access before applying.
