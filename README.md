# openshift-assisted-installation-

# OpenShift Cluster Installation using Red Hat Assisted Installer

This document walks through deploying an OpenShift Container Platform (OCP) cluster using the **Red Hat Hybrid Cloud Console → Assisted Installer**.

Cluster name used in this example: `grrassolutions`

---

## Prerequisites

- A [Red Hat account](https://console.redhat.com) (free to create)
- A base domain you control (used for DNS records)
- At least one host (physical/virtual machine) that meets minimum CPU, RAM, and storage requirements
- Network access to `console.redhat.com`

---

## Steps

### 1. Open Assisted Installer

Go to **Red Hat Hybrid Cloud Console → OpenShift → Resources → Assisted Installer**, then click **Create cluster**.

### 2. Cluster Details

Fill in the cluster configuration:

| Field | Example value |
|---|---|
| Cluster name | `grrassolutions` |
| Base domain | `example.com` |
| OpenShift version | `4.22.9` |
| CPU architecture | `Arm64` |
| Integrate with external partner platforms | `No platform integration` |
| Number of control plane nodes | `1` (Single Node OpenShift / SNO) |
| Hosts' network configuration | `DHCP only` |
| Encryption of installation disks | Disabled (Control plane node/worker, Arbiter) |

> The full cluster address is generated automatically as `<cluster-name>.<base-domain>` — e.g. `grrassolutions.example.com`.
>
> Enable **"I'm installing on a disconnected/air-gapped/secured environment"** only if your environment has no direct internet access (Technology Preview).

Click **Next**.

### 3. Operators

Optionally select any Operators/bundles to pre-install (e.g. OpenShift Virtualization, OpenShift Data Foundation). Skip this step if none are needed — click **Next** with `0 selected`.

### 4. Host Discovery

Generate and download the **Discovery ISO**. Boot your target host(s) using this ISO (via USB, virtual CD-ROM, or PXE). Once booted, the host(s) will automatically register and appear in the console for role assignment.

### 5. Storage

Review and configure storage settings for the discovered host(s).

### 6. Networking

Configure networking:

| Field | Example value |
|---|---|
| Networking management type | User-managed networking |
| Stack type | IPv4 |
| Machine networks CIDR | `192.168.9.0/24` |
| Cluster network CIDR | `10.128.0.0/14` |
| Cluster network host prefix | `23` |
| Service network CIDR | `172.30.0.0/16` |
| Networking type | Open Virtual Networking (OVN) |

### 7. Custom Manifests (optional)

Add any custom Kubernetes manifests to apply during installation, if required.

### 8. Review and Create

On the **Review and create** page, verify:

- **Cluster preflight checks** ✅
- **Host preflight checks** ✅
- **Cluster support level:** Full
- Cluster summary (details, host inventory, networking) matches your intended configuration

Example host inventory from this setup:

| Metric | Value |
|---|---|
| Hosts | 1 |
| Total cores | 4 |
| Total memory | 16.00 GiB |
| Total storage | 107.37 GB |

Click **Install cluster** to begin.

### 9. Monitor Installation Progress

After clicking install, the **Installation progress** page shows real-time status:

- Start time is recorded (e.g. `25/08/2026, 11:39:33`)
- Progress bar advances from `0%` as installation proceeds
- Stages shown: **Control Plane** (installing control plane node) → **Initialization** (pending)

Available actions during installation:

- **Abort installation** — cancel the process
- **Download kubeconfig** — becomes available once ready
- **View cluster events** — live event log
- **Download Installation Logs**

### 10. Access the Cluster

Once installation completes:

1. Download the `kubeconfig` file and the `kubeadmin` password.
2. Click **Launch OpenShift Console** to open the web console for your new cluster.

---

## Notes

- SNO (Single Node OpenShift) is suitable for edge/lab/dev use cases; production clusters typically use 3+ control plane nodes.
- DNS records for the base domain must resolve correctly before/after installation for cluster access to work.
- Keep the discovery ISO and kubeconfig files secure — do **not** commit them to this repository.

  
