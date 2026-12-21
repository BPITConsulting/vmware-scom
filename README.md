# VMware vSphere Management Pack for SCOM

**BP IT VMware vSphere Management Pack** brings your complete VMware vSphere environment into System Center Operations Manager (SCOM): inventory, health, vCenter alarms, vSphere events and performance data, from one Windows server, without agents on the ESXi hosts or in the virtual machines.

*Supplier: [BP IT Consulting](https://www.bpitconsulting.be/en/). Status: test phase.*

**Product page:** [www.bpitconsulting.be/en/vmware-scom-management-pack/](https://www.bpitconsulting.be/en/vmware-scom-management-pack/)

## Download

| | |
|---|---|
| **Latest release** (management packs and documentation) | [BPIT.VMware.zip](https://github.com/BPITConsulting/vmware-scom/releases/latest/download/BPIT.VMware.zip) |
| Release notes and earlier versions | [Releases](https://github.com/BPITConsulting/vmware-scom/releases) |
| **Trial license, price quote or question** | [Contact form](https://forms.cloud.microsoft/e/hPh8x9NZzg) |
| Prices, early adopter offer and installation package | [Pricing](#pricing) |
| Product page on the website | [bpitconsulting.be](https://www.bpitconsulting.be/en/vmware-scom-management-pack/) |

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
* **vSphere events** become SCOM alerts: a VM restarted by vSphere HA, a failed VM migration, an ESXi host that restarted unexpectedly (planned restarts stay quiet).
* **Performance data:** 35 counters every 5 minutes, for reports and dashboards (for example SquaredUp).
* **Optional link with Windows:** every VM is linked to the Windows computer in SCOM that runs in it, and a view shows the Windows VMs without a SCOM agent.
* **Light and read-only:** one logon and a few bulk queries per vCenter every 5 minutes, shared by all monitors and rules. Nothing is installed on ESXi or in the VMs, PowerCLI is not needed, and nothing is changed in vCenter.

## Screenshots

*These are mockups with illustrative data from a fictional environment. They show what the management pack adds to the SCOM console, and what a dashboard on its health states and performance data can look like, for example in SquaredUp. Click an image to see it full size.*

### Dashboard: vSphere overview

Health of every object type, CPU and memory per cluster, failover capacity, the datastores with the least free space, the VMs with the most CPU ready, and the active alerts.

![Dashboard mockup: vSphere overview](images/dashboard-vsphere-overview.png)

### Dashboard: one cluster

The hosts of a cluster, its failover capacity over 24 hours, memory and CPU per host, its virtual machines and its alerts.

![Dashboard mockup: one cluster](images/dashboard-cluster.png)

### SCOM console: active alerts

Every alert name starts with *VMware -*. The description says what is wrong and why: here, the cluster would need 104 % of its remaining memory if its largest host failed.

![SCOM console mockup: active alerts](images/scom-active-alerts.png)

### SCOM console: ESXi hosts

The state of every host, with its cluster, ESXi version and build, hardware model, CPU cores and memory.

![SCOM console mockup: ESXi hosts](images/scom-esxi-hosts.png)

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
* **After the trial:** a yearly subscription or a perpetual license (see *Pricing*). Converting needs no new import: you receive a new license line.
* **Local check:** the license is checked on the watcher node. The management pack does not contact BP IT Consulting or the internet, and sends no data outside your network.

## Pricing

### License

One license per vCenter Server, as a yearly subscription. The tier follows the number of ESXi hosts managed by that vCenter.

| Tier | ESXi hosts in the vCenter | Price per vCenter per year |
|---|---|---|
| Small | up to 8 | € 1,200 |
| Medium | up to 32 | € 2,400 |
| Large | unlimited | € 4,800 |

Included: all new versions released during the subscription, and support by e-mail (best effort, answer within 2 business days).

### More than one vCenter

The vCenter with the highest tier pays the full price. Every other vCenter of the same customer gets a discount on its own tier:

| vCenter | Discount on its tier |
|---|---|
| Additional production vCenter | 25 % |
| Disaster recovery or standby vCenter (mostly passive, no more hosts than the vCenter it protects) | 50 % |
| Lab or test vCenter (up to 4 hosts, not used for production) | free |

These discounts do not combine with each other, nor with the early adopter offer.

### Perpetual license

Instead of the yearly subscription, you can buy a perpetual license per vCenter, paid once: 2.5 times the yearly price of that vCenter, after the discounts above.

| Tier | Perpetual license, once | Maintenance per year, from the second year |
|---|---|---|
| Small | € 3,000 | € 600 |
| Medium | € 6,000 | € 1,200 |
| Large | € 12,000 | € 2,400 |

* **First year:** new versions and support by e-mail are included.
* **Maintenance** from the second year: 20 % of the license price per year, for new versions and support by e-mail. It is optional: without maintenance the license keeps working, with the last version you received.
* **Early adopter offer:** the same amount as with a subscription, 50 % of one year's subscription of the full-price vCenter, is deducted from the perpetual license.

### Early adopter offer

The management pack is in its test phase. The **first 5 customers get 50 % off the first year** of the license of their full-price vCenter (the one with the highest tier), in return for:

* feedback on what works and what is missing;
* permission to mention them as an (anonymous) reference.

### Installation package: € 899

A fixed-price, remote installation by BP IT Consulting, for one SCOM management group and up to two vCenters:

* check of the requirements: vCenter service account, certificate, network access;
* setup of the watcher node and registration of your vCenters;
* import of the management packs, Run As account and license;
* check of the inventory, health states, alerts and performance data;
* optional: the link between VMs and Windows computers in SCOM;
* a handover session, and a follow-up call after one week to tune thresholds and noisy monitors.

All prices are in euro, excluding VAT. To order, request a quote or ask about larger environments, use the **[contact form](https://forms.cloud.microsoft/e/hPh8x9NZzg)**.

## Contact

To request a trial license or a price quote, or to ask a question, use the **[contact form](https://forms.cloud.microsoft/e/hPh8x9NZzg)**. BP IT Consulting answers by e-mail.

More about the management pack and the other services of BP IT Consulting: [www.bpitconsulting.be](https://www.bpitconsulting.be/en/vmware-scom-management-pack/).

---

This repository holds the releases and documentation only; the source code is not public.
