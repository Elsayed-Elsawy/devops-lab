# Comprehensive Enterprise Lab — FortiGate, Active Directory, Linux

A hands-on PNETLab topology I built and tested stage by stage. One
multilayer switch routes between three VLANs, a FortiGate controls
internet access, a Windows domain controller provides identity and
addressing, and an Ubuntu node runs network services and security
scans.

## Topology

```text
Internet
   |
FortiGate (port2: 192.168.1.1/24)
   |
Multilayer Switch (192.168.1.2/24)
   |-- VLAN 2 Servers  192.168.2.0/24  -> DC01 192.168.2.2
   |-- VLAN 3 Users    192.168.3.0/24  -> PC01 (DHCP)
   |-- VLAN 4 Linux    192.168.4.0/24  -> Ubuntu 192.168.4.2
```

The switch holds the SVI gateway for each VLAN (.1) and a default
route toward the FortiGate. The FortiGate holds return routes for
the three VLAN networks through the switch.

## What I built and verified

- **FortiGate** — internet policy with NAT, security profiles, deep
  inspection and logging; DNAT (VIP) tested with hit counts and logs.
- **Windows Server (DC01)** — renamed, given a static address, and
  promoted to a domain controller for a new forest, `elsayed.local`,
  with AD DS and DNS.
- **DHCP** — scope for the Users VLAN (192.168.3.10–100, gateway
  192.168.3.1, DNS DC01). The switch relays requests from VLAN 3 to
  DC01 with `ip helper-address`.
- **Troubleshooting** — PC01 first received an APIPA address
  (169.254.x.x). The cause was that the DHCP server was not yet
  authorized in the domain. After authorizing it, PC01 received a
  DHCP address and ping tests passed.
- **Domain join** — PC01 was renamed, joined `elsayed.local`, and I
  signed in with a domain account (`elsayed\Administrator`).
- **Ubuntu node** — static address 192.168.4.2/24 configured with
  systemd-networkd; gateway and internet ping tests passed.
- **VAPT practice (beginner)** — scanned the lab with Nmap from the
  Ubuntu node, found SMBv1 enabled on a Windows host, disabled it,
  and rescanned to confirm it was gone.
- **Linux web server** — installed Apache2 on the Ubuntu node and
  replaced the default page with a custom page. Verified from PC01
  in the Users VLAN: the page loads across VLANs.

## In progress

- Confirming FortiGate system DNS points to DC01 (primary) with a
  public resolver as secondary.

## Skills practiced

FortiGate policy and NAT · VLANs and inter-VLAN routing · DHCP relay
· Active Directory, DNS and DHCP on Windows Server · Linux static
networking · Nmap scanning and remediation


## Related LinkedIn lab posts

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

