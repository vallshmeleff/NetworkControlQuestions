# DEEP Questions — Network Control (Expanded)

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

---

## ACL Fundamentals

### 29. What wildcard mask corresponds to the /26 prefix?
1. 0.0.0.63
2. **✅ 0.0.0.63**
3. 0.0.0.192
4. 0.0.0.255

### 30. Where is it recommended to place an extended ACL according to Cisco best practices?
1. Closer to the input interface
2. **✅ Closer to the traffic source**
3. Closer to the destination
4. On the outbound interface

### 31. In what order are ACL lines processed if the sequence function is not enabled?
1. Bottom to top
2. **✅ Top to bottom**
3. Alphabetical order
4. Random order

### 32. What happens to traffic that doesn't match any ACL lines?
1. Will be allowed
2. **✅ Will be rejected by implicit deny any**
3. Will end up in the log queue
4. ACL will return an error

### 33. What type of ACL allows you to filter by source, destination, protocol, and port?
1. Standard
2. **✅ Advanced**
3. Reflexive
4. Dynamic

### 34. What type of ACL filters traffic only by the source address and does not block the establishment of a TCP session for return traffic?
1. Standard (1–99, 1300–1999)
2. Extended (100–199, 2000–2699)
3. **✅ Standard with established**
4. Named

### 35. The extended ACL says permit tcp any any established. What happens to the SYN packet of the incoming session?
1. **✅ Will be discarded because the ACK/RST flag is not set**
2. Will be allowed
3. Will only be allowed for ports > 1024
4. ACL does not support the established keyword

### 36. What type of ACL is used to filter traffic based on established TCP sessions (reflection)?
1. Time-based ACL
2. **✅ Reflexive ACL**
3. Dynamic ACL
4. Context-based ACL

### 37. What type of ACL allows temporary access after successful authentication (for example, via Telnet/SSH)?
1. Reflexive ACL
2. **✅ Dynamic ACL / lock-and-key**
3. Time-based ACL
4. Standard ACL

---

## PBR — Fundamentals & Matching Logic

### 38. In what order is a packet processed if both `ip policy route-map` (PBR) and `ip nat inside` (NAT) are configured on an inbound interface?
1. NAT translation is performed first, followed by PBR.
2. **✅ PBR is applied first (selecting the egress interface), followed by NAT.**
3. NAT completely disables PBR functionality on the same interface.
4. The order depends on which command was entered first in the configuration.

### 39. If two addresses are specified, separated by a space, in a PBR `route-map ... permit 10` statement (e.g., `set ip next-hop 10.1.1.2 10.2.2.2`), how will the router forward the matching traffic?
1. It will perform load balancing (ECMP) between both gateways.
2. **✅ It will send all traffic to 10.1.1.2, using 10.2.2.2 only as a backup if the first one becomes unavailable.**
3. It will send a copy of the packet to both addresses simultaneously.
4. It will trigger a syntax error, as two separate `set` lines are required.

### 40. Can a `match ip address` command within a `route-map` reference a standard ACL (e.g., `match ip address 10`)?
1. No, PBR works exclusively with extended ACLs (100–199).
2. **✅ Yes, both standard and extended ACLs—whether numbered or named—can be used.**
3. Yes, but only if the standard ACL is a named ACL.
4. It is possible, but in that case, only the destination address will be checked.

### 41. What happens if you specify a non-existent (not yet created) ACL in a PBR `route-map ... permit 10` statement, such as `match ip address NON_EXISTENT_ACL`?
1. No packet will match this block; traffic will be routed according to the RIB.
2. **✅ The block will act as a "match-all" rule—all traffic will be subject to the `set` action.**
3. Cisco IOS will not allow you to enter the name of a non-existent ACL.
4. All traffic on the interface will be blocked.

### 42. What is the difference between the `set ip next-hop` and `set ip next-hop recursive` commands in PBR (Policy-Based Routing) configuration?
1. There is no difference; both options require the next-hop to be directly connected.
2. **✅ `set ip next-hop` requires the address to be in a directly connected subnet, whereas `recursive` allows you to specify a remote IP that is reachable via another route in the RIB.**
3. `recursive` causes packets to loop between two routers.
4. `set ip next-hop recursive` works only for the BGP protocol.

### 43. Which statement is true regarding the impact of PBR (Policy-Based Routing) on dynamic routing (such as OSPF or EIGRP) between neighbors?
1. PBR automatically propagates its policies to OSPF neighbors
2. **✅ PBR operates locally on a given router and does not alter the database or the routes advertised to neighbors**
3. PBR blocks OSPF multicast packets (224.0.0.5) unless they are explicitly permitted in the route-map
4. Enabling PBR on an interface resets EIGRP neighbor adjacencies

### 44. If a packet matches the criteria defined by `match ip address 101` within a `route-map TEST permit 10` block, and the `set ip precedence 5` command is executed, will that same packet proceed to be evaluated against the `route-map TEST permit 20` block?
1. Yes, a route-map always evaluates all blocks until the end of the list
2. **✅ No, if a match occurs within a `permit` block, route-map processing terminates at that first matching block**
3. Yes, provided that the `set ip next-hop` command was not used in block 10
4. Yes, if the `continue` command is included at the end of block 10

### 45. How will a router behave if a `route-map PBR permit 10` block specifies `set interface GigabitEthernet0/1` (a multi-access Ethernet interface) instead of `set ip next-hop`?
1. This is the fastest and recommended method for configuring PBR in Ethernet networks.
2. **✅ The router will send ARP requests for every target IP address out of interface G0/1, which can significantly increase CPU load and disrupt connectivity if Proxy ARP is not enabled.**
3. The `set interface` command only works for Loopback interfaces.
4. Cisco IOS will prevent the entry of the `set interface` command for Ethernet ports.

### 46. Which command, in privileged EXEC mode, displays which interfaces on the router currently have PBR policies applied?
1. `show ip route-map`
2. **✅ `show ip policy`**
3. `show access-lists policy`
4. `show ip interface brief policy`

### 47. If PBR (`ip policy route-map PBR`) is configured on interface G0/0, how does it affect traffic exiting (egress) through interface G0/0?
1. PBR will redirect the outbound traffic back to the ingress path.
2. **✅ It has no effect, as an `ip policy route-map` applied to an interface only evaluates incoming (ingress) traffic.**
3. PBR will be applied to outbound traffic if the "out" direction is specified within the ACL.
4. Outbound traffic will be marked with a specific DSCP tag.

### 48. What technique, involving PBR and an ACL, is often used to "silently" drop unwanted traffic without generating ICMP "Unreachable" messages back to the sender?
1. Specifying `deny` in an ACL within a `route-map`.
2. **✅ Redirecting matching traffic via `set interface Null0`.**
3. Setting `set ip next-hop 0.0.0.0`.
4. Using the `drop packet` command within a `route-map`.

### 49. What happens when the `ip local policy route-map LOCAL_PBR` command is used if the router itself sends a packet to one of its own IP addresses (e.g., a loopback address)?
1. The packet will enter an infinite routing loop.
2. **✅ Locally generated traffic will pass through LOCAL_PBR before an egress interface is selected.**
3. `ip local policy` does not apply to packets addressed to the router itself.
4. The router will reboot due to a CEF error.

### 50. What happens if, within a PBR `route-map` `permit 10` entry, you specify both `set ip next-hop 10.1.1.2` and `set ip default next-hop 10.2.2.2`, while the routing information base (RIB) contains a default route (`0.0.0.0/0`) via `10.3.3.3`?
1. The default route via `10.3.3.3` is used.
2. **✅ The packet is forwarded to `10.1.1.2`, as `set ip next-hop` always takes precedence over both the RIB and `set ip default next-hop`.**
3. The packet is forwarded to `10.2.2.2`.
4. Cisco IOS will not allow both `set` commands to be entered in the same block.

### 51. How does the router behave if a PBR `route-map` `permit 10` entry contains ONLY `set ip default next-hop 10.2.2.2`, and the routing table contains a default route (`0.0.0.0/0`)—with no more specific route to the destination?
1. The router forwards the packet using the `0.0.0.0/0` route from the routing table.
2. **✅ The packet is forwarded to `10.2.2.2`, because `set ip default next-hop` ignores the `0.0.0.0/0` route from the RIB and only checks for more specific routes.**
3. The packet is dropped.
4. The router performs load balancing between `10.2.2.2` and the default gateway found in the RIB.

### 52. Which packet-switching mechanism is used by default in modern versions of Cisco IOS to process PBR (`ip policy route-map`)?
1. Only slow Process Switching (via the CPU)
2. **✅ CEF - Cisco Express Forwarding; PBR is fully supported in CEF without the need to enable fast-switching**
3. Only Fast Switching (ip route-cache policy)
4. PBR operates exclusively at the L2 layer via the switch's ASIC

### 53. What happens if the global command `ip local policy route-map LOCAL_PBR` is configured on a router, and an administrator initiates a `ping 8.8.8.8` from the router's console?
1. The packet will follow the standard routing table, as ICMP is not processed by the local policy
2. **✅ The packet will be processed by `LOCAL_PBR`, but only if the ACL specifies the source address from which the router is sending the ping**
3. The router will block its own ping if the ACL contains `any`
4. The `ip local policy` command only applies to TCP traffic (SSH/Telnet)

### 54. Can PBR be used to route IPv6 traffic by specifying an IPv6 address within the standard `ip policy route-map` command?
1. Yes, the `ip policy route-map` command is universal for both IPv4 and IPv6
2. **✅ No; for IPv6, a separate command—`ipv6 policy route-map`—and `match ipv6 address` are used on the interface**
3. Yes, provided that IPv6 addresses are specified in the ACL
4. In Cisco IOS, PBR is not supported for the IPv6 protocol at all

### 55. If a PBR `route-map` (sequence 10, `permit`) contains `match ip address 101`, and ACL 101 consists of a first line—`deny tcp any any eq 22`—followed by a second line—`permit ip any any`—what will happen to an SSH packet (port 22)?
1. The SSH packet will be dropped by the router.
2. **✅ The SSH packet will not match block 10 and will proceed to be evaluated against block/sequence 20 of the same route-map.**
3. The SSH packet will definitely be forwarded using the standard routing table, bypassing block 20.
4. The router will block all subsequent TCP packets from this source.

### 56. How will a PBR route-map behave if a packet matches the `match ip address 101` criteria in a `permit 10` block, but there are absolutely no `set` commands within that block?
1. The packet will proceed to be evaluated against the next block/sequence 20.
2. **✅ Route-map processing will conclude at block 10, and the packet will be forwarded using the standard routing table.**
3. The packet will be dropped by the router.
4. Cisco IOS will remove the empty block/sequence 10 when the configuration is saved.

### 57. Which debug command allows you to see, in real time, which specific route-map block a packet has matched (or why PBR failed to trigger)?
1. `debug ip packet detail`
2. **✅ `debug ip policy`**
3. `debug route-map all`
4. `debug access-lists pbr`

---

## PBR — VRF, QoS & Advanced Scenarios

### 58. What happens if you specify set vrf ISP_B in route-map PBR permit 10, and the interface on which the packet arrived is in the global routing table (Global RIB)?
1. The packet will be dropped due to VRF mismatch
2. **✅ The router will perform VRF Selection / Route Leaking and route the packet according to the ISP_B VRF table**
3. The set vrf command only works between two different VRFs, but not from Global
4. The interface will automatically be transferred to the ISP_B VRF

### 59. If VRF (vrf forwarding CORP) is configured on interface G0/1, and set ip next-hop 10.10.10.2 is specified in route-map PBR permit 10, in which routing table will the router look for this next-hop?
1. Always in the global table (Global RIB)
2. **✅ In the routing table of the same VRF CORP to which the input interface is bound**
3. Simultaneously in all VRFs on the router
4. The set ip next-hop command does not work on VRF interfaces, you need to write set ip vrf

### 60. Which ACL needs to be bound to the route-map in order to forward only traffic that has a QoS DSCP EF (Expedited Forwarding) label through the backup channel, regardless of IP addresses?
1. Standard ACL indicating dscp ef
2. **✅ Extended ACL: permit ip any any dscp ef**
3. Named ACL: match dscp ef
4. Filtering by DSCP within an ACL is not possible, this is done only through class-map

### 61. What happens if you set ip next-hop 10.1.1.2 in route-map PBR permit 10, and this address is in the same subnet as the input interface through which the packet came?
1. The packet will be discarded as a routing loop (Split Horizon)
2. **✅ The router will forward the packet back through the same interface to 10.1.1.2 and may send an ICMP Redirect message to the sender**
3. PBR prohibits the packet from being sent through the interface of its arrival
4. The packet will go along the normal route, bypassing the PBR

### 62. How can I check the packet size in route-map (for example, send large packets of 1400 to 1500 bytes over another channel) without using an ACL?
1. match packet-size 1400 1500
2. **✅ match length 1400 1500**
3. match mtu 1400 1500
4. The packet size in PBR can only be checked via ACL

### 63. If a route-map PBR has a deny block 10 (with match ip address 101) and a permit block 20 (without match, with set ip next-hop 10.1.1.2), what happens to the packet that does NOT match ACL 101?
1. The packet will go to the regular routing table, since block 10 is deny
2. **✅ The packet will go to block permit 20 and will be sent to next-hop 10.1.1.2**
3. The packet will be discarded
4. The counter of block deny 10 will increase by 1, and processing will stop

### 64. Which command will allow you to apply PBR to traffic coming to an SVI interface (for example, interface Vlan 20) on a L3 switch (Cisco Catalyst)?
1. On SVI interfaces, PBR is not supported on any models
2. **✅ ip policy route-map PBR inside interface Vlan 20, if the appropriate SDM template/license is available**
3. vlan policy route-map PBR vlan 20
4. ip local policy route-map PBR vlan 20

### 65. What happens if a packet matches a `permit 10` entry in a PBR `route-map`, where block 10 contains a `set ip precedence 3` command (for QoS marking) as well as a `continue 20` command?
1. The `continue` command in PBR will cause a syntax error, as it only functions within BGP.
2. **✅ The router will apply the marking from block 10 and continue evaluating the same packet, starting from sequence 20.**
3. The packet will be sent twice: once after block 10, and a second time after block 20.
4. The `continue 20` command will negate the effect of the `set` command from block 10.

### 66. If a PBR `route-map` entry (`permit 10`) specifies `set ip next-hop 10.1.1.2`, and a subsequent entry (`permit 20`, reached via `continue 20`) specifies `set ip next-hop 10.2.2.2`, which next-hop will ultimately be assigned to the packet?
1. The first one specified — 10.1.1.2.
2. **✅ The last one executed — 10.2.2.2 will overwrite the value from block 10.**
3. Load balancing will occur between 10.1.1.2 and 10.2.2.2.
4. The packet will be dropped due to a conflict between the `set` parameters.

### 67. How will the router behave if PBR is enabled on an interface with a `set ip next-hop 192.168.10.2` configuration, but the ARP request for the address 192.168.10.2 receives no response (e.g., the host is powered off, while the router's interface remains in an "up/up" state)?
1. The router will immediately switch the packet to the standard Routing Information Base (RIB).
2. **✅ As long as the address 192.168.10.2 resides in the same subnet as the interface, the router will consider it reachable via that interface; without IP SLA, the packets risk falling into a "black hole."**
3. The router will automatically remove the `set ip next-hop` line from the configuration.
4. The packet will be broadcast to the MAC address FF:FF:FF:FF:FF:FF.

### 68. Which source address is used during a check via `ip local policy route-map` when a `traceroute 8.8.8.8` command is executed on the router without specifying a source?
1. Always the address of the Loopback interface with the highest number.
2. **✅ The address of the egress interface that the router initially selected based on the standard routing table BEFORE the local PBR takes effect.**
3. The address 0.0.0.0.
4. The address 127.0.0.1.

### 69. Is it possible, within a single ACL associated with PBR (`match ip address 101`), to use the `established` keyword to redirect only return TCP traffic through a separate path?
1. No, the `established` keyword only works when an ACL is applied to an interface via the `ip access-group` command.
2. **✅ Yes, an extended ACL used in PBR inspects packet headers in the exact same way, including TCP ACK/RST flags.**
3. Yes, but only if Reflexive ACLs are enabled.
4. No, PBR analyzes only the L3 (IP) header and cannot see the L4 (TCP/UDP) information.

### 70. What happens if, within a `route-map` PBR `permit 10` block, you specify `set ip next-hop 10.1.1.2`, and then set the interface connected to the 10.1.1.0/24 network to `shutdown`?
1. All traffic matching block 10 will be dropped.
2. **✅ The router will detect that the next-hop 10.1.1.2 is no longer reachable, ignore the `set` command, and forward the traffic according to the standard routing table.**
3. The `route-map` will automatically proceed to the next sequence block (sequence 20).
4. The router will send the packet to 10.1.1.2 via the default gateway.

### 71. Which command shows exactly how many packets were routed via PBR using CEF hardware acceleration versus those that were process-switched (handled by the CPU)?
1. `show route-map counters`
2. **✅ `show ip policy` or `show cef interface`**
3. `show access-lists hardware`
4. `show ip route pbr-stats`

### 72. What is a specific characteristic of PBR operation on Cisco Catalyst 3750 / 2960-X / 9200 series switches when using the `log` keyword in an ACL or filtering based on packet fragments?
1. There are no special considerations; everything operates at the hardware level (TCAM).
2. **✅ Such rules do not fit into the hardware TCAM used for PBR, which causes traffic to be punted to the CPU, or results in the policy failing to be applied to the port.**
3. The switch automatically ignores the "log" keyword, with no further consequences.
4. The "ip policy route-map" command will cause the port to enter an "err-disabled" state.

### 73. If a PBR `route-map` contains `set ip next-hop 10.1.1.2` in permit entry 10, and `set ip default next-hop 10.2.2.2` in permit entry 20, under what circumstances will entry 20 be triggered?
1. When the next-hop 10.1.1.2 specified in entry 10 is unreachable
2. **✅ Only if the packet does NOT match the criteria in entry 10 — the unreachability of 10.1.1.2 does not cause the packet to fall through to entry 20**
3. Always, after entry 10 has been evaluated
4. Only when there is no default route in the routing table

### 74. What happens to transit traffic if an interface (G0/0) has an `ip policy route-map PBR` applied (inbound), and another interface (G0/1)—to which the PBR has redirected the packet—has an `ip access-group OUT_ACL` applied (outbound)?
1. The outbound ACL on G0/1 will be ignored because the route was forced via PBR
2. **✅ The outbound ACL on G0/1 will function as normal and inspect the redirected packet before it is sent**
3. PBR will block the packet from being sent via G0/1 if any ACL is present on that interface
4. The packet will be sent back to G0/0

### 75. Which rule in an extended ACL—used within a PBR configuration—would select only IPv4 packets that have the DF (Don't Fragment) bit set?
1. You cannot check the "Don't Fragment" (DF) flag within an ACL.
2. **✅ In classic Cisco IOS, the DF flag cannot be checked via an ACL itself; instead, a `route-map` using `match ip df 1` or Policy-Based Routing (PBR) based on packet length is required.**
3. `permit ip any any df`
4. `permit ip any any fragments-off`

### 76. How will an `ip local policy route-map` behave if a router responds to an external ping sent to a secondary IP address on its G0/0 interface?
1. The response packet will originate from the interface's primary IP address.
2. **✅ The Echo Reply will originate from the same secondary IP address that received the request; this specific address must be permitted in the ACL used for local PBR.**
3. Local PBR does not process packets originating from secondary IP addresses.
4. The response packet will originate from the Loopback0 address.

### 77. If a PBR `route-map` configuration contains only a single `deny 10` entry (with no `permit` entries), what happens to all traffic entering an interface configured with `ip policy route-map`?
1. All incoming traffic on the interface will be blocked.
2. **✅ All incoming traffic will be processed according to the standard routing table, and the PBR will effectively have no impact.**
3. The router will issue a warning and remove the policy from the interface.
4. All traffic will be sent to `Null0`.

### 78. What is the correct order of priority for route selection in Cisco IOS (from highest to lowest) when PBR is configured?
1. Routing Information Base (RIB) -> set ip next-hop -> set ip default next-hop
2. **✅ set ip next-hop -> specific route in the RIB (excluding 0.0.0.0/0) -> set ip default next-hop -> default route 0.0.0.0/0 in the RIB**
3. set ip default next-hop -> set ip next-hop -> RIB
4. Specific route in the RIB -> set ip next-hop -> default route in the RIB -> set ip default next-hop

### 79. What happens if a PBR route-map (permit 10) specifies `set default interface GigabitEthernet0/2`, while the routing table contains only a default route (0.0.0.0/0) via GigabitEthernet0/1?
1. The packet will be forwarded via GigabitEthernet0/1
2. **✅ The packet will be forwarded via GigabitEthernet0/2, as `set default interface` takes effect when there is no specific route to the destination network, ignoring the 0.0.0.0/0 route in the RIB**
3. The packet will be dropped
4. The `set default interface` command only works for the OSPF protocol

---

## PBR — Simple Scenarios & Edge Cases

### 80. Route-map PBR permit 10 specifies match ip address 101 and set ip next-hop 10.1.1.2. If ACL 101 is permit ip any any, what happens?
1. PBR will not work
2. **✅ PBR will apply to all traffic**
3. Will only work for TCP
4. Will only work for UDP

### 81. What happens if the PBR route-map does not specify the set command in any permit block?
1. The packet will be discarded
2. **✅ The packet will go to normal routing via RIB**
3. A configuration error will occur
4. The packet will go to the next-hop by default

### 82. What is the key difference between PBR and regular routing?
1. PBR only works with BGP
2. **✅ PBR allows you to make a decision based on policies, not just the routing table**
3. PBR does not use ACLs
4. PBR only works on L2

### 83. Route-map PBR permit 10 specifies match ip address 101, and ACL 101 specifies deny ip any any. What will happen?
1. The packet will be discarded
2. **✅ PBR will not work, the traffic will go via RIB**
3. The packet will go to the next-hop by default
4. An error will occur

### 84. What type of ACL allows temporary access after successful authentication (for example, via Telnet/SSH)?
1. Reflexive ACL
2. **✅ Dynamic ACL / lock-and-key**
3. Time-based ACL
4. Standard ACL

### 85. In what direction is PBR applied on the interface?
1. Not applicable
2. **✅ Inbound**
3. Outbound
4. In both directions simultaneously

### 86. What happens if route-map PBR permit 10 specifies match ip address 101 and set ip next-hop 10.1.1.2, but address 10.1.1.2 is unavailable (there is no route in the RIB)?
1. The packet will be discarded
2. **✅ The packet will go to normal routing via RIB**
3. The packet will go to the next-hop by default
4. An error will occur

### 87. Which command within a `route-map` instructs the router to verify the availability of a next-hop—for instance, by pinging a remote gateway via IP SLA—before forwarding traffic to it?
1. `set ip next-hop check-sla 1`
2. **✅ `set ip next-hop verify-availability 10.1.1.2 10 track 1`**
3. `match ip sla 1 next-hop 10.1.1.2`
4. `ip policy verify-availability track 1`
