# Network Monitoring and NOC Lab (Cisco Packet Tracer)

A two-site network where a NOC workstation and server monitor and securely manage the routers.

## Topology

![Packet Tracer topology](screenshots/topology.png)

```
NOC-SRV 192.168.10.10/24 ─┐                                              
                          SW1 ── G0/0 [R1] G0/1 ───── G0/1 [R2] G0/0 ── SW2 ── BR-PC 192.168.20.10/24
NOC-PC  192.168.10.20/24 ─┘      .10.1/24  10.0.0.1/30   10.0.0.2/30  .20.1/24
```

| Device | Interface | Address | Role |
|---|---|---|---|
| R1 (2911) | G0/0 | 192.168.10.1/24 | NOC gateway |
| R1 | G0/1 | 10.0.0.1/30 | Link to R2 |
| R2 (2911) | G0/0 | 192.168.20.1/24 | Branch gateway |
| R2 | G0/1 | 10.0.0.2/30 | Link to R1 |
| SW1 (2960) | VLAN 1 | 192.168.10.2/24 | NOC switch |
| SW2 (2960) | VLAN 1 | 192.168.20.2/24 | Branch switch |
| NOC-SRV | NIC | 192.168.10.10/24 | NTP, syslog, TACACS+ |
| NOC-PC | NIC | 192.168.10.20/24 | SNMP and SSH management |
| BR-PC | NIC | 192.168.20.10/24 | Branch user |

## What I configured

- **Routing:** single-area OSPF between the two sites
- **Monitoring:** SNMPv2c polling, NTP and centralized syslog
- **Authentication:** TACACS+ login on R1 and R2, with a local fallback account
- **Access control:** ACLs limiting router SNMP and SSH access to NOC-PC

## Results

### SNMP
NOC-PC reads R2's hostname. The same request from the branch PC times out.

![SNMP poll from NOC-PC succeeds](screenshots/snmp-noc-success.jpg)
![SNMP poll from BR-PC is blocked](screenshots/snmp-branch-blocked.jpg)
![ACL match counters on R1 and R2](screenshots/snmp-acl-counters.jpg)

### Syslog
NOC-SRV recorded R2's G0/0 going down and coming back up.

![Fault: R2 G0/0 administratively down](screenshots/syslog-fault.jpg)
![Recovery: R2 G0/0 up](screenshots/syslog-recovery.jpg)

### NTP
`show ntp status` on R1 reported: synchronized, stratum 2, reference 192.168.10.10.

![R1 synchronized to NOC-SRV](screenshots/ntp-status.jpg)

### SSH and TACACS+
- TACACS+ login worked on R1 and R2.
- The local fallback account worked on R1.
- SSH from the branch PC to R2 was refused.

![SSH from branch PC refused](screenshots/ssh-branch-refused.jpg)

## Troubleshooting tickets

### 1. Branch network unreachable
- **Symptom:** SNMP timed out and ping returned "Destination host unreachable".
- **Diagnosis:** R1 had no route to 192.168.20.0/24, although the OSPF neighbor was FULL and R2's OSPF configuration was correct.
- **Fix:** `clear ip ospf process`
- **Result:** ping succeeded.
- **Cause:** not confirmed; possibly stale OSPF state in the simulator.

### 2. SNMP replies dropped by an ACL
- **Symptom:** ping worked, but SNMP from NOC-PC still timed out.
- **Diagnosis:** Simulation mode showed R2's reply being dropped at R1 G0/1.
- **Cause:** the reply used destination port 161 and matched the `deny` line.
- **Fix:** added this line above the deny:
  `5 permit udp any host 192.168.10.20 eq snmp`
- **Result:** NOC-PC polling succeeded and the branch PC stayed blocked.

## Limitations and next steps

- SW1 and SW2 do not have the TACACS+ or SSH restrictions.
- The router ACLs do not stop BR-PC from polling SW2 on its own LAN.
- SNMPv2c sends the community string in clear text; SNMPv3 is preferred.
- The reply rule accepts UDP traffic to port 161 on NOC-PC from any source.
- Planned: rebuild in GNS3 with a Linux monitoring server and Python/Netmiko.

## Lab file

Open [`noc-monitoring-lab.pkt`](noc-monitoring-lab.pkt) in Cisco Packet Tracer.

Lab-only credentials (not used anywhere else):

| Access | Username | Password |
|---|---|---|
| Routers, via TACACS+ | `nocadmin` | `Tacacs123!` |
| Routers, local fallback (AAA unreachable) | `admin` | `NocLab123!` |
| Switches, local SSH | `admin` | `NocLab123!` |
| Router enable secret | | `Enable123!` |

TACACS+ shared key: `TacKey123`. SNMP read community: `NocRead`.
