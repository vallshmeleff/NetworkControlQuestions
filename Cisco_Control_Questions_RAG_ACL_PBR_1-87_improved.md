# Cisco control questions: OSPF, IP addressing, ACL, PBR (RAG-ready)

Format: one self-contained block per question (separated by `---`). Fields: ID, Topic, Status, Question, Options A-D, Answer, Explanation. Status VERIFIED = checked for logic/structure; REVIEW = factual doubt, see Note (do not use for generation until checked).

---

ID: Q01
Topic: OSPF
Status: VERIFIED
Question: Which command must be entered in global configuration mode to activate an OSPF process with an ID of 1?
A) R1(config)# ospf process 1
B) R1(config)# router ospf 1
C) R1(config)# router ospf area 1
D) R1(config-router)# network 1
Answer: B) R1(config)# router ospf 1

---

ID: Q02
Topic: OSPF
Status: VERIFIED
Question: What is the valid range for an OSPF process ID on a Cisco router?
A) 1 to 65535
B) 1 to 100
C) 0 to 4294967295
D) 1 to 255
Answer: A) 1 to 65535

---

ID: Q03
Topic: OSPF
Status: VERIFIED
Question: Which command should be entered in config-router mode to advertise the 192.168.1.0/24 network in area 0?
A) network 192.168.1.0 255.255.255.0 area 0
B) network 192.168.1.0 0.0.0.255 area 0
C) advertise-network 192.168.1.0/24 area 0
D) network 192.168.1.0 mask 255.255.255.0 area 0
Answer: B) network 192.168.1.0 0.0.0.255 area 0

---

ID: Q04
Topic: OSPF
Status: VERIFIED
Question: Which protocol and port number (or protocol number) does OSPF use to send Hello packets?
A) TCP, port 89
B) IP, protocol number 89
C) TCP, port 179
D) UDP, port 520
Answer: B) IP, protocol number 89

---

ID: Q05
Topic: OSPF
Status: VERIFIED
Question: What is the default administrative distance for internal OSPF routes?
A) 110
B) 90
C) 100
D) 120
Answer: A) 110

---

ID: Q06
Topic: OSPF
Status: VERIFIED
Question: What is the default OSPF Hello timer value for Ethernet interfaces?
A) 30 seconds
B) 40 seconds
C) 5 seconds
D) 10 seconds
Answer: D) 10 seconds

---

ID: Q07
Topic: OSPF
Status: VERIFIED
Question: What is the default OSPF Dead timer value for Ethernet interfaces?
A) 20 seconds
B) 60 seconds
C) 40 seconds
D) 10 seconds
Answer: C) 40 seconds

---

ID: Q08
Topic: OSPF
Status: VERIFIED
Question: What interface priority value should be set to ensure that a router cannot become the DR or BDR on a given segment?
A) 100
B) 1
C) 255
D) 0
Answer: D) 0

---

ID: Q09
Topic: OSPF
Status: VERIFIED
Question: Which command should be entered on an interface to manually set the OSPF cost to 50?
A) ospf cost 50
B) ip ospf metric 50
C) ip ospf cost 50
D) ip ospf bandwidth 50
Answer: C) ip ospf cost 50

---

ID: Q10
Topic: OSPF
Status: VERIFIED
Question: Which OSPF packet type is used to discover neighbors and verify neighbor reachability?
A) LSR (Link-State Request)
B) LSU (Link-State Update)
C) Hello
D) DBD (Database Description)
Answer: C) Hello

---

ID: Q11
Topic: OSPF
Status: VERIFIED
Question: Which interface command enables plain-text (simple password) OSPF authentication?
A) authentication ospf simple
B) ip ospf authentication
C) ip ospf authentication message-digest
D) ip ospf authentication-key md5
Answer: B) ip ospf authentication

---

ID: Q12
Topic: OSPF
Status: VERIFIED
Question: Which multicast address does OSPF use to send packets to all routers on a segment (for example, during DR/BDR elections)?
A) 224.0.0.10
B) 224.0.0.6
C) 224.0.0.9
D) 224.0.0.5
Answer: D) 224.0.0.5

---

ID: Q13
Topic: OSPF
Status: VERIFIED
Question: Which multicast address is used exclusively by DR and BDR routers to receive updates from other routers (DROTHERs)?
A) 224.0.0.10
B) 224.0.0.9
C) 224.0.0.5
D) 224.0.0.6
Answer: D) 224.0.0.6

---

ID: Q14
Topic: OSPF
Status: VERIFIED
Question: Which LSA type does an ASBR generate to advertise external routes into the OSPF domain?
A) Type 3 (Summary LSA)
B) Type 5 (External LSA)
C) Type 1 (Router LSA)
D) Type 4 (ASBR-Summary LSA)
Answer: B) Type 5 (External LSA)

---

ID: Q15
Topic: OSPF
Status: VERIFIED
Question: Which command is used in config-router mode to redistribute static routes into OSPF?
A) network static
B) default-information originate
C) redistribute connected
D) redistribute static
Answer: D) redistribute static

---

ID: Q16
Topic: IP addressing
Status: VERIFIED
Question: What is the default subnet mask for Class B under classful addressing?
A) 255.0.0.0
B) 255.255.0.0
C) 255.255.255.0
D) 255.255.255.128
Answer: B) 255.255.0.0

---

ID: Q17
Topic: IP addressing
Status: VERIFIED
Question: What is the broadcast address for the IP address 192.168.1.10 with a subnet mask of 255.255.255.0?
A) 192.168.1.0
B) 192.168.1.10
C) 192.168.1.255
D) 192.168.1.254
Answer: C) 192.168.1.255

---

ID: Q18
Topic: IP addressing
Status: VERIFIED
Question: How many hosts can a subnet accommodate if a /26 mask is used?
A) 126
B) 64
C) 128
D) 62
Answer: D) 62

---

ID: Q19
Topic: IP addressing
Status: VERIFIED
Question: Which prefix (CIDR) corresponds to the subnet mask 255.255.255.224?
A) /28
B) /25
C) /27
D) /26
Answer: C) /27

---

ID: Q20
Topic: IP addressing
Status: VERIFIED
Question: Which IP address is the first available host address in the 172.16.1.0/24 network?
A) 172.16.1.255
B) 172.16.1.1
C) 172.16.1.2
D) 172.16.1.0
Answer: B) 172.16.1.1

---

ID: Q21
Topic: IP addressing
Status: VERIFIED
Question: What is the wildcard mask corresponding to the subnet mask 255.255.255.0?
A) 0.0.0.255
B) 0.0.0.0
C) 255.255.255.0
D) 255.255.255.255
Answer: A) 0.0.0.255

---

ID: Q22
Topic: IP addressing
Status: VERIFIED
Question: How many bits are allocated for the network portion in a standard Class C IP address?
A) 16
B) 8
C) 32
D) 24
Answer: D) 24

---

ID: Q23
Topic: IP addressing
Status: VERIFIED
Question: What is the network address (Network ID) for the IP address 10.1.1.130 with a subnet mask of 255.255.255.128?
A) 10.1.1.255
B) 10.1.1.128
C) 10.1.1.130
D) 10.1.1.0
Answer: B) 10.1.1.128

---

ID: Q24
Topic: IP addressing
Status: VERIFIED
Question: How many subnets can be created by dividing a Class C network using a /27 subnet mask?
A) 16
B) 4
C) 32
D) 8
Answer: D) 8

---

ID: Q25
Topic: IP addressing
Status: VERIFIED
Question: Which address is the subnet address for the IP 172.31.100.50/16?
A) 172.31.100.50
B) 172.31.0.0
C) 172.31.100.0
D) 172.31.255.255
Answer: B) 172.31.0.0

---

ID: Q26
Topic: IP addressing
Status: VERIFIED
Question: What is the maximum number of hosts theoretically possible in a network with a /8 prefix?
A) 16,777,216
B) 65,534
C) 254
D) 16,777,214
Answer: D) 16,777,214

---

ID: Q27
Topic: IP addressing
Status: VERIFIED
Question: Which range of IP addresses belongs to private networks according to RFC 1918 for Class A?
A) 172.16.0.0 - 172.31.255.255
B) 192.168.0.0 - 192.168.255.255
C) 169.254.0.0 - 169.254.255.255
D) 10.0.0.0 - 10.255.255.255
Answer: D) 10.0.0.0 - 10.255.255.255

---

ID: Q28
Topic: IP addressing
Status: VERIFIED
Question: If the subnet mask is 255.255.255.252, how many usable host addresses remain in this subnet?
A) 4
B) 2
C) 6
D) 8
Answer: B) 2

---

ID: Q29
Topic: ACL
Status: VERIFIED
Question: What wildcard mask corresponds to the /26 prefix?
A) 0.0.0.255
B) 0.0.0.192
C) 0.0.0.31
D) 0.0.0.63
Answer: D) 0.0.0.63

---

ID: Q30
Topic: ACL
Status: VERIFIED
Question: Where is it recommended to place an extended ACL according to Cisco best practices?
A) Closer to the traffic source
B) Closer to the input interface
C) Closer to the destination
D) On the outbound interface
Answer: A) Closer to the traffic source

---

ID: Q31
Topic: ACL
Status: VERIFIED
Question: In what order are ACL entries (ACEs) processed?
A) Random order
B) Top to bottom, stopping at the first match
C) Alphabetical order
D) Bottom to top
Answer: B) Top to bottom, stopping at the first match

---

ID: Q32
Topic: ACL
Status: VERIFIED
Question: What happens to traffic that doesn't match any ACL lines?
A) Will be allowed
B) Will end up in the log queue
C) Will be rejected by implicit deny any
D) ACL will return an error
Answer: C) Will be rejected by implicit deny any

---

ID: Q33
Topic: ACL
Status: VERIFIED
Question: Which ACL type can filter by source, destination, protocol and port?
A) Time-based standard
B) Extended
C) Standard
D) Named standard
Answer: B) Extended

---

ID: Q34
Topic: ACL
Status: VERIFIED
Question: Which ACL type filters traffic only by source IP address?
A) Extended
B) Dynamic
C) Standard
D) Reflexive
Answer: C) Standard

---

ID: Q35
Topic: ACL
Status: VERIFIED
Question: The extended ACL says permit tcp any any established. What happens to the SYN packet of the incoming session?
A) Will be allowed
B) Will only be allowed for ports > 1024
C) Will be discarded because the ACK/RST flag is not set
D) ACL does not support the established keyword
Answer: C) Will be discarded because the ACK/RST flag is not set

---

ID: Q36
Topic: ACL
Status: VERIFIED
Question: What type of ACL is used to filter traffic based on established TCP sessions (reflection)?
A) Reflexive ACL
B) Context-based ACL
C) Time-based ACL
D) Dynamic ACL
Answer: A) Reflexive ACL

---

ID: Q37
Topic: ACL
Status: VERIFIED
Question: What type of ACL allows temporary access after successful authentication (for example, via Telnet/SSH)?
A) Reflexive ACL
B) Time-based ACL
C) Dynamic ACL / lock-and-key
D) Standard ACL
Answer: C) Dynamic ACL / lock-and-key

---

ID: Q38
Topic: PBR
Status: REVIEW
Question: In what order is a packet processed if both `ip policy route-map` (PBR) and `ip nat inside` (NAT) are configured on an inbound interface?
A) NAT completely disables PBR functionality on the same interface.
B) PBR is applied first (selecting the egress interface), followed by NAT.
C) The order depends on which command was entered first in the configuration.
D) NAT translation is performed first, followed by PBR.
Answer: B) PBR is applied first (selecting the egress interface), followed by NAT.
Note: Correct only for inside-to-outside traffic (routing/PBR before NAT); state this in the question.

---

ID: Q39
Topic: PBR
Status: VERIFIED
Question: If two addresses are specified, separated by a space, in a PBR `route-map ... permit 10` statement (e.g., `set ip next-hop 10.1.1.2 10.2.2.2`), how will the router forward the matching traffic?
A) It will perform load balancing (ECMP) between both gateways.
B) It will send all traffic to 10.1.1.2, using 10.2.2.2 only as a backup if the first one becomes unavailable.
C) It will send a copy of the packet to both addresses simultaneously.
D) It will trigger a syntax error, as two separate `set` lines are required.
Answer: B) It will send all traffic to 10.1.1.2, using 10.2.2.2 only as a backup if the first one becomes unavailable.

---

ID: Q40
Topic: PBR
Status: VERIFIED
Question: Can a `match ip address` command within a `route-map` reference a standard ACL (e.g., `match ip address 10`)?
A) No, PBR works exclusively with extended ACLs (100–199).
B) Yes, but only if the standard ACL is a named ACL.
C) It is possible, but in that case, only the destination address will be checked.
D) Yes, both standard and extended ACLs—whether numbered or named—can be used.
Answer: D) Yes, both standard and extended ACLs—whether numbered or named—can be used.

---

ID: Q41
Topic: PBR
Status: REVIEW
Question: What happens if you specify a non-existent (not yet created) ACL in a PBR `route-map ... permit 10` statement, such as `match ip address NON_EXISTENT_ACL`?
A) No packet will match this block; traffic will be routed according to the RIB.
B) Cisco IOS will not allow you to enter the name of a non-existent ACL.
C) The block will act as a "match-all" rule—all traffic will be subject to the `set` action.
D) All traffic on the interface will be blocked.
Answer: C) The block will act as a "match-all" rule—all traffic will be subject to the `set` action.
Note: Behaviour for a non-existent ACL in PBR route-map varies by IOS version; verify against Cisco docs/lab.

---

ID: Q42
Topic: PBR
Status: VERIFIED
Question: What is the difference between the `set ip next-hop` and `set ip next-hop recursive` commands in PBR (Policy-Based Routing) configuration?
A) `set ip next-hop recursive` works only for the BGP protocol.
B) `recursive` causes packets to loop between two routers.
C) There is no difference; both options require the next-hop to be directly connected.
D) `set ip next-hop` requires the address to be in a directly connected subnet, whereas `recursive` allows you to specify a remote IP that is reachable via another route in the RIB.
Answer: D) `set ip next-hop` requires the address to be in a directly connected subnet, whereas `recursive` allows you to specify a remote IP that is reachable via another route in the RIB.

---

ID: Q43
Topic: PBR
Status: VERIFIED
Question: Which statement is true regarding the impact of PBR (Policy-Based Routing) on dynamic routing (such as OSPF or EIGRP) between neighbors?
A) Enabling PBR on an interface resets EIGRP neighbor adjacencies
B) PBR blocks OSPF multicast packets (224.0.0.5) unless they are explicitly permitted in the route-map
C) PBR automatically propagates its policies to OSPF neighbors
D) PBR operates locally on a given router and does not alter the database or the routes advertised to neighbors
Answer: D) PBR operates locally on a given router and does not alter the database or the routes advertised to neighbors

---

ID: Q44
Topic: PBR
Status: VERIFIED
Question: If a packet matches the criteria defined by `match ip address 101` within a `route-map TEST permit 10` block, and the `set ip precedence 5` command is executed, will that same packet proceed to be evaluated against the `route-map TEST permit 20` block?
A) Yes, provided that the `set ip next-hop` command was not used in block 10
B) Yes, if the `continue` command is included at the end of block 10
C) Yes, a route-map always evaluates all blocks until the end of the list
D) No, if a match occurs within a `permit` block, route-map processing terminates at that first matching block
Answer: D) No, if a match occurs within a `permit` block, route-map processing terminates at that first matching block

---

ID: Q45
Topic: PBR
Status: VERIFIED
Question: How will a router behave if a `route-map PBR permit 10` block specifies `set interface GigabitEthernet0/1` (a multi-access Ethernet interface) instead of `set ip next-hop`?
A) This is the fastest and recommended method for configuring PBR in Ethernet networks.
B) The `set interface` command only works for Loopback interfaces.
C) Cisco IOS will prevent the entry of the `set interface` command for Ethernet ports.
D) The router will send ARP requests for every target IP address out of interface G0/1, which can significantly increase CPU load and disrupt connectivity if Proxy ARP is not enabled.
Answer: D) The router will send ARP requests for every target IP address out of interface G0/1, which can significantly increase CPU load and disrupt connectivity if Proxy ARP is not enabled.

---

ID: Q46
Topic: PBR
Status: VERIFIED
Question: Which command, in privileged EXEC mode, displays which interfaces on the router currently have PBR policies applied?
A) `show access-lists policy`
B) `show ip policy`
C) `show ip interface brief policy`
D) `show ip route-map`
Answer: B) `show ip policy`

---

ID: Q47
Topic: PBR
Status: VERIFIED
Question: If PBR (`ip policy route-map PBR`) is configured on interface G0/0, how does it affect traffic exiting (egress) through interface G0/0?
A) PBR will redirect the outbound traffic back to the ingress path.
B) It has no effect, as an `ip policy route-map` applied to an interface only evaluates incoming (ingress) traffic.
C) Outbound traffic will be marked with a specific DSCP tag.
D) PBR will be applied to outbound traffic if the "out" direction is specified within the ACL.
Answer: B) It has no effect, as an `ip policy route-map` applied to an interface only evaluates incoming (ingress) traffic.

---

ID: Q48
Topic: PBR
Status: VERIFIED
Question: What technique, involving PBR and an ACL, is often used to "silently" drop unwanted traffic without generating ICMP "Unreachable" messages back to the sender?
A) Using the `drop packet` command within a `route-map`.
B) Specifying `deny` in an ACL within a `route-map`.
C) Setting `set ip next-hop 0.0.0.0`.
D) Redirecting matching traffic via `set interface Null0`.
Answer: D) Redirecting matching traffic via `set interface Null0`.

---

ID: Q49
Topic: PBR
Status: REVIEW
Question: What happens when the `ip local policy route-map LOCAL_PBR` command is used if the router itself sends a packet to one of its own IP addresses (e.g., a loopback address)?
A) The packet will enter an infinite routing loop.
B) Locally generated traffic will pass through LOCAL_PBR before an egress interface is selected.
C) `ip local policy` does not apply to packets addressed to the router itself.
D) The router will reboot due to a CEF error.
Answer: B) Locally generated traffic will pass through LOCAL_PBR before an egress interface is selected.
Note: Wording is confusing: local policy applies to packets generated by the router, not packets addressed to itself.

---

ID: Q50
Topic: PBR
Status: VERIFIED
Question: What happens if, within a PBR `route-map` `permit 10` entry, you specify both `set ip next-hop 10.1.1.2` and `set ip default next-hop 10.2.2.2`, while the routing information base (RIB) contains a default route (`0.0.0.0/0`) via `10.3.3.3`?
A) The default route via `10.3.3.3` is used.
B) The packet is forwarded to `10.2.2.2`.
C) The packet is forwarded to `10.1.1.2`, as `set ip next-hop` always takes precedence over both the RIB and `set ip default next-hop`.
D) Cisco IOS will not allow both `set` commands to be entered in the same block.
Answer: C) The packet is forwarded to `10.1.1.2`, as `set ip next-hop` always takes precedence over both the RIB and `set ip default next-hop`.

---

ID: Q51
Topic: PBR
Status: VERIFIED
Question: How does the router behave if a PBR `route-map` `permit 10` entry contains ONLY `set ip default next-hop 10.2.2.2`, and the routing table contains a default route (`0.0.0.0/0`)—with no more specific route to the destination?
A) The router performs load balancing between `10.2.2.2` and the default gateway found in the RIB.
B) The packet is dropped.
C) The packet is forwarded to `10.2.2.2`, because `set ip default next-hop` ignores the `0.0.0.0/0` route from the RIB and only checks for more specific routes.
D) The router forwards the packet using the `0.0.0.0/0` route from the routing table.
Answer: C) The packet is forwarded to `10.2.2.2`, because `set ip default next-hop` ignores the `0.0.0.0/0` route from the RIB and only checks for more specific routes.

---

ID: Q52
Topic: PBR
Status: VERIFIED
Question: Which packet-switching mechanism is used by default in modern versions of Cisco IOS to process PBR (`ip policy route-map`)?
A) CEF - Cisco Express Forwarding; PBR is fully supported in CEF without the need to enable fast-switching
B) Only Fast Switching (ip route-cache policy)
C) PBR operates exclusively at the L2 layer via the switch's ASIC
D) Only slow Process Switching (via the CPU)
Answer: A) CEF - Cisco Express Forwarding; PBR is fully supported in CEF without the need to enable fast-switching

---

ID: Q53
Topic: PBR
Status: REVIEW
Question: What happens if the global command `ip local policy route-map LOCAL_PBR` is configured on a router, and an administrator initiates a `ping 8.8.8.8` from the router's console?
A) The router will block its own ping if the ACL contains `any`
B) The packet will follow the standard routing table, as ICMP is not processed by the local policy
C) The `ip local policy` command only applies to TCP traffic (SSH/Telnet)
D) The packet will be processed by `LOCAL_PBR`, but only if the ACL specifies the source address from which the router is sending the ping
Answer: D) The packet will be processed by `LOCAL_PBR`, but only if the ACL specifies the source address from which the router is sending the ping
Note: Answer is vague (ACL source condition); rewrite after lab check.

---

ID: Q54
Topic: PBR
Status: VERIFIED
Question: Can PBR be used to route IPv6 traffic by specifying an IPv6 address within the standard `ip policy route-map` command?
A) Yes, provided that IPv6 addresses are specified in the ACL
B) In Cisco IOS, PBR is not supported for the IPv6 protocol at all
C) No; for IPv6, a separate command—`ipv6 policy route-map`—and `match ipv6 address` are used on the interface
D) Yes, the `ip policy route-map` command is universal for both IPv4 and IPv6
Answer: C) No; for IPv6, a separate command—`ipv6 policy route-map`—and `match ipv6 address` are used on the interface

---

ID: Q55
Topic: PBR
Status: VERIFIED
Question: If a PBR `route-map` (sequence 10, `permit`) contains `match ip address 101`, and ACL 101 consists of a first line—`deny tcp any any eq 22`—followed by a second line—`permit ip any any`—what will happen to an SSH packet (port 22)?
A) The SSH packet will not match block 10 and will proceed to be evaluated against block/sequence 20 of the same route-map.
B) The SSH packet will definitely be forwarded using the standard routing table, bypassing block 20.
C) The router will block all subsequent TCP packets from this source.
D) The SSH packet will be dropped by the router.
Answer: A) The SSH packet will not match block 10 and will proceed to be evaluated against block/sequence 20 of the same route-map.

---

ID: Q56
Topic: PBR
Status: VERIFIED
Question: How will a PBR route-map behave if a packet matches the `match ip address 101` criteria in a `permit 10` block, but there are absolutely no `set` commands within that block?
A) The packet will be dropped by the router.
B) Cisco IOS will remove the empty block/sequence 10 when the configuration is saved.
C) Route-map processing will conclude at block 10, and the packet will be forwarded using the standard routing table.
D) The packet will proceed to be evaluated against the next block/sequence 20.
Answer: C) Route-map processing will conclude at block 10, and the packet will be forwarded using the standard routing table.

---

ID: Q57
Topic: PBR
Status: VERIFIED
Question: Which debug command allows you to see, in real time, which specific route-map block a packet has matched (or why PBR failed to trigger)?
A) `debug route-map all`
B) `debug ip policy`
C) `debug access-lists pbr`
D) `debug ip packet detail`
Answer: B) `debug ip policy`

---

ID: Q58
Topic: PBR
Status: VERIFIED
Question: What happens if you specify set vrf ISP_B in route-map PBR permit 10, and the interface on which the packet arrived is in the global routing table (Global RIB)?
A) The packet will be dropped due to VRF mismatch
B) The interface will automatically be transferred to the ISP_B VRF
C) The set vrf command only works between two different VRFs, but not from Global
D) The router will perform VRF Selection / Route Leaking and route the packet according to the ISP_B VRF table
Answer: D) The router will perform VRF Selection / Route Leaking and route the packet according to the ISP_B VRF table

---

ID: Q59
Topic: PBR
Status: VERIFIED
Question: If VRF (vrf forwarding CORP) is configured on interface G0/1, and set ip next-hop 10.10.10.2 is specified in route-map PBR permit 10, in which routing table will the router look for this next-hop?
A) Always in the global table (Global RIB)
B) In the routing table of the same VRF CORP to which the input interface is bound
C) The set ip next-hop command does not work on VRF interfaces, you need to write set ip vrf
D) Simultaneously in all VRFs on the router
Answer: B) In the routing table of the same VRF CORP to which the input interface is bound

---

ID: Q60
Topic: PBR
Status: VERIFIED
Question: Which ACL needs to be bound to the route-map in order to forward only traffic that has a QoS DSCP EF (Expedited Forwarding) label through the backup channel, regardless of IP addresses?
A) Extended ACL: permit ip any any dscp ef
B) Named ACL: match dscp ef
C) Standard ACL indicating dscp ef
D) Filtering by DSCP within an ACL is not possible, this is done only through class-map
Answer: A) Extended ACL: permit ip any any dscp ef

---

ID: Q61
Topic: PBR
Status: VERIFIED
Question: What happens if you set ip next-hop 10.1.1.2 in route-map PBR permit 10, and this address is in the same subnet as the input interface through which the packet came?
A) The packet will be discarded as a routing loop (Split Horizon)
B) PBR prohibits the packet from being sent through the interface of its arrival
C) The router will forward the packet back through the same interface to 10.1.1.2 and may send an ICMP Redirect message to the sender
D) The packet will go along the normal route, bypassing the PBR
Answer: C) The router will forward the packet back through the same interface to 10.1.1.2 and may send an ICMP Redirect message to the sender

---

ID: Q62
Topic: PBR
Status: VERIFIED
Question: How can I check the packet size in route-map (for example, send large packets of 1400 to 1500 bytes over another channel) without using an ACL?
A) match mtu 1400 1500
B) match packet-size 1400 1500
C) match length 1400 1500
D) The packet size in PBR can only be checked via ACL
Answer: C) match length 1400 1500

---

ID: Q63
Topic: PBR
Status: VERIFIED
Question: If a route-map PBR has a deny block 10 (with match ip address 101) and a permit block 20 (without match, with set ip next-hop 10.1.1.2), what happens to the packet that does NOT match ACL 101?
A) The packet will be discarded
B) The counter of block deny 10 will increase by 1, and processing will stop
C) The packet will go to the regular routing table, since block 10 is deny
D) The packet will go to block permit 20 and will be sent to next-hop 10.1.1.2
Answer: D) The packet will go to block permit 20 and will be sent to next-hop 10.1.1.2

---

ID: Q64
Topic: PBR
Status: VERIFIED
Question: Which command will allow you to apply PBR to traffic coming to an SVI interface (for example, interface Vlan 20) on a L3 switch (Cisco Catalyst)?
A) ip local policy route-map PBR vlan 20
B) On SVI interfaces, PBR is not supported on any models
C) ip policy route-map PBR inside interface Vlan 20, if the appropriate SDM template/license is available
D) vlan policy route-map PBR vlan 20
Answer: C) ip policy route-map PBR inside interface Vlan 20, if the appropriate SDM template/license is available

---

ID: Q65
Topic: PBR
Status: REVIEW
Question: What happens if a packet matches a `permit 10` entry in a PBR `route-map`, where block 10 contains a `set ip precedence 3` command (for QoS marking) as well as a `continue 20` command?
A) The packet will be sent twice: once after block 10, and a second time after block 20.
B) The router will apply the marking from block 10 and continue evaluating the same packet, starting from sequence 20.
C) The `continue 20` command will negate the effect of the `set` command from block 10.
D) The `continue` command in PBR will cause a syntax error, as it only functions within BGP.
Answer: B) The router will apply the marking from block 10 and continue evaluating the same packet, starting from sequence 20.
Note: 'continue' is documented for BGP route-maps; PBR support is doubtful. Conflicts with Q44 option 4.

---

ID: Q66
Topic: PBR
Status: REVIEW
Question: If a PBR `route-map` entry (`permit 10`) specifies `set ip next-hop 10.1.1.2`, and a subsequent entry (`permit 20`, reached via `continue 20`) specifies `set ip next-hop 10.2.2.2`, which next-hop will ultimately be assigned to the packet?
A) The packet will be dropped due to a conflict between the `set` parameters.
B) The first one specified — 10.1.1.2.
C) Load balancing will occur between 10.1.1.2 and 10.2.2.2.
D) The last one executed — 10.2.2.2 will overwrite the value from block 10.
Answer: D) The last one executed — 10.2.2.2 will overwrite the value from block 10.
Note: Depends on Q65 ('continue' in PBR); verify or remove.

---

ID: Q67
Topic: PBR
Status: VERIFIED
Question: How will the router behave if PBR is enabled on an interface with a `set ip next-hop 192.168.10.2` configuration, but the ARP request for the address 192.168.10.2 receives no response (e.g., the host is powered off, while the router's interface remains in an "up/up" state)?
A) As long as the address 192.168.10.2 resides in the same subnet as the interface, the router will consider it reachable via that interface; without IP SLA, the packets risk falling into a "black hole."
B) The router will immediately switch the packet to the standard Routing Information Base (RIB).
C) The packet will be broadcast to the MAC address FF:FF:FF:FF:FF:FF.
D) The router will automatically remove the `set ip next-hop` line from the configuration.
Answer: A) As long as the address 192.168.10.2 resides in the same subnet as the interface, the router will consider it reachable via that interface; without IP SLA, the packets risk falling into a "black hole."

---

ID: Q68
Topic: PBR
Status: REVIEW
Question: Which source address is used during a check via `ip local policy route-map` when a `traceroute 8.8.8.8` command is executed on the router without specifying a source?
A) Always the address of the Loopback interface with the highest number.
B) The address of the egress interface that the router initially selected based on the standard routing table BEFORE the local PBR takes effect.
C) The address 127.0.0.1.
D) The address 0.0.0.0.
Answer: B) The address of the egress interface that the router initially selected based on the standard routing table BEFORE the local PBR takes effect.
Note: Source address selection claim needs verification.

---

ID: Q69
Topic: PBR
Status: VERIFIED
Question: Is it possible, within a single ACL associated with PBR (`match ip address 101`), to use the `established` keyword to redirect only return TCP traffic through a separate path?
A) Yes, but only if Reflexive ACLs are enabled.
B) No, the `established` keyword only works when an ACL is applied to an interface via the `ip access-group` command.
C) No, PBR analyzes only the L3 (IP) header and cannot see the L4 (TCP/UDP) information.
D) Yes, an extended ACL used in PBR inspects packet headers in the exact same way, including TCP ACK/RST flags.
Answer: D) Yes, an extended ACL used in PBR inspects packet headers in the exact same way, including TCP ACK/RST flags.

---

ID: Q70
Topic: PBR
Status: VERIFIED
Question: What happens if, within a `route-map` PBR `permit 10` block, you specify `set ip next-hop 10.1.1.2`, and then set the interface connected to the 10.1.1.0/24 network to `shutdown`?
A) The router will detect that the next-hop 10.1.1.2 is no longer reachable, ignore the `set` command, and forward the traffic according to the standard routing table.
B) All traffic matching block 10 will be dropped.
C) The router will send the packet to 10.1.1.2 via the default gateway.
D) The `route-map` will automatically proceed to the next sequence block (sequence 20).
Answer: A) The router will detect that the next-hop 10.1.1.2 is no longer reachable, ignore the `set` command, and forward the traffic according to the standard routing table.

---

ID: Q71
Topic: PBR
Status: REVIEW
Question: Which command shows exactly how many packets were routed via PBR using CEF hardware acceleration versus those that were process-switched (handled by the CPU)?
A) `show access-lists hardware`
B) `show ip route pbr-stats`
C) `show route-map counters`
D) `show ip policy` or `show cef interface`
Answer: D) `show ip policy` or `show cef interface`
Note: 'show ip policy' shows applied policies; hit counters are in 'show route-map'. Option set is inaccurate.

---

ID: Q72
Topic: PBR
Status: REVIEW
Question: What is a specific characteristic of PBR operation on Cisco Catalyst 3750 / 2960-X / 9200 series switches when using the `log` keyword in an ACL or filtering based on packet fragments?
A) The switch automatically ignores the "log" keyword, with no further consequences.
B) The "ip policy route-map" command will cause the port to enter an "err-disabled" state.
C) There are no special considerations; everything operates at the hardware level (TCAM).
D) Such rules do not fit into the hardware TCAM used for PBR, which causes traffic to be punted to the CPU, or results in the policy failing to be applied to the port.
Answer: D) Such rules do not fit into the hardware TCAM used for PBR, which causes traffic to be punted to the CPU, or results in the policy failing to be applied to the port.
Note: Platform-specific; verify per model/IOS-XE version.

---

ID: Q73
Topic: PBR
Status: VERIFIED
Question: If a PBR `route-map` contains `set ip next-hop 10.1.1.2` in permit entry 10, and `set ip default next-hop 10.2.2.2` in permit entry 20, under what circumstances will entry 20 be triggered?
A) Only if the packet does NOT match the criteria in entry 10 — the unreachability of 10.1.1.2 does not cause the packet to fall through to entry 20
B) When the next-hop 10.1.1.2 specified in entry 10 is unreachable
C) Only when there is no default route in the routing table
D) Always, after entry 10 has been evaluated
Answer: A) Only if the packet does NOT match the criteria in entry 10 — the unreachability of 10.1.1.2 does not cause the packet to fall through to entry 20

---

ID: Q74
Topic: PBR
Status: VERIFIED
Question: What happens to transit traffic if an interface (G0/0) has an `ip policy route-map PBR` applied (inbound), and another interface (G0/1)—to which the PBR has redirected the packet—has an `ip access-group OUT_ACL` applied (outbound)?
A) The packet will be sent back to G0/0
B) PBR will block the packet from being sent via G0/1 if any ACL is present on that interface
C) The outbound ACL on G0/1 will function as normal and inspect the redirected packet before it is sent
D) The outbound ACL on G0/1 will be ignored because the route was forced via PBR
Answer: C) The outbound ACL on G0/1 will function as normal and inspect the redirected packet before it is sent

---

ID: Q75
Topic: PBR
Status: REVIEW
Question: Which rule in an extended ACL—used within a PBR configuration—would select only IPv4 packets that have the DF (Don't Fragment) bit set?
A) `permit ip any any fragments-off`
B) In classic Cisco IOS, the DF flag cannot be checked via an ACL itself; instead, a `route-map` using `match ip df 1` or Policy-Based Routing (PBR) based on packet length is required.
C) You cannot check the "Don't Fragment" (DF) flag within an ACL.
D) `permit ip any any df`
Answer: B) In classic Cisco IOS, the DF flag cannot be checked via an ACL itself; instead, a `route-map` using `match ip df 1` or Policy-Based Routing (PBR) based on packet length is required.
Note: DF bit matching: options mention 'match ip df', which looks non-existent. Verify or remove.

---

ID: Q76
Topic: PBR
Status: REVIEW
Question: How will an `ip local policy route-map` behave if a router responds to an external ping sent to a secondary IP address on its G0/0 interface?
A) The response packet will originate from the interface's primary IP address.
B) The Echo Reply will originate from the same secondary IP address that received the request; this specific address must be permitted in the ACL used for local PBR.
C) Local PBR does not process packets originating from secondary IP addresses.
D) The response packet will originate from the Loopback0 address.
Answer: B) The Echo Reply will originate from the same secondary IP address that received the request; this specific address must be permitted in the ACL used for local PBR.
Note: Needs lab verification.

---

ID: Q77
Topic: PBR
Status: VERIFIED
Question: If a PBR `route-map` configuration contains only a single `deny 10` entry (with no `permit` entries), what happens to all traffic entering an interface configured with `ip policy route-map`?
A) All incoming traffic will be processed according to the standard routing table, and the PBR will effectively have no impact.
B) All traffic will be sent to `Null0`.
C) All incoming traffic on the interface will be blocked.
D) The router will issue a warning and remove the policy from the interface.
Answer: A) All incoming traffic will be processed according to the standard routing table, and the PBR will effectively have no impact.

---

ID: Q78
Topic: PBR
Status: VERIFIED
Question: What is the correct order of priority for route selection in Cisco IOS (from highest to lowest) when PBR is configured?
A) set ip default next-hop -> set ip next-hop -> RIB
B) set ip next-hop -> specific route in the RIB (excluding 0.0.0.0/0) -> set ip default next-hop -> default route 0.0.0.0/0 in the RIB
C) Specific route in the RIB -> set ip next-hop -> default route in the RIB -> set ip default next-hop
D) Routing Information Base (RIB) -> set ip next-hop -> set ip default next-hop
Answer: B) set ip next-hop -> specific route in the RIB (excluding 0.0.0.0/0) -> set ip default next-hop -> default route 0.0.0.0/0 in the RIB

---

ID: Q79
Topic: PBR
Status: VERIFIED
Question: What happens if a PBR route-map (permit 10) specifies `set default interface GigabitEthernet0/2`, while the routing table contains only a default route (0.0.0.0/0) via GigabitEthernet0/1?
A) The packet will be dropped
B) The packet will be forwarded via GigabitEthernet0/1
C) The `set default interface` command only works for the OSPF protocol
D) The packet will be forwarded via GigabitEthernet0/2, as `set default interface` takes effect when there is no specific route to the destination network, ignoring the 0.0.0.0/0 route in the RIB
Answer: D) The packet will be forwarded via GigabitEthernet0/2, as `set default interface` takes effect when there is no specific route to the destination network, ignoring the 0.0.0.0/0 route in the RIB

---

ID: Q80
Topic: PBR
Status: VERIFIED
Question: Route-map PBR permit 10 specifies match ip address 101 and set ip next-hop 10.1.1.2. If ACL 101 is permit ip any any, what happens?
A) PBR will apply to all traffic
B) PBR will not work
C) Will only work for TCP
D) Will only work for UDP
Answer: A) PBR will apply to all traffic

---

ID: Q81
Topic: PBR
Status: VERIFIED
Question: What happens if the PBR route-map does not specify the set command in any permit block?
A) The packet will be discarded
B) The packet will go to normal routing via RIB
C) A configuration error will occur
D) The packet will go to the next-hop by default
Answer: B) The packet will go to normal routing via RIB

---

ID: Q82
Topic: PBR
Status: VERIFIED
Question: What is the key difference between PBR and regular routing?
A) PBR allows you to make a decision based on policies, not just the routing table
B) PBR only works on L2
C) PBR does not use ACLs
D) PBR only works with BGP
Answer: A) PBR allows you to make a decision based on policies, not just the routing table

---

ID: Q83
Topic: PBR
Status: VERIFIED
Question: Route-map PBR permit 10 specifies match ip address 101, and ACL 101 specifies deny ip any any. What will happen?
A) PBR will not work, the traffic will go via RIB
B) The packet will be discarded
C) The packet will go to the next-hop by default
D) An error will occur
Answer: A) PBR will not work, the traffic will go via RIB

---

ID: Q85
Topic: PBR
Status: VERIFIED
Question: In what direction is PBR applied on the interface?
A) Outbound
B) Inbound
C) Not applicable
D) In both directions simultaneously
Answer: B) Inbound

---

ID: Q86
Topic: PBR
Status: VERIFIED
Question: What happens if route-map PBR permit 10 specifies match ip address 101 and set ip next-hop 10.1.1.2, but address 10.1.1.2 is unavailable (there is no route in the RIB)?
A) An error will occur
B) The packet will go to normal routing via RIB
C) The packet will be discarded
D) The packet will go to the next-hop by default
Answer: B) The packet will go to normal routing via RIB

---

ID: Q87
Topic: PBR
Status: VERIFIED
Question: Which command within a `route-map` instructs the router to verify the availability of a next-hop—for instance, by pinging a remote gateway via IP SLA—before forwarding traffic to it?
A) `match ip sla 1 next-hop 10.1.1.2`
B) `set ip next-hop check-sla 1`
C) `set ip next-hop verify-availability 10.1.1.2 10 track 1`
D) `ip policy verify-availability track 1`
Answer: C) `set ip next-hop verify-availability 10.1.1.2 10 track 1`
