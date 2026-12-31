# Comprehensive Enterprise Lab — FortiGate, Active Directory, Linux, SD-WAN

A hands-on PNETLab topology I built and tested stage by stage. One
multilayer switch routes between three VLANs, a FortiGate controls
internet access across two WAN links, a Windows domain controller
provides identity and addressing, and an Ubuntu node runs network
services, log collection, configuration backups and security scans.

**Video walkthrough:** [One Enterprise Lab, Built Step by Step (LinkedIn)](https://www.linkedin.com/feed/update/urn:li:activity:7543091876640219136/)

## Topology

```text
Internet (WAN 1)        Internet (WAN 2)
        \                    /
         FortiGate — SD-WAN zone (port1 + port3)
            | port2: 192.168.1.1/24
   Multilayer Switch (192.168.1.2/24)
     |-- VLAN 2 Servers  192.168.2.0/24  -> DC01 192.168.2.2
     |-- VLAN 3 Users    192.168.3.0/24  -> PC01 (DHCP)
     |-- VLAN 4 Linux    192.168.4.0/24  -> Ubuntu 192.168.4.2
```

The switch holds the SVI gateway for each VLAN (.1) and a default
route toward the FortiGate. The FortiGate holds return routes for
the three VLAN networks through the switch.

## What I built and verified

- **FortiGate** — internet policy with NAT, security profiles
  (antivirus, web filtering, application control), SSL deep
  inspection and logging; DNAT (VIP) tested with hit counts and logs.
- **SD-WAN** — two WAN interfaces in one zone, a performance SLA
  health check, and a Best Quality rule. Failover tested by
  disconnecting each WAN cable in turn: internet ping kept working.
- **Windows Server (DC01)** — promoted to a domain controller for a
  new forest, `elsayed.local`, with AD DS and DNS.
- **DHCP** — scope for the Users VLAN, relayed by the switch with
  `ip helper-address`. PC01 first received an APIPA address because
  the DHCP server was not yet authorized in the domain; after
  authorizing it, PC01 received a DHCP address, joined the domain,
  and ping tests passed.
- **Ubuntu node** — static address configured with systemd-networkd;
  disk enlarged to 20G with swap and journal limits for heavier work.
- **Linux web server** — Apache2 with a custom page, verified from
  PC01 across VLANs.
- **Linux monitoring** — reachability checks to the FortiGate and DC01.
- **Syslog** — FortiGate traffic logs received live on Linux
  (rsyslog, UDP 514).
- **Configuration backup** — TFTP server on Linux; the FortiGate
  sent its configuration with `execute backup config tftp`, verified
  on Linux.
- **Automation** — a daily automation stitch runs the backup
  automatically; tested manually and the file timestamp updated.
- **VAPT practice (beginner)** — scanned the lab with Nmap, found
  SMBv1 enabled on a Windows host, disabled it, and rescanned to
  confirm it was gone.

## Skills practiced

FortiGate policy, NAT and SD-WAN · VLANs and inter-VLAN routing ·
DHCP relay · Active Directory, DNS and DHCP on Windows Server ·
Linux services (Apache, rsyslog, TFTP) · FortiGate automation ·
Nmap scanning and remediation

## Related LinkedIn lab posts

- [One Enterprise Lab, Built Step by Step — video](https://www.linkedin.com/feed/update/urn:li:activity:7543091876640219136/)
- [FortiGate HA + Dual Core + OSPF + Active Directory](https://www.linkedin.com/feed/update/urn:li:activity:7540929391267037184/)
- [SSL VPN Remote Access on FortiGate](https://www.linkedin.com/feed/update/urn:li:activity:7540594673329999872/)
- [Mini Enterprise Data Center](https://www.linkedin.com/feed/update/urn:li:activity:7541647527016656897/)
- [IPsec Site-to-Site VPN Between HQ and Branch](https://www.linkedin.com/feed/update/urn:li:activity:7540553236508868609/)
- [From Scanning to Remediation: A Hands-On VAPT Lab](https://www.linkedin.com/feed/update/urn:li:activity:7542507672319782912/)
- [MediCore Smart Hospital](https://www.linkedin.com/feed/update/urn:li:activity:7538113342687731712/)

## Screenshots

![Apache default page](apache-default-page.png)

![Custom page](apache-custom-page.png)

![Linux monitoring](linux-monitoring.png)

## Rocky Linux (Red Hat family)

I added Rocky Linux 9 to the same topology, beside Ubuntu, to learn the Red Hat family hands-on. I installed the web server with `dnf` (package name `httpd`), enabled it with systemctl, and opened my custom page from the Windows client across VLANs.

- Ubuntu: `apt`, package `apache2`
- Rocky: `dnf`, package `httpd`
### Rocky Linux — domain, SSH, Samba and Cockpit

- Joined Rocky Linux to the `elsayed.local` Active Directory domain with `realmd` and `sssd`, and verified the computer object in Active Directory Users and Computers.
- Gave Domain Admins sudo access on Rocky and verified it with `sudo whoami`.
- Secured SSH with an ed25519 key for the domain user and disabled root SSH login (`PermitRootLogin no`, verified with `sshd -T`).
- Shared a folder from Rocky with Samba in ADS mode, protected by domain credentials. Opened the share from PC01, created a file there, and verified the file on Rocky.
- Installed the Cockpit web GUI on Rocky, opened it with the domain user, and reached it from my laptop through a FortiGate VIP and firewall policy. The GUI shows the same services and firewall rules I configured from the CLI.
- Video (with watermark): https://www.linkedin.com/feed/update/urn:li:activity:7543802632901902336/

### From-zero rebuild — 30–31 December 2026

I rebuilt the enterprise lab from zero as repetition training: FortiGate OSPF to the multilayer switch, four department VLANs, DHCP scopes from the domain controller, Rocky Linux domain join, Cockpit through a FortiGate VIP, and FortiGate syslog delivered to Rocky. Full stage report, screenshots, and video script: [rebuild-2026-12-31](rebuild-2026-12-31/README.md).
