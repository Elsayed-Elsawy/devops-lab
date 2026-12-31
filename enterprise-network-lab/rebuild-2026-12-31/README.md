# Enterprise Network Lab — From-Zero Rebuild

**Built and tested by Elsayed Elsawy — night of 30–31 December 2026**

This is a repetition lab. The goal was not to copy an old topology, but to rebuild an enterprise network from zero and prove every stage with a test: FortiGate at the edge, a multilayer switch in the core, four department VLANs, Windows Server for Active Directory/DNS/DHCP, and Rocky Linux as a domain-joined server and syslog collector.

A scene-by-scene narration script for recording this work is in [VIDEO-SCRIPT.md](VIDEO-SCRIPT.md).

## Topology

![Topology](images/01-topology.png)

- FortiGate connects to the multilayer switch (MLS) on a /30 transit network.
- Rocky Linux and Windows Server each connect to the MLS on their own /30 server network.
- Two access switches carry four departments: IT, HR, DEV, and FIN.
- Each department has its own VLAN and /24 network, with the gateway SVI on the MLS.

## Stage 1 — FortiGate edge and internet

The FortiGate WAN interface received its address by DHCP, a default route pointed to the provider gateway, and the LAN-to-WAN policy was created in the GUI.

**Test:** ping from FortiGate to a public DNS address succeeded with 0% packet loss.

![FortiGate internet ping](images/02-fortigate-internet-ping.png)

## Stage 2 — VLANs, SVIs, and trunks

Four VLANs were created for IT, HR, DEV, and FIN. The MLS holds the SVI gateway for each department, and the links to both access switches are 802.1Q trunks carrying the department VLANs.

![VLAN SVI interfaces](images/03-vlan-svi-interfaces.png)

![MLS trunks](images/04-mls-trunks.png)

## Stage 3 — OSPF between FortiGate and MLS

OSPF area 0 was configured in the FortiGate GUI and on the MLS. The first attempt did not form an adjacency. The root cause was found during troubleshooting: the FortiGate Router ID was still `0.0.0.0`. After setting a real Router ID and advertising the department and server networks, the adjacency came up.

**Test:** OSPF neighbor state reached **FULL/BDR**.

![OSPF FULL](images/05-ospf-full.png)

Lesson: dynamic routing only works when both sides advertise the networks the other side needs for the return path. The server networks had to be advertised as well as the department networks.

## Stage 4 — Active Directory, DNS, and DHCP from the domain controller

Windows Server runs AD DS and DNS for `elsayed.local`. DHCP was installed and authorized in Active Directory, with one scope per department VLAN. The MLS SVIs use `ip helper-address` so DHCP broadcasts from each VLAN reach the domain controller.

![DHCP scopes](images/06-dhcp-scopes.png)

The IT PC first received an address and DNS server, but no default gateway, so it could only reach its own subnet. The missing piece was DHCP Scope Option **003 Router**. After adding the gateway option and renewing the lease, the PC had its address, DNS, domain suffix, and gateway.

![IT PC DHCP with gateway](images/07-it-pc-dhcp-gateway.png)

Lesson: a DHCP lease is not complete just because the client has an IP address. Gateway and DNS options decide whether the client can actually leave its subnet and resolve names.

## Stage 5 — Rocky Linux server

Rocky Linux 9.9 was given a static address on its server network, because servers keep fixed addresses. After a PNETLab restart, Rocky lost its IP address: the virtual machine MAC address had changed, while the NetworkManager profile was still bound to the old MAC. Clearing the MAC binding and enabling autoconnect restored the address.

**Test:** Rocky pinged a public DNS address with 0% packet loss.

![Rocky internet ping](images/08-rocky-internet-ping.png)

Rocky was then joined to `elsayed.local` with realmd and SSSD.

**Test:** `realm list` showed the domain as a Kerberos member, and the domain administrator account resolved on Rocky.

![Rocky domain join](images/09-rocky-domain-join.png)

httpd, firewalld, and Cockpit were installed and enabled. The `http` and `cockpit` services were opened permanently in firewalld.

![firewalld services](images/10-rocky-firewalld-cockpit.png)

## Stage 6 — Cockpit access through FortiGate

Cockpit was published to the administrator laptop through a FortiGate Virtual IP with TCP port forwarding to Rocky on port 9090, protected by an inbound firewall policy.

![FortiGate VIP for Cockpit](images/11-fortigate-vip-cockpit.png)

![FortiGate Cockpit policy](images/12-fortigate-cockpit-policy.png)

The first domain login worked, but switching to administrative access failed. The Cockpit logs showed the reason: the domain user was not in sudoers. Domain Admins were added to a dedicated sudoers file, the file was validated with `visudo -c`, and administrative access then worked.

![Cockpit overview](images/13-cockpit-overview.png)

Lesson: domain authentication and local authorization are two different things. SSSD proves who the user is; sudoers decides what that user may do on the Linux server.

## Stage 7 — FortiGate syslog to Rocky

Rocky was turned into the log collector for the firewall:

1. rsyslog was configured with a dedicated receiver file listening on UDP 514 and writing FortiGate logs to `/var/log/fortigate.log`.
2. The configuration was validated before restarting the service.
3. The `syslog` service was opened in Rocky's firewall from the Cockpit GUI.
4. FortiGate Log Settings were set to send logs to Rocky's address. The GUI has no port field because FortiGate uses UDP 514 by default.

![rsyslog listening on 514](images/14-rsyslog-listening-514.png)

![Cockpit firewall syslog service](images/15-cockpit-firewall-syslog.png)

![FortiGate syslog settings](images/16-fortigate-syslog-settings.png)

**Test:** live FortiGate event and traffic logs arrived on Rocky, including the accepted Cockpit session through the `cockpit-in` policy. Sensitive identifiers in the screenshot are redacted.

![FortiGate logs arriving on Rocky](images/17-fortigate-logs-on-rocky.png)

## Stage 8 — Learning the Cockpit GUI section by section

After the CLI work, every Cockpit section was opened and connected back to the command or service behind it:

- **Overview** — health, CPU/memory usage, hostname, and system time.
- **Logs** — the journal, including the earlier sudoers failure that explained the administrative-access problem.
- **Networking** — interfaces and the firewall zones/services.
- **Services** — running now versus enabled at boot; rsyslog shown running and automatically starting.
- **Accounts** — local accounts only; domain users are managed in Active Directory, not here.
- **Storage** — disks, partitions, mount points, and free space.
- **Applications** — Cockpit add-on modules.
- **Software updates** — available updates, including security fixes, reviewed but not installed during the night session.
- **Terminal** — the same shell, inside the browser.

![Cockpit logs](images/18-cockpit-logs.png)

![rsyslog service in Cockpit](images/19-rsyslog-service.png)

![Cockpit storage](images/20-cockpit-storage.png)

![Software updates](images/21-software-updates.png)

Finally, Rocky's time zone was corrected to Asia/Riyadh from the GUI with automatic NTP time.

**Test:** `date` showed the correct Saudi time with the `+03` offset.

![Rocky time fixed](images/22-rocky-time-fixed.png)

## What this lab proves

- FortiGate GUI administration: interfaces, policies, Virtual IP port forwarding, OSPF, and syslog.
- Cisco switching and routing: VLANs, SVIs, 802.1Q trunks, routed ports, DHCP relay, and OSPF adjacency troubleshooting.
- Windows Server: AD DS, DNS, authorized DHCP, department scopes, and scope options.
- Rocky Linux: static networking with NetworkManager, domain join with realmd/SSSD, sudoers, firewalld, Cockpit, rsyslog, and time synchronization.
- Troubleshooting with evidence: Router ID, missing DHCP gateway option, NetworkManager MAC binding, and sudoers authorization were each found from a test or a log, not guessed.

## Honest status

This rebuild is still in progress. The stages above were tested as shown. Still to verify in the next repetition: every department PC end to end, saved switch configurations after restart, and the remaining Rocky services repeated from zero.
