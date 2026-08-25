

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

### 1. Cluster Details

Go to **Red Hat Hybrid Cloud Console → OpenShift → Resources → Assisted Installer**, click **Create cluster**, and fill in the cluster configuration:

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

![Cluster Details](images/01-cluster-details.png)

### 2. Operators

Optionally select any Operators/bundles to pre-install (e.g. OpenShift Virtualization, OpenShift Data Foundation). Skip this step if none are needed — click **Next** with `0 selected`.

![Operators](images/02-operators.png)

### 3. Host Discovery

Click **Add host** to begin registering machines to the cluster. Initially the Host Inventory table is empty and shows **"Waiting for host..."** until a machine boots with the discovery ISO.

`Run workloads on control plane nodes` is enabled by default for single-node setups.

![Host Discovery](images/03-host-discovery.png)

### 4. Generate the Discovery ISO

In the **Add host** dialog:

1. Copy the **Discovery ISO URL**, or use the provided `wget` command to download it directly.
2. Write the ISO to a USB drive or attach it as virtual media, then boot the target host from it.
3. Keep the media connected throughout installation and set the host to boot **only once** from it.
4. Booted hosts appear automatically in the Host Inventory table after a few minutes.

> ⚠️ Never share your downloaded Discovery ISO URL — it can expose credentials and personal data.

![Add Host / Discovery ISO](images/04-add-host-discovery-iso.png)

### 5. Storage

Once the host registers, review its storage details. In this example, host `00-0c-29-4d-93-b3` (Control plane node, Worker) shows as **Ready** with `107.37 GB` total storage and 2 disks.

> ⚠️ All bootable disks (except read-only ones) will be formatted during installation — back up any critical data first.

Click **Next**.

![Storage](images/05-storage.png)

### 6. Networking

Configure networking:

| Field | Example value |
|---|---|
| Network Management | User-managed networking |
| Networking stack type | IPv4 |
| Network type | Open Virtual Networking (OVN) |
| Machine network | `192.168.9.0/24` |

The Host Inventory table confirms the node's active NIC (`ens160`), IPv4 address (`192.168.9.130/24`), and MAC address, with status **Ready**.

Click **Next**.

![Networking](images/06-networking.png)

### 7. Review and Create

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

![Review and Create](images/07-review-and-create.png)

### 8. Monitor Installation Progress

After clicking install, the **Installation progress** page shows real-time status:

- Start time is recorded (e.g. `25/08/2026, 11:39:33`)
- Progress bar advances from `0%` as installation proceeds
- Stages shown: **Control Plane** (installing control plane node) → **Initialization** (pending)

Available actions during installation:

- **Abort installation** — cancel the process
- **Download kubeconfig** — becomes available once ready
- **View cluster events** — live event log
- **Download Installation Logs**

![Installation Progress](images/08-installation-progress.png)

### 9. Access the Cluster

Once installation completes:

1. Download the `kubeconfig` file and the `kubeadmin` password.
2. Click **Launch OpenShift Console** to open the web console for your new cluster.

---

## Notes

- SNO (Single Node OpenShift) is suitable for edge/lab/dev use cases; production clusters typically use 3+ control plane nodes.
- DNS records for the base domain must resolve correctly before/after installation for cluster access to work.
- Keep the discovery ISO, ISO URL, and kubeconfig files secure — do **not** commit them to this repository.

  ## /etc/hosts entry very very important 

  api and ip address put inside the /etc/hosts file file is mandatory 
 ## EXAMPLE
 192.168.9.130 api.grrassolutions.example.com oauth-openshift.apps.grrassolutions.example.com console-openshift-console.apps.grrassolutions.example.com
