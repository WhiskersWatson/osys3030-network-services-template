# AI DISCLAIMER.
```Disclaimer
AI was used to generate the pre-forked template and test scripts.
Generated test scripts were removed.
The scripts in DeploymentPackage.tar are human designed.
```
# OSYS3030 - Linux Network Appliance Documentation


> **Student ID / VMID:** 110  
> **Repository:** https://github.com/WhiskersWatson/osys3030-network-services-template/tree/main
> **Instructor:** Matt Redmond  
> **Course:** OSYS3030 - Network Services Using Linux  

---

## 1. Appliance Overview
A high-level summary of your multi-homed Linux server appliance, its purpose, and its role as a gateway/router for the private internal network.

* **Operating System:** Ubuntu Server 26.04.1 LTS (Resolute Raccoon)
* **Hostname:** `server-110`
* **Primary Roles:**
  * Router & Firewall (UFW + iptables NAT masquerading)
  * Recursive & Authoritative DNS (BIND9)
  * Dynamic Host Configuration Protocol (Kea DHCPv4)
  * Secure Remote Administration (OpenSSH)

---

## 2. Network Topology & Interfaces

```text
              +------------------------------------------+
              |           WAN / NSCC Network             |
              |             10.20.0.0/23                 |
              +---------------------+--------------------+
                                    |
                                    | (DHCP / Static IP)
                                 [ens18]
                       +------------+------------+
                       |   OSYS3030 Linux Server |
                       |      (Your Appliance)   |
                       +------------+------------+
                                 [ens19]
                                    | (10.110.0.250/24)
                                    |
              +---------------------+--------------------+
              |        Isolated Private VLAN (vmbr5)      |
              |             10.110.0.0/24               |
              +---------------------+--------------------+
                                    |
                                    | (DHCP: 10.110.0.10 - .200)
                                 [eth0]
                       +------------+------------+
                       |    Alpine Client VM     |
                       |       (VM 9110)       |
                       +-------------------------+
```

| Interface | Network Zone | IP Address / Subnet | Purpose |
| :--- | :--- | :--- | :--- |
| `ens18` | WAN / External | `10.20.1.206/23` | Upstream internet & SSH management | SetName ens18
| `ens19` | LAN / Internal | `10.110.0.250/24` | Default gateway & service binding for clients | SetName:LAN

---

## 3. Implemented Services

| Directory | Service | Daemon | Listening Ports | Description |
| :--- | :--- | :--- | :--- | :--- |
| [`hardening/`](./hardening/) | SSH / Host Security | `sshd` | TCP 2222 | Hardened SSH configuration, root restrictions |
| [`dns/`](./dns/) | BIND9 DNS | `named` | UDP/TCP 53 | Authoritative for `innovate.lab` & recursive forwarder |
| [`dhcp/`](./dhcp/) | Kea DHCPv4 | `kea-dhcp4` | UDP 67 | Scoped dynamic IP lease allocation for LAN |
| [`fw/`](./fw/) | UFW Firewall & NAT | `ufw` / `iptables` | N/A | State-tracking firewall & packet masquerading |
| [`scripts/`](./scripts/) | Automation | Bash | N/A | Automated deployment and verification scripts |

---

## 4. Base OS & Netplan Prerequisites

To be deployed on ubuntu 26.04.1 LTS (Resolute Raccoon)
Before running deployment script:
From the deployment package replace MAC and ip address in "/etc/netplan/00-WAN.yaml"
From the deployment package replace MAC in "/etc/netplan/01-LAN.yaml" to match what they are assigned in your hypervisor.

Ensure you have an SSH key generated and place it in your "/home/\[username\]/.shh/authorized_keys" file. as password authentication will be disabled.
Ensure you are in the sudoers group before proceeding!
Once deployed SSH will be moved to port 2222. Reconnect on that port to regain access once disconnected.

The replaceDeployment.sh script will create a backup of any service files that made be replaced into \[PWD\]/OldDeploymentBackup/
be sure to run the verification script before deleting the backup in case you need to revert.

---

## 5. Automated Recovery & Verification

This appliance includes automated deployment and verification scripts located in [`/DeploymentPackage.tar`](/DeploymentPackage.tar):

* **Deployment / Disaster Recovery:**
  ```bash
    cd ~/
    wget https://github.com/WhiskersWatson/osys3030-network-services-template/raw/refs/heads/main/DeploymentPackage.tar
    tar -zxvf DeploymentPackage.tar.bz
    sudo replaceDeployment.sh
  ```
* **Automated Health Check & Verification:**
  ```bash
To verify all components and working properly;
From the deployment package run: sudo ./verifyDeployment.sh
  ```


---

## 6. Peer Review Audit
Ain't nobody got time for that.