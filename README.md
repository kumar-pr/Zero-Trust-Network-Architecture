# Zero-Trust Network Architecture

Design and implementation of a zero-trust-inspired headquarters–branch network for a semiconductor design house using Cisco Packet Tracer.

The network integrates role-based segmentation, least-privilege access control, redundant gateways, dynamic routing, encrypted inter-site communication and failover optimization.

---

## 1. Network Topology

The architecture consists of a headquarters network with redundant Layer-3 distribution switches, dual-homed access switches and a remote branch connected through a site-to-site IPsec VPN.

![Network Topology](02_Network_Topology/step5_topology_all_links_up.png)

### VLAN Segmentation

| VLAN | Department / Role | Subnet |
|---|---|---|
| 10 | Engineering | 192.168.10.0/24 |
| 20 | EDA Servers | 192.168.20.0/24 |
| 30 | Intellectual Property Vault | 192.168.30.0/24 |
| 40 | Guest Network | 192.168.40.0/24 |
| 99 | Administration | 192.168.99.0/24 |

The branch office operates on a separate subnet, 192.168.50.0/24.

---

## 2. Gateway Redundancy and Dynamic Routing

Hot Standby Router Protocol (HSRP) provides redundant default gateways across the headquarters VLANs.

- DSW1: Active gateway, priority 105.
- DSW2: Standby gateway, priority 100.
- Interface tracking reduces DSW1's priority by 10 when its uplink fails.
- Rapid PVST+ provides redundant Layer-2 connectivity.
- OSPF provides dynamic routing between the distribution switches and headquarters router.

### HSRP — Active Distribution Switch

![DSW1 HSRP Status](03_Routing_and_Redundancy/step3_dsw1_show_standby_brief.png)

### HSRP — Standby Distribution Switch

![DSW2 HSRP Status](03_Routing_and_Redundancy/step3_dsw2_show_standby_brief.png)

### Interface Tracking

![HSRP Tracking](03_Routing_and_Redundancy/step5_dsw1_hsrp_tracking.png)

### WAN Connectivity

![WAN Connectivity](03_Routing_and_Redundancy/step5_rhq_wan_pings.png)

### Internet Connectivity

![Engineering Internet Access](03_Routing_and_Redundancy/step5_engpc_ping_internet.png)

### Network Address Translation

Port Address Translation (PAT) enables internal hosts to access external networks while VPN traffic is exempted from translation.

![NAT Translations](03_Routing_and_Redundancy/step7_rhq_nat_translations.png)

---

## 3. Site-to-Site IPsec VPN

An IPsec tunnel provides encrypted communication between the headquarters and branch networks across a simulated ISP.

### Branch-to-EDA Server Connectivity

![VPN Connectivity](04_VPN/step6_brpc1_ping_eda_vpn.png)

### IPsec Security Associations

![IPsec Verification](04_VPN/step6_rhq_ipsec_sa.png)

---

## 4. Least-Privilege Access Control

Extended Access Control Lists (ACLs) enforce role-based restrictions across the VLANs.

The security policy consists of 17 rules, including explicit default-deny restrictions and exceptions for permitted traffic, DHCP and HSRP.

### Access Policy

| Source | Destination | Policy |
|---|---|---|
| Engineering | EDA Servers | Allow |
| Engineering | IP Vault | Deny |
| Guest | Internal Network | Deny |
| Guest | Internet | Allow |
| Branch | EDA Servers | Allow |
| Branch | IP Vault | Deny |
| Administrator | IP Vault | Allow |
| Administrator | Device Management | Allow |
| Engineering | Device Management | Deny |

### Engineering to IP Vault — Before ACL

![Before ACL](05_Access_Control/step7_before_eng_to_vault.png)

### Engineering to IP Vault — After ACL

![After ACL](05_Access_Control/step7_after_eng_to_vault.png)

The ACL prevents unauthorized access to the intellectual property vault while preserving permitted engineering traffic.

### Engineering to EDA Servers — Permitted

![Engineering Access](05_Access_Control/step7_after_eng_to_eda.png)

### Guest to EDA Servers — Blocked

![Guest Access Blocked](05_Access_Control/step7_after_guest_to_eda.png)

### Guest to Administration — Blocked

![Guest Administration Blocked](05_Access_Control/step7_after_guest_to_admin.png)

### Guest to IP Vault — Blocked

![Guest Vault Blocked](05_Access_Control/step7_after_guest_to_vault.png)

### Guest to Internet — Permitted

![Guest Internet Access](05_Access_Control/step7_after_guest_to_internet.png)

### Branch to EDA Servers — Permitted

![Branch EDA Access](05_Access_Control/step7_after_branch_to_eda.png)

### Branch to IP Vault — Blocked

![Branch Vault Blocked](05_Access_Control/step7_after_branch_to_vault.png)

### Administrator to IP Vault — Permitted

![Administrator Access](05_Access_Control/step7_after_admin_to_vault.png)

### HSRP Operation After ACL Deployment

![ACL and HSRP Verification](05_Access_Control/step7_dsw1_acls_hsrp_ok.png)

Additional before-and-after verification screenshots are available in the [Access Control directory](05_Access_Control/).

---

## 5. Secure Device Administration

Remote device management is restricted to SSH from the authorized administrative workstation. Telnet is disabled.

### Administrator SSH Access to Distribution Switch

![DSW1 SSH](06_SSH_Verification/step8_admin_ssh_dsw1.png)

### Administrator SSH Access to Headquarters Router

![Router SSH](06_SSH_Verification/step8_admin_ssh_rhq.png)

### Unauthorized Engineering SSH Access

![SSH Access Blocked](06_SSH_Verification/step8_eng_ssh_blocked.png)

All 13 policy and management-plane verification tests produced the expected outcomes.

---

## 6. Failover Analysis and OSPF Optimization

Network availability was evaluated using continuous ICMP probes from the branch workstation to the headquarters EDA server.

### Problem Identified

Restoring the active distribution switch's uplink caused more packet loss than disabling it.

The investigation identified HSRP preemption occurring before the OSPF adjacency reached the FULL state.

![OSPF Adjacency Investigation](07_Failover_Analysis/step9_dsw1_ospf_2way_then_full.png)

### Before Optimization

![Original Uplink Restoration](07_Failover_Analysis/step9_test1_run1_restore.png)

### OSPF Point-to-Point Configuration

The routed uplinks were configured as OSPF point-to-point networks to avoid unnecessary DR/BDR election.

![OSPF Configuration](07_Failover_Analysis/step9_fix_rhq_ospf_p2p.png)

### After Optimization

![Optimized Uplink Restoration](07_Failover_Analysis/step9_test1_fix_run1_restore.png)

### Experimental Results

| Scenario | Mean Lost ICMP Requests |
|---|---:|
| Original uplink failure | 1.2 |
| Original uplink restoration | 8.4 |
| Optimized uplink restoration | 4.0 |
| Distribution switch failure | 1.0 |
| Distribution switch recovery | 4.5 |

**OSPF point-to-point configuration reduced average uplink restoration packet loss by approximately 52%.**

### Complete Distribution Switch Failure

![Switch Failure](07_Failover_Analysis/step9_test2_run1_failure.png)

### Distribution Switch Recovery

![Switch Recovery](07_Failover_Analysis/step9_test2_run1_restore.png)

All additional experimental runs and diagnostic screenshots are available in the [Failover Analysis directory](07_Failover_Analysis/).

---

## 7. Network Implementation

The final Cisco Packet Tracer implementation is available below:

[Download Final Network Implementation](01_Network_Implementation/final/v9_acl.pkt)

Intermediate development versions document the implementation of cabling, VLANs, routing, DHCP, NAT, VPN and OSPF optimization.

[Development Stages](01_Network_Implementation/development/)

### Repository Structure

    Zero-Trust-Network-Architecture/
    ├── 01_Network_Implementation/
    ├── 02_Network_Topology/
    ├── 03_Routing_and_Redundancy/
    ├── 04_VPN/
    ├── 05_Access_Control/
    ├── 06_SSH_Verification/
    ├── 07_Failover_Analysis/
    └── README.md

---

## 8. Tools and Technologies

- Cisco Packet Tracer 9.0
- Cisco IOS
- IEEE 802.1Q VLANs and trunking
- HSRP
- Rapid PVST+
- OSPF
- DHCP
- NAT/PAT
- IPsec VPN
- Extended Access Control Lists
- SSH
- ICMP-based network performance analysis

## 9. Limitations

- All experiments were conducted in Cisco Packet Tracer.
- Failover performance is measured in lost ICMP requests, not real-world outage duration.
- The architecture implements network-layer zero-trust principles rather than a complete identity-based zero-trust framework.
- Production deployment would require stronger cryptographic configurations and additional authentication mechanisms.

## Key Results

| Performance Metric | Result |
|---|---:|
| Role-based VLAN segmentation | 5 VLANs |
| Security and administration tests | 13/13 passed |
| Uplink restoration packet loss reduction | 52% |
| Gateway redundancy | HSRP |
| Secure inter-site connectivity | IPsec VPN |
| Dynamic routing | OSPF |

**Key technologies:** VLANs · HSRP · OSPF · IPsec ·
ACLs · Rapid PVST+ · NAT/PAT · SSH

---
