# VMware vSphere Management Pack for SCOM

**BP IT VMware vSphere Management Pack** brings your complete VMware vSphere environment into System Center Operations Manager (SCOM): inventory, health, vCenter alarms and performance data, from one Windows server, without agents on the ESXi hosts or in the virtual machines.

*Supplier: BP IT Consulting. Status: test phase.*

## Download

| | |
|---|---|
| **Latest release** (management packs and documentation) | [BPIT.VMware.zip](https://github.com/BPITConsulting/vmware-scom/releases/latest/download/BPIT.VMware.zip) |
| Release notes and earlier versions | [Releases](https://github.com/BPITConsulting/vmware-scom/releases) |
| **Trial license, price quote or question** | [Contact form](https://forms.cloud.microsoft/e/hPh8x9NZzg) |

These links always point to the newest version.

## Documentation

| Document | Content |
|---|---|
| [Overview of the management pack](https://github.com/BPITConsulting/vmware-scom/releases/latest/download/BPIT-VMware-Overview-EN.pdf) | what it discovers and monitors, how it works |
| [Installation and licensing guide](https://github.com/BPITConsulting/vmware-scom/releases/latest/download/BPIT-VMware-Installation-Guide-EN.pdf) | step by step, from import to license |

The same documents are in the zip file.

## What it does

* **Inventory:** vCenter, datacenters, clusters, ESXi hosts, datastores and virtual machines, with their relationships, in SCOM views and diagrams.
* **Health:** 47 monitors, including:
  * vCenter availability, the vCenter appliance (VAMI health, services, file-based backup);
  * expiry of the vCenter certificate and of the vSphere licenses;
  * host connection state and hardware sensors;
  * CPU and memory usage of hosts and clusters, and whether a cluster can lose its largest host;
  * datastore free space and latency;
  * virtual machines: on/off, CPU ready, memory swapping and ballooning, snapshot consolidation;
  * optional: VMware Tools status, snapshot age and size, VM disk latency.
* **vCenter alarms** become SCOM alerts, and close by themselves when the alarm clears.
* **Performance data:** 35 counters every 5 minutes, for reports and dashboards (for example SquaredUp).
* **Optional link with Windows:** every VM is linked to the Windows computer in SCOM that runs in it, and a view shows the Windows VMs without a SCOM agent.
* **Light and read-only:** one logon and a few bulk queries per vCenter every 5 minutes. Nothing is installed on ESXi or in the VMs, PowerCLI is not needed, and nothing is changed in vCenter.

## Requirements

| Component | Requirement |
|---|---|
| vCenter | vCenter Server 8.0 Update 1 or later |
| SCOM | SCOM 2019, 2022 or 2025 |
| Watcher node | Windows Server with a SCOM agent and Windows PowerShell 5.1 |
| Network | HTTPS (TCP 443) from the watcher node to vCenter |
| Service account | a vCenter account with read-only rights |

## Getting started

1. Download [BPIT.VMware.zip](https://github.com/BPITConsulting/vmware-scom/releases/latest/download/BPIT.VMware.zip) and import the management packs in SCOM: Library, Discovery, Monitoring, Visualization, and optionally Correlation.
2. Register your vCenter on the watcher node and create the Run As account (installation guide §6 and §7).
3. Request a **30-day trial license** with the [contact form](https://forms.cloud.microsoft/e/hPh8x9NZzg), with the instance UUID of your vCenter (installation guide §8 and §9).
4. Install the license on the watcher node (installation guide §10). The first health states appear within minutes.

## License

The management pack needs a license per vCenter, issued by BP IT Consulting. Without a license it discovers and monitors nothing for that vCenter: only the monitor *BP IT License* is active, and its alert shows the instance UUID you need to request the license.

* **Trial:** 30 days, with full functionality.
* **After the trial:** a subscription or a perpetual license. Converting needs no new import: you receive a new license line.
* **Local check:** the license is checked on the watcher node. The management pack does not contact BP IT Consulting or the internet, and sends no data outside your network.

## Contact

To request a trial license or a price quote, or to ask a question, use the **[contact form](https://forms.cloud.microsoft/e/hPh8x9NZzg)**. BP IT Consulting answers by e-mail.

---

This repository holds the releases and documentation only; the source code is not public.
