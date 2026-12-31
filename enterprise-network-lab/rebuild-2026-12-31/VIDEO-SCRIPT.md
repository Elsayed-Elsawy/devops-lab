# Video Script — Enterprise Network Lab Rebuild

**By Elsayed Elsawy**

How to use this script: show the picture named in each scene, read the English lines slowly, and keep the watermark with your name on the video. Each scene is short on purpose, so the full video stays easy to watch. Total speaking time is about four to five minutes.

---

## Scene 1 — Opening

**Show:** `images/01-topology.png`

> Hello, I am Elsayed Elsawy.
> Last night, I rebuilt my enterprise network lab from zero.
> The goal was simple: build it again, test every stage, and understand every problem.
> The lab has a FortiGate firewall, a multilayer switch, four departments, a Windows domain controller, and a Rocky Linux server.

## Scene 2 — FortiGate and internet

**Show:** `images/02-fortigate-internet-ping.png`

> First, I configured the FortiGate.
> The WAN interface took its address from DHCP, and I created the policy from the LAN to the internet.
> Then I tested the connection with a ping.
> The result was zero percent packet loss, so the edge of the network was working.

## Scene 3 — VLANs and trunks

**Show:** `images/03-vlan-svi-interfaces.png`, then `images/04-mls-trunks.png`

> Next, I created four VLANs: IT, HR, DEV, and FIN.
> Every department has its own network and its own gateway on the multilayer switch.
> The links to the access switches are trunks, so they carry all the department VLANs together.

## Scene 4 — OSPF problem and fix

**Show:** `images/05-ospf-full.png`

> Then I configured OSPF between the FortiGate and the multilayer switch.
> At first, the neighbor did not come up.
> I checked the configuration, and I found the problem myself: I forgot to write the Router ID on the FortiGate.
> After I fixed it, the OSPF neighbor became FULL.
> This was a good troubleshooting lesson for me.

## Scene 5 — DHCP from the domain controller

**Show:** `images/06-dhcp-scopes.png`, then `images/07-it-pc-dhcp-gateway.png`

> The PCs take their IP addresses from the domain controller, not from static configuration.
> I created one DHCP scope for every department, and I used helper-address on the switch so the DHCP requests reach the server.
> The IT computer received an IP address, but it had no default gateway.
> The problem was the missing Router option in the DHCP scope.
> After I added the gateway option, the computer received the full configuration.

## Scene 6 — Rocky Linux server

**Show:** `images/08-rocky-internet-ping.png`, then `images/09-rocky-domain-join.png`

> After that, I built the Rocky Linux server.
> A server needs a static IP address, so I configured it with NetworkManager.
> After a restart, Rocky lost its IP address because the MAC address changed.
> I cleared the old MAC binding, and the address came back.
> Then I joined Rocky to my domain, elsayed.local, using realmd and SSSD.

## Scene 7 — Cockpit through the firewall

**Show:** `images/10-rocky-firewalld-cockpit.png`, `images/11-fortigate-vip-cockpit.png`, `images/12-fortigate-cockpit-policy.png`

> I installed Cockpit on Rocky to manage the server from a web GUI.
> I opened the Cockpit service in firewalld, and I created a Virtual IP on the FortiGate to reach Rocky from my laptop.
> I also created the firewall policy for this access.

## Scene 8 — Domain user and sudo

**Show:** `images/13-cockpit-overview.png`, then `images/18-cockpit-logs.png`

> I logged in to Cockpit with the domain administrator.
> The login worked, but administrative access failed.
> The logs told me the reason: the domain user was not in sudoers.
> I added Domain Admins to sudo, I checked the file with visudo, and then administrative access worked.
> Authentication and authorization are not the same thing.

## Scene 9 — FortiGate logs to Rocky

**Show:** `images/14-rsyslog-listening-514.png`, `images/15-cockpit-firewall-syslog.png`, `images/16-fortigate-syslog-settings.png`

> Next, I made Rocky the log server for the FortiGate.
> I configured rsyslog to listen on UDP port five one four.
> I opened the syslog service in the Rocky firewall from the Cockpit GUI.
> Then I told the FortiGate to send its logs to Rocky.

## Scene 10 — Logs arriving

**Show:** `images/17-fortigate-logs-on-rocky.png`

> This is the test.
> The FortiGate logs are arriving on Rocky in real time.
> I can see event logs and traffic logs.
> I can even see my own Cockpit session, accepted by the cockpit-in policy.
> The firewall and the Linux server are now working together.

## Scene 11 — Learning the GUI

**Show:** `images/19-rsyslog-service.png`, `images/20-cockpit-storage.png`, `images/21-software-updates.png`

> After the command line work, I learned every section of the Cockpit GUI.
> Overview, Logs, Networking, Services, Accounts, Storage, Applications, updates, and Terminal.
> For every page, I connected the GUI to the command behind it.
> In Services, for example, running means working now, and enabled means it starts automatically after a restart.

## Scene 12 — Time fix and closing

**Show:** `images/22-rocky-time-fixed.png`, then `images/01-topology.png`

> Finally, I fixed the Rocky time zone to Asia Riyadh from the GUI, and I tested it with the date command.
> This lab is my repetition training.
> I will rebuild it again and again, until I can build the full network alone, without help.
> Thank you for watching.
> I am Elsayed Elsawy.

---

## Short caption for the post

```text
𝗘𝗻𝘁𝗲𝗿𝗽𝗿𝗶𝘀𝗲 𝗡𝗲𝘁𝘄𝗼𝗿𝗸 𝗟𝗮𝗯 — 𝗥𝗲𝗯𝘂𝗶𝗹𝘁 𝗙𝗿𝗼𝗺 𝗭𝗲𝗿𝗼

Last night I rebuilt my enterprise lab from zero and tested every stage: FortiGate policies and OSPF, four department VLANs with trunks, DHCP from the domain controller, Rocky Linux joined to the domain, Cockpit access through a FortiGate Virtual IP, and FortiGate syslog delivered to Rocky in real time.

The best part was the troubleshooting: a missing OSPF Router ID, a missing DHCP gateway option, a NetworkManager MAC binding after restart, and a domain user missing from sudoers. Every problem was found from a test or a log.

Repetition is how I learn. Build it, test it, break it, fix it, and build it again.

#FortiGate #NetworkSecurity #CCNA #RockyLinux #ActiveDirectory #HomeLab
```
