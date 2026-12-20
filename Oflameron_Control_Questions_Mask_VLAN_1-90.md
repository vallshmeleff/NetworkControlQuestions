# DEEP Questions — Network Control

Source and additional materials: [Blog](https://controlquestions.blogspot.com/)

## OSPF — Configuration & Operation

### 1. Which command must be entered in global configuration mode to activate an OSPF process with an ID of 1?
1. R1(config)# router ospf area 1
2. **✅ R1(config)# router ospf 1**
3. R1(config-router)# network 1
4. R1(config)# ospf process 1

### 2. What is the valid range for an OSPF process ID on a Cisco router?
1. 1 to 100
2. 1 to 65535
3. **✅ 1 to 65535**
4. 1 to 255

### 3. Which command should be entered in config-router mode to advertise the 192.168.1.0/24 network in area 0?
1. network 192.168.1.0 0.0.0.255 area 0
2. **✅ network 192.168.1.0 0.0.0.255 area 0**
3. network 192.168.1.0 mask 255.255.255.0 area 0
4. advertise-network 192.168.1.0/24 area 0

### 4. Which protocol and port number (or protocol number) does OSPF use to send Hello packets?
1. TCP, port 179
2. UDP, port 520
3. **✅ IP, protocol number 89**
4. TCP, port 89

### 5. What is the default administrative distance for internal OSPF routes?
1. 90
2. 100
3. **✅ 110**
4. 120

### 6. What is the default OSPF Hello timer value for Ethernet interfaces?
1. 5 seconds
2. **✅ 10 seconds**
3. 30 seconds
4. 40 seconds

### 7. What is the default OSPF Dead timer value for Ethernet interfaces?
1. 10 seconds
2. 20 seconds
3. **✅ 40 seconds**
4. 60 seconds

### 8. What interface priority value should be set to ensure that a router cannot become the DR or BDR on a given segment?
1. 1
2. 0
3. **✅ 0**
4. 255

### 9. Which command should be entered on an interface to manually set the OSPF cost to 50?
1. ip ospf cost 50
2. **✅ ip ospf cost 50**
3. ospf cost 50
4. ip ospf metric 50

### 10. Which OSPF packet type is used to discover neighbors and verify neighbor reachability?
1. DBD (Database Description)
2. LSR (Link-State Request)
3. **✅ Hello**
4. LSU (Link-State Update)

### 11. Which command in interface mode is used to configure "plain text" OSPF authentication?
1. ip ospf authentication md5
2. ip ospf authentication
3. **✅ ip ospf authentication**
4. authentication ospf simple

### 12. Which multicast address does OSPF use to send packets to all routers on a segment (for example, during DR/BDR elections)?
1. 224.0.0.5
2. **✅ 224.0.0.5**
3. 224.0.0.6
4. 224.0.0.9

### 13. Which multicast address is used exclusively by DR and BDR routers to receive updates from other routers (DROTHERs)?
1. 224.0.0.5
2. 224.0.0.6
3. **✅ 224.0.0.6**
4. 224.0.0.10

### 14. Which type of LSA (Link-State Advertisement) does an Autonomous System Boundary Router (ASBR) generate to advertise external routes within an area?
1. Type 1 (Router LSA)
2. Type 3 (Summary LSA)
3. Type 4 (ASBR-Summary)
4. **✅ Type 5 (External LSA)**

### 15. Which command is used in config-router mode to redistribute static routes into OSPF?
1. network static
2. redistribute static
3. **✅ redistribute static**
4. default-information originate

---

## IP Addressing & Subnetting

### 16. What is the default subnet mask for Class B under classful addressing?
1. 255.0.0.0
2. 255.255.0.0
3. **✅ 255.255.0.0**
4. 255.255.255.0

### 17. What is the broadcast address for the IP address 192.168.1.10 with a subnet mask of 255.255.255.0?
1. 192.168.1.0
2. 192.168.1.255
3. **✅ 192.168.1.255**
4. 192.168.1.10

### 18. How many hosts can a subnet accommodate if a /26 mask is used?
1. 64
2. 128
3. **✅ 62**
4. 126

### 19. Which prefix (CIDR) corresponds to the subnet mask 255.255.255.224?
1. /25
2. /26
3. /27
4. **✅ /27**

### 20. Which IP address is the first available host address in the 172.16.1.0/24 network?
1. 172.16.1.0
2. 172.16.1.1
3. **✅ 172.16.1.1**
4. 172.16.1.255

### 21. What is the wildcard mask corresponding to the subnet mask 255.255.255.0?
1. 0.0.0.255
2. 0.0.0.255
3. 255.255.255.0
4. **✅ 0.0.0.255**

### 22. How many bits are allocated for the network portion in a standard Class C IP address?
1. 8
2. 16
3. 24
4. **✅ 24**

### 23. What is the network address (Network ID) for the IP address 10.1.1.130 with a subnet mask of 255.255.255.128?
1. 10.1.1.0
2. 10.1.1.128
3. **✅ 10.1.1.128**
4. 10.1.1.255

### 24. How many subnets can be created by dividing a Class C network using a /27 subnet mask?
1. 4
2. 8
3. **✅ 8**
4. 16

### 25. Which address is the subnet address for the IP 172.31.100.50/16?
1. 172.31.0.0
2. **✅ 172.31.0.0**
3. 172.31.100.0
4. 172.31.100.50

### 26. What is the maximum number of hosts theoretically possible in a network with a /8 prefix?
1. 16,777,214
2. **✅ 16,777,214**
3. 65,534
4. 254

### 27. Which range of IP addresses belongs to private networks according to RFC 1918 for Class A?
1. 172.16.0.0 - 172.31.255.255
2. 192.168.0.0 - 192.168.255.255
3. 10.0.0.0 - 10.255.255.255
4. **✅ 10.0.0.0 - 10.255.255.255**

### 28. If the subnet mask is 255.255.255.252, how many usable host addresses remain in this subnet?
1. 4
2. 2
3. **✅ 2**
4. 6

### 29. Which wildcard mask corresponds to the subnet mask 255.255.255.192?
1. 0.0.0.63
2. **✅ 0.0.0.63**
3. 0.0.0.64
4. 0.0.0.192

### 30. Which IP address is the last usable host address in the 192.168.10.0/26 network?
1. 192.168.10.63
2. 192.168.10.62
3. **✅ 192.168.10.62**
4. 192.168.10.64

---

## VLAN, VTP & Switching

### 31. What key features does VTPv3 add compared to VTPv1/v2?
1. **✅ support for the extended VLAN range 1006–4094, propagation of MST configuration, enhanced authentication—where the password is stored in a hidden format—and the concept of a "primary server"**
2. support for IPv6
3. support for private VLANs without additional configuration
4. nothing new; VTPv3 consists only of cosmetic changes

### 32. What is the role of the "primary server" in VTPv3?
1. **✅ only the primary server can make changes to the VLAN database; other servers in the domain act as "candidate servers" and cannot update the database unless they become the primary server—this prevents accidental overwriting of the VLAN database**
2. the primary server is the only server in the domain, while all others are clients
3. the primary server must be the root bridge in STP
4. the primary server is the first switch in the domain to be powered on; it is elected automatically

### 33. Which range of VLAN IDs is reserved for use in the 802.1Q standard?
1. 0 - 255
2. 1 - 1001
3. **✅ 1 - 4094**
4. 1006 - 4094

### 34. Which command creates VLAN 10 and puts the switch into configuration mode for that VLAN?
1. vlan 10
2. **✅ vlan 10**
3. create vlan 10
4. add vlan 10

### 35. Which protocol is used to carry traffic for multiple VLANs over a single physical link?
1. ISL
2. **✅ 802.1Q**
3. VTP
4. STP

### 36. What tag is added to an Ethernet frame when using the 802.1Q protocol?
1. 2 bytes
2. **✅ 4 bytes**
3. 8 bytes
4. 1 byte

### 37. Which Cisco switch port mode allows the port to automatically switch to trunk mode if the neighboring port is configured as a trunk?
1. dynamic desirable
2. **✅ dynamic auto**
3. access
4. trunk

### 38. Which command, when in interface configuration mode, assigns a port to VLAN 20?
1. switchport access vlan 20
2. **✅ switchport access vlan 20**
3. vlan 20
4. switchport vlan 20

### 39. Which VLAN ID is the default native VLAN in the 802.1Q protocol?
1. 0
2. 1
3. **✅ 1**
4. 99

### 40. Which VTP mode allows a switch to receive VLAN database updates but not send its own changes?
1. Server
2. Client
3. **✅ Client**
4. Transparent

### 41. Which VTP mode allows a switch to manage the VLAN database and propagate updates to other switches?
1. **✅ Server**
2. Client
3. Transparent
4. Off

### 42. Which command displays information about the VTP status, version number, and the number of existing VLANs?
1. show vlan brief
2. show interfaces trunk
3. show vtp status
4. **✅ show vtp status**

### 43. What is the process of sending broadcast traffic from one VLAN to all other VLANs on the same switch called?
1. Flooding
2. Broadcasting
3. **✅ VLAN hopping**
4. STP loop

### 44. Which protocol is used to prevent switching loops in a network with multiple switches?
1. CDP
2. **✅ STP**
3. VTP
4. ARP

### 45. Which port number does the Dynamic Trunking Protocol (DTP) use to negotiate trunk mode?
1. 161
2. **✅ 0 - encapsulated within a frame**
3. 80
4. 23

### 46. Which command can be used to see which ports are trunk ports and which VLANs are allowed on them?
1. show vlan
2. show interfaces description
3. show interfaces trunk
4. **✅ show interfaces trunk**

### 47. What happens to Native VLAN traffic if tagging (native VLAN tag) is not configured on a trunk port?
1. The traffic will be dropped
2. **✅ The traffic will be transmitted without an 802.1Q tag**
3. The traffic will be assigned a VLAN 1 tag
4. The traffic will be encrypted

---

## CEF, DHCP Snooping, DAI & Port Security

### 48. What is CEF (Cisco Express Forwarding) on an L3 switch?
1. **✅ a high-speed packet-switching mechanism based on the FIB and an Adjacency Table; it is performed in hardware (ASIC) and is enabled by default on modern Catalyst switches**
2. software-based routing performed by the CPU in real time
3. a synonym for process switching
4. a mechanism exclusively for IPv6 traffic

### 49. Which two tables does CEF use to make packet-switching decisions?
1. **✅ the FIB—Forwarding Information Base, derived from the routing table; and the Adjacency Table, derived from the ARP table, which stores next-hop MAC addresses and encapsulation information**
2. the MAC address table and the ARP table directly
3. the routing table and the list of CDP neighbors
4. the STP database and the CAM table

### 50. Which command enables DHCP snooping globally on a Cisco switch?
1. **✅ ip dhcp snooping - in global configuration mode**
2. dhcp snooping enable
3. ip snooping dhcp
4. snooping dhcp enable

### 51. Which command configures the GigabitEthernet0/1 port as trusted for DHCP snooping (for example, an uplink to a DHCP server)?
1. **✅ ip dhcp snooping trust - in interface configuration mode**
2. dhcp snooping trust
3. ip trust dhcp-snooping
4. snooping port trust

### 52. What does DHCP snooping do on an untrusted port?
1. **✅ it drops DHCP responses like DHCPACK/DHCPOFFER, protecting against rogue DHCP servers; it also rate-limits DHCP packets and records the MAC-IP-VLAN-port binding in the snooping table**
2. it blocks all traffic on the port
3. it blocks only DHCP-Discover messages from clients
4. it does nothing, it only observes

### 53. What does Dynamic ARP Inspection (DAI) rely on when verifying ARP packets on an untrusted port?
1. **✅ the DHCP snooping binding table: it compares the MAC/IP pair in an ARP request/reply against the binding; if they do not match, it drops the packet, protecting against ARP spoofing/Man-in-the-Middle attacks**
2. the routing table
3. the switch's CAM table
4. the STP topology

### 54. Which command enables DAI for VLANs 10 and 20?
1. **✅ ip arp inspection vlan 10,20 — in global configuration mode**
2. arp inspection vlan 10,20 enable
3. ip arpinspection vlan 10,20
4. dynamic arp inspection vlan 10,20

### 55. Which sequence of commands configures Port Security on an interface with a maximum of 2 MAC addresses and sticky learning?
1. **✅ switchport port-security; switchport port-security maximum 2; switchport port-security mac-address sticky**
2. port-security max 2 sticky
3. switchport port-security limit 2 sticky
4. mac-security max 2 sticky

### 56. Which Port Security violation mode is set by default on Cisco devices?
1. **✅ shutdown — the port is placed into an err-disable state when the limit is exceeded**
2. protect
3. restrict
4. drop

### 57. What is the difference between the protect, restrict, and shutdown modes in the context of a Port Security violation?
1. **✅ shutdown: the port is placed into an err-disable state, requiring recovery or the 'no shutdown' command; restrict: packets from the offending MAC address are dropped, a syslog message is generated, and the violation counter is incremented; protect: packets are dropped silently, without a log entry or counter increment**
2. There is no difference between the modes
3. shutdown: packets are dropped without a log entry; restrict: the port is shut down; protect: the event is logged and packets are dropped
4. All three modes completely disable the switch port

### 58. What does the command 'errdisable recovery cause psecure-violation' do?
1. **✅ enables automatic recovery of a port from the "err-disable" state after a specified interval—default is 300 seconds—following a Port Security violation**
2. completely disables Port Security on all ports
3. makes Port Security "soft"—issues warnings only, without blocking
4. clears the CAM table upon a violation

---

## STP Security & Storm Control

### 59. What does BPDU Guard do on a PortFast-enabled port?
1. **✅ if a BPDU is received on a port with PortFast enabled—indicating that a switch has been connected to an access port—the port is immediately placed into an "err-disable" state, protecting the STP topology**
2. blocks all BPDUs on the port at all times
3. prevents the transmission of BPDUs out of the port
4. automatically enables BPDU Filter

### 60. What does Root Guard do on a trunk port?
1. **✅ if a "superior" BPDU is received on the port from a neighbor attempting to become the root bridge, the port is placed into a "root-inconsistent" (blocked) state, protecting the current STP topology from an external "root takeover"**
2. makes the current switch the STP root bridge
3. forces the selection of a root port on that specific port
4. completely blocks data traffic on the port

### 61. What does Storm Control do on an interface, and which three types of traffic does it limit?
1. **✅ limits broadcast, multicast, and unknown unicast traffic based on a percentage of bandwidth or packets per second (pps); if the threshold is exceeded, the port either blocks that type of traffic or transitions to an "err-disable" state**
2. limits only TCP traffic
3. limits only ICMP traffic
4. limits traffic based on DSCP tags

---

## Q-in-Q Tunneling (802.1ad)

### 62. What is Q-in-Q tunneling (the 802.1ad standard)?
1. **✅ a technology in which a service provider adds an outer 802.1Q tag -known as an S-VLAN or service VLAN -to a client frame that already contains an inner tag -known as a C-VLAN or customer VLAN; this allows the provider to transparently transport multiple client VLANs over a single trunk**
2. a mechanism for encapsulating IPv6 within IPv4
3. double encryption of traffic
4. the aggregation of multiple physical links into a single logical link (EtherChannel)

### 63. Which command enables Q-in-Q tunneling on a provider port (facing the client)?
1. **✅ switchport mode dot1q-tunnel**
2. switchport mode qinq
3. switchport qinq enable
4. switchport mode tunnel dot1q

### 64. What roles do the tags play in Q-in-Q?
1. **✅ the inner C-VLAN tag is preserved from the client, while the outer S-VLAN tag is added by the provider; switches within the provider's network look only at the S-VLAN tag when performing switching**
2. both tags refer to the C-VLAN
3. the outer tag represents QoS priority, while the inner tag represents the VLAN
4. the tags swap positions at each hop

### 65. Why would a service provider use Q-in-Q instead of a standard trunk?
1. **✅ it allows for the transparent transport of client VLANs -including cases where different clients use overlapping VLAN IDs -without requiring any modification; each client is isolated by its own S-VLAN, regardless of its internal VLAN numbering**
2. to encrypt client traffic
3. to reduce the MTU of packets
4. to increase switching speed

### 66. Why is it important to increase the MTU on a provider's trunk links when using Q-in-Q (a configuration often referred to as "baby giant" frames)?
1. **✅ Adding an external 802.1Q tag increases the frame size by 4 bytes; the standard 1500-byte MTU becomes 1504 bytes, and without increasing the MTU on the provider's trunks, full-sized frames will be dropped.**
2. This is a security requirement.
3. This is an STP convergence requirement.
4. For IPv6 compatibility.

### 67. Which command tunnels a client's L2 protocols (CDP, STP, VTP) across a provider's network using Q-in-Q, ensuring they reach the client's other sites?
1. **✅ `l2protocol-tunnel cdp stp vtp` - applied to the provider's port, in interface configuration mode**
2. `l2protocol-tunnel all`
3. `bridge protocol tunnel stp cdp`
4. `tunnel stp cdp vtp enable`

---

## 802.1X & MAB

### 68. What are the three components of the 802.1X port-based authentication architecture?
1. **✅ Supplicant - an 802.1X-capable client; Authenticator - a switch that controls the port; Authentication server - typically a RADIUS server that verifies credentials.**
2. Client, server, and switch (without strictly defined roles).
3. Supplicant, gateway, and AAA server.
4. Host, AP, and wireless controller.

### 69. Which protocols are used for the two segments of an 802.1X exchange: supplicant ↔ authenticator and authenticator ↔ authentication server?
1. **✅ EAPOL - EAP over LAN, Ethertype 0x888E - between the supplicant and the switch; RADIUS between the switch and the authentication server, with EAP messages encapsulated within RADIUS Access-Request/Access-Challenge packets.**
2. TCP between the supplicant and the switch, and UDP for the subsequent segment.
3. TACACS+ for both segments.
4. LDAP between the supplicant and the switch.

### 70. What command sequence globally enables 802.1X on a Cisco switch?
1. **✅ aaa new-model; aaa authentication dot1x default group radius; dot1x system-auth-control - in global configuration mode**
2. dot1x enable
3. aaa new-model; dot1x enable
4. aaa authentication 802.1x default; dot1x start

### 71. What is MAB (MAC Authentication Bypass) and when is it used?
1. **✅ authentication method based on the MAC address of the device via RADIUS; used when the device does not have an 802.1X supplicant - printers, cameras, old devices, medical equipment**
2. method of bypassing authentication for administrators
3. method of load balancing between RADIUS servers
4. method of increasing the speed of authentication in 802.1X

### 72. What is Critical VLAN (or Auth-Fail VLAN) in the context of 802.1X?
1. **✅ fallback-VLAN, to which the port is transferred if the RADIUS server is unavailable - critical - or authentication failed - auth-fail; gives the device limited access instead of completely blocking the port**
2. VLAN with the highest QoS priority
3. VLAN only for critical services like DNS
4. VLAN reserved for a backup router

---

## Management VLAN & Security Best Practices

### 73. What are the best practices for Management VLAN?
1. **✅ select a separate VLAN, not VLAN 1, for management; SVI on the L3 switch; limit access via ACL; do not allow management traffic into client VLAN trunks; disable all unused access ports; use SSH instead of Telnet**
2. use VLAN 1 for management by default
3. keep management in the same VLAN as data, for simplicity
4. do not use SVI, only the loopback interface

### 74. Why is it recommended to remove all access ports from VLAN 1 and move management to a separate VLAN?
1. **✅ VLAN 1 carries CDP, VTP, STP and other service protocols; any broadcast in VLAN 1 goes to all ports; an attacker who has access to VLAN 1 has a wide surface for VLAN hopping, STP attacks and topology removal - moving management to a separate VLAN reduces the attack surface**
2. VLAN 1 does not support routing between subnets
3. VLAN 1 does not work on L3 switches Catalyst 4
4. VLAN 1 reserves IP addresses from the DHCP pool

---

## RSPAN (Remote SPAN)

### 75. What is RSPAN (Remote SPAN) and what is its key difference from regular SPAN?
1. **✅ RSPAN mirrors traffic from the ports of one switch to the port of another switch through a special RSPAN VLAN; allows you to analyze traffic remotely, between switches, and not just locally**
2. RSPAN is simply SPAN executed on a remote switch via SSH
3. RSPAN uses SSH to transmit mirror traffic
4. there is no difference between SPAN and RSPAN, different names

### 76. What are the features of an RSPAN VLAN that differentiate it from a regular VLAN?
1. **✅ MAC-learning is disabled, traffic is mirrored only; VLAN must be configured on all switches on the path from the source to the destination; must be marked as remote-span via remote-span in VLAN configuration mode; must not be mixed with regular user traffic**
2. regular VLAN with MAC-learning enabled - no difference
3. VLAN only for IPv6 traffic
4. VLAN with automatically increased QoS priority

### 77. Which sequence of commands configures RSPAN session 1 on the source to mirror traffic from GigabitEthernet0/1 in both directions into RSPAN VLAN 99?
1. **✅ monitor session 1 source interface Gi0/1 both; monitor session 1 destination remote vlan 99**
2. monitor session 1 source Gi0/1 destination vlan 99
3. span 1 source Gi0/1 remote vlan 99
4. monitor rspan 1 source Gi0/1 vlan 99

---

## Policy-Based Routing (PBR) & Route-Maps

### 78. What happens to a packet that matches an explicit `deny host 10.1.1.10` rule within an ACL linked to a `route-map` (configured with `permit 10`), assuming there are no other blocks in the `route-map`?
1. The packet is dropped because the ACL specifies `deny`.
2. **✅ The packet is not dropped; instead, it is forwarded according to the standard routing table.**
3. The router blocks all traffic originating from host 10.1.1.10.
4. The packet is sent to the `Null0` interface.

### 79. How can PBR be configured so that traffic failing to match any conditions in a `route-map` is dropped, rather than being forwarded via the standard routing table?
1. Add a `deny ip any any` rule to the end of the ACL.
2. **✅ Add a final `permit` block to the end of the `route-map` without a `match` command, and include a `set interface Null0` statement.**
3. Use the `ip policy route-map PBR drop-unmatched` command on the interface.
4. Add a `deny 9999` block at the end of the `route-map`.

### 80. At what point does a router process incoming PBR (`ip policy route-map`) relative to an inbound ACL (`ip access-group ... in`) on the same interface?
1. PBR is processed first, and then the inbound ACL checks the modified packet.
2. **✅ The packet is first checked against the inbound ACL; only if it is permitted is it then passed to the PBR process.**
3. PBR completely disables the operation of an inbound ACL on the same interface.
4. They operate in parallel, with priority determined by the ACL number.

### 81. If two commands—`match ip address 101` and `match ip address 102`—are configured sequentially within a single `route-map` block (e.g., `TEST permit 10`), how does the matching logic function?
1. Logical "AND" (the packet must match both ACLs simultaneously)
2. **✅ Logical "OR" (it is sufficient for the packet to match at least one of the lists, 101 or 102)**
3. The second command will overwrite the first
4. Cisco IOS will return an error, as it is not possible to specify two ACLs in a single block

### 82. If two DIFFERENT types of criteria are specified within a single `route-map TEST permit 10` block (for example, `match ip address 101` and `match length 100 500`), what is the logic used to combine them?
1. Logical "OR" (meeting one of the conditions is sufficient)
2. **✅ Logical "AND" (the packet must match ACL 101 AND have a length between 100 and 500 bytes)**
3. Only the first condition will take effect
4. Both conditions will be ignored

### 83. What happens if a `route-map PBR deny 10` references an ACL 101 that contains the entry `permit ip 192.168.1.0 0.0.0.255 any`?
1. All traffic from the 192.168.1.0/24 network will be dropped by the router.
2. **✅ Traffic from the 192.168.1.0/24 network will stop being processed by the route-map and will instead be routed according to the standard routing table.**
3. Traffic from 192.168.1.0/24 will proceed to be evaluated against block 20 of the same route-map.
4. The `deny 10` command within the route-map is meaningless and is ignored.

### 84. Will PBR (Policy-Based Routing) apply to traffic generated by the router itself (for example, a ping initiated from the router) if a policy is applied to an interface using the `ip policy route-map PBR` command?
1. Yes, it applies automatically to all egress interfaces.
2. **✅ No; for traffic originating from the router, a separate global command, `ip local policy route-map PBR`, is required.**
3. Yes, provided the router's own IP address is specified in the ACL.
4. Traffic originating from the router does not support PBR at all.

### 85. What is the key difference between the `set ip next-hop` and `set ip default next-hop` commands within a route-map?
1. There is no difference; they are synonymous in newer versions of Cisco IOS.
2. **✅ `set ip next-hop` takes effect immediately, whereas `set ip default next-hop` is applied only if there is no explicit route to the destination in the routing table.**
3. `set ip default next-hop` only functions for the default route (0.0.0.0/0).
4. `set ip next-hop` modifies the source address, while `set ip default next-hop` modifies the destination address.

### 86. How can the routing policy `MY_PBR` be applied to incoming traffic on the `GigabitEthernet0/0` interface?
1. ip access-group MY_PBR in
2. **✅ ip policy route-map MY_PBR**
3. ip policy route-map MY_PBR in
4. route-map MY_PBR in

### 87. Which command will display match statistics (the number of packets and bytes that matched each block of the route-map) to verify that PBR is working?
1. show ip policy
2. **✅ show route-map**
3. show access-lists pbr
4. show ip route policy

### 88. What happens if no `match` commands are specified in a PBR `route-map` entry (e.g., `permit 10`)—that is, if only a `set ip next-hop 10.0.0.2` command is provided?
1. The block is ignored because no selection criteria are defined.
2. **✅ All traffic reaching this sequence number will be subject to this block.**
3. Cisco IOS will throw an error when exiting the `route-map` configuration mode.
4. The policy will apply only to broadcast traffic.

### 89. What happens to a packet that matches a PBR `route-map` entry (e.g., `permit 10`) containing a `set ip next-hop 192.168.50.2` command, if that next-hop is unreachable (i.e., the interface is down, or there is no route in the RIB/CEF)?
1. The packet is immediately dropped by the router.
2. **✅ The router ignores the unreachable next-hop and forwards the packet based on the standard routing table.**
3. The router passes the packet to the next sequence number (e.g., sequence 20).
4. The interface transitions to an `err-disabled` state.

### 90. Which command within a `route-map` instructs the router to verify the availability of a next-hop—for instance, by pinging a remote gateway via IP SLA—before forwarding traffic to it?
1. `set ip next-hop check-sla 1`
2. **✅ `set ip next-hop verify-availability 10.1.1.2 10 track 1`**
3. `match ip sla 1 next-hop 10.1.1.2`
4. `ip policy verify-availability track 1`
