# Valery Shmelev Network Control Questions

Source and additional materials: [Blog](https://controlquestions.blogspot.com/)

## IP Addressing & Subnetting

### 1. How many addresses can be assigned to hosts in a /28 subnet (255.255.255.240)?
1. **✅ 14 — 16 addresses in total, minus the network and broadcast addresses**
2. 16
3. 30
4. 12

### 2. Which subnet mask, in dotted-decimal notation, corresponds to a /22 prefix?
1. **✅ 255.255.252.0**
2. 255.255.248.0
3. 255.255.254.0
4. 255.255.240.0

### 3. Which block of IPv4 addresses does Windows automatically assign to a network interface if a DHCP server is unavailable (APIPA)?
1. **✅ 169.254.0.0 – 169.254.255.255, link-local**
2. 127.0.0.0 – 127.255.255.255
3. 192.168.0.0 – 192.168.255.255
4. 10.0.0.0 – 10.255.255.255

### 4. Which IPv4 range is designated as private (RFC 1918) for Class A?
1. **✅ 10.0.0.0 - 10.255.255.255, /8**
2. 172.16.0.0 - 172.31.255.255
3. 192.168.0.0 - 192.168.255.255
4. 169.254.0.0 - 169.254.255.255

### 5. How many /26 subnets can be obtained from a single /24 network?
1. **✅ 4 subnets with 62 usable hosts each: /24 = 256 addresses, /26 = 64 addresses**
2. 2 subnets
3. 8 subnets
4. 16 subnets

### 6. What happens if two adjacent interfaces in the same L2 segment are configured with different subnet mask lengths (for example, /24 on one side and /25 on the other)?
1. **✅ Adjacency and routing will be disrupted; ARP tables will become inconsistent, and "holes" in the subnet coverage may occur**
2. OSPF will establish an adjacency, but LSAs will not be transmitted
3. Nothing will change; the IP stack will automatically reconcile the masks
4. The routers will send ICMP Redirect messages to each other

---

## ARP, ICMP & IPv4 Header

### 7. What is the purpose of the ARP protocol in an IPv4 network?
1. **✅ It resolves a known IPv4 address to a data-link layer MAC address for subsequent frame transmission**
2. It resolves a MAC address to an IP address
3. It resolves a domain name to an IP address
4. It assigns an IPv4 address to a host

### 8. Which ICMP message does a router send when it cannot route a packet to the destination network (i.e., no route exists)?
1. **✅ ICMP Destination Unreachable - Type 3, Code 0: Network Unreachable**
2. ICMP Echo Request
3. ICMP Redirect
4. ICMP Time Exceeded

### 9. Which ICMP message does a router generate when the TTL field in an IPv4 header reaches 0?
1. **✅ ICMP Time Exceeded - Type 11, Code 0; used in traceroute**
2. ICMP Echo Reply
3. ICMP Destination Unreachable
4. ICMP Source Quench

### 10. Which IPv4 mechanism allows a packet that exceeds the MTU of the next link to pass through that link?
1. **✅ IP fragmentation: the router divides the packet into fragments using the Flags, Fragment Offset, and Identification fields**
2. TCP segmentation
3. ARP splitting
4. ICMP Path MTU Discovery (which performs fragmentation itself)

### 11. Which IPv4 header flag prohibits packet fragmentation and forces a router to drop the packet and send an ICMP "Fragmentation Needed" message?
1. **✅ DF - Don't Fragment, bit 1 in the Flags field**
2. MF - More Fragments
3. Reserved bit
4. TOS flag

### 12. What is the mechanism called in which a router responds to an ARP request from a host in one subnet—seeking the IPv4 address of a host in a different subnet—by providing its own MAC address in the response?
1. **✅ Proxy ARP**
2. Gratuitous ARP
3. Reverse ARP (RARP)
4. Inverse ARP

### 13. What is the sequence of message exchanges between a client and a DHCP server when obtaining an IPv4 address?
1. **✅ Discover → Offer → Request → Acknowledge, the DORA mnemonic**
2. Request → Offer → Discover → Acknowledge
3. Offer → Discover → Request → Acknowledge
4. Discover → Request → Offer → Acknowledge

---

## Routing Table & Administrative Distance

### 14. Which command on a Cisco router displays the current IPv4 routing table?
1. **✅ show ip route**
2. show route ipv4
3. show routing table
4. show ip routing-table

### 15. Which command is used to configure a "floating" static route with an administrative distance of 250 to serve as a backup for an OSPF route to 10.0.0.0/8?
1. **✅ ip route 10.0.0.0 255.0.0.0 192.168.1.1 250**
2. ip route 10.0.0.0 255.0.0.0 192.168.1.1 distance 250
3. ip floating-route 10.0.0.0 255.0.0.0 192.168.1.1
4. ip route 10.0.0.0 255.0.0.0 192.168.1.1 ospf-backup

### 16. What is the default Administrative Distance for internal EIGRP routes on Cisco equipment?
1. 110
2. **✅ 90**
3. 120
4. 170

### 17. What is the default Administrative Distance for a static route that points to a next-hop IP address on a Cisco router?
1. 0
2. 5
3. **✅ 1**
4. 15

### 18. What is the default Administrative Distance for external eBGP routes on a Cisco router?
1. 200
2. **✅ 20**
3. 90
4. 110

### 19. What is the default Hello interval for OSPFv2 on IPv4 broadcast networks?
1. 30 seconds
2. **✅ 10 seconds**
3. 120 seconds
4. 5 seconds

### 20. Which multicast address does the RIPv2 protocol use to send routing table updates on IPv4 networks?
1. 224.0.0.5
2. **✅ 224.0.0.9**
3. 224.0.0.10
4. 224.0.0.18

### 21. What is the default Dead timer interval for the OSPF protocol on point-to-point and broadcast links?
1. 30 seconds
2. **✅ 40 seconds**
3. 120 seconds
4. 180 seconds

### 22. How does a Cisco router select a Router ID for the OSPF protocol if it has not been manually configured using the `router-id` command?
1. Randomly selected from the range 1.0.0.0–255.255.255.255
2. Based on the lowest IP address of a physical interface
3. **✅ Based on the highest IP address of a configured loopback interface, or, if none exists, the highest IP address of an active physical interface**
4. The address 0.0.0.0 is always used

### 23. What is a "Feasible Successor" in the EIGRP protocol?
1. The primary route currently being used to forward traffic
2. **✅ A backup route whose Reported Distance (RD) is strictly less than the Feasible Distance (FD) of the current successor**
3. A route that has been removed from the topology table due to the detection of a loop
4. A static route dynamically redistributed into EIGRP

### 24. How do you configure a "floating" static route on a Cisco router so that it is used only when the primary dynamic route fails?
1. Assign it a lower metric than the primary route
2. **✅ Assign it a higher administrative distance than the primary route**
3. Configure it solely via an exit interface, without specifying a next-hop
4. Use the global command `floating-static enable`

### 25. What is the purpose of the `neighbor x.x.x.x next-hop-self` command in a Cisco BGP configuration?
1. To prevent routes from being sent to a specific neighbor
2. **✅ To change the `NEXT_HOP` attribute to the IP address of the advertising router itself when sending updates to a neighbor**
3. To automatically select the best path based on latency
4. To enable MD5 authentication for a specific neighbor

### 26. At which configuration level is manual route summarization performed in EIGRP?
1. Globally within the routing process (`router eigrp`)
2. **✅ On a specific outbound interface**
3. Only at the boundary of an autonomous system (ASBR)
4. Exclusively within the topology table before updates are sent

### 27. Which OSPF LSA type is generated by each router to describe its directly connected links and their states within a single area?
1. LSA Type 2 (Network LSA)
2. **✅ LSA Type 1 (Router LSA)**
3. LSA Type 3 (Summary LSA)
4. LSA Type 5 (AS External LSA)

### 28. Which command is used on an OSPF ASBR to advertise a default route (0.0.0.0/0) into other areas?
1. redistribute static
2. **✅ default-information originate**
3. ip default-network
4. area 0 default route

### 29. What primary principle does a Cisco router use to select the best path when multiple routes to the same network exist in the routing table?
1. Lowest administrative distance
2. **✅ Longest prefix match**
3. Lowest routing protocol metric
4. Random selection for load balancing

---

## ACL Fundamentals & Ranges

### 30. Which range of numbers is used by a standard numbered IPv4 ACL?
1. **✅ 1–99 and 1300–1999**
2. 100–199
3. 2000–2699
4. 1–99 only

### 31. Which range of numbers is used by an extended numbered IPv4 ACL?
1. **✅ 100–199 and 2000–2699**
2. 1–99
3. 1000–1099
4. 2000–2099

### 32. Which range of numbers in Cisco IOS is reserved for extended named (or extended-range) IPv4 ACLs?
1. 1–99 and 1300–1999
2. **✅ 100–199 and 2000–2699**
3. 200–299 and 1000–1099
4. 300–399 and 2700–2999

### 33. Which wildcard mask is equivalent to the `host` keyword in an ACL (i.e., an exact match for a single IPv4 address)?
1. **✅ 0.0.0.0 – matches all bits of the IP address**
2. 255.255.255.255
3. 0.0.0.255
4. 0.255.255.255

### 34. Which wildcard mask is equivalent to the `any` keyword?
1. **✅ 255.255.255.255 – all bits are ignored; matches any IP**
2. 0.0.0.0
3. 0.255.255.255
4. 255.255.255.0

### 35. How is a wildcard mask for an IPv4 ACL calculated from a subnet mask?
1. **✅ bitwise NOT of the subnet mask; numerically, 255.255.255.255 minus the mask in each octet**
2. the wildcard is always equal to the subnet mask
3. the wildcard equals 255 minus the mask only if the mask is /24
4. the wildcard is always 0.0.0.255

### 36. Which rule is implicitly added to the end of any Cisco ACL?
1. **✅ deny any — for an extended ACL, "deny ip any any"; anything that does not match an explicit "permit" is blocked**
2. permit any
3. there is no implicit rule
4. permit tcp any any established

### 37. In what order are ACL entries processed when a packet is checked?
1. **✅ from top to bottom; the first match wins, and subsequent lines are not checked**
2. from bottom to top
3. in order of the most specific rule
4. from the least specific rule to the most specific rule

### 38. Where is it recommended to place a standard ACL that filters based solely on the source address?
1. **✅ close to the destination, to avoid blocking legitimate traffic from the source to other nodes**
2. close to the traffic source
3. in the middle of the network
4. the location does not matter

### 39. Where is it recommended to place an extended ACL that specifies destination ports and addresses?
1. **✅ close to the source, to filter out unwanted traffic as early as possible and conserve network resources**
2. close to the destination
3. only on loopback interfaces
4. on any interface; the effect is the same

### 40. Which command applies ACL 110 to inbound traffic on the GigabitEthernet0/0 interface?
1. **✅ ip access-group 110 in — in interface configuration mode**
2. access-group 110 in GigabitEthernet0/0
3. apply access-list 110 in
4. ip acl 110 in

### 41. What is the main advantage of a named ACL over a numbered one?
1. **✅ a named ACL allows for the insertion or deletion of individual lines by sequence number without having to remove the entire ACL**
2. a named ACL does not support extended syntax
3. a named ACL operates faster at the hardware level
4. a named ACL does not have an implicit "deny any" at the end

### 42. Which command creates a named extended ACL called WEB_FILTER?
1. **✅ ip access-list extended WEB_FILTER**
2. access-list extended name WEB_FILTER
3. ip acl extended WEB_FILTER
4. access-list name WEB_FILTER extended

### 43. How can you remove a specific line with a sequence number of 30 from within a named ACL without affecting the rest of the entries?
1. **✅ the `no 30` command in named ACL configuration mode**
2. `delete sequence 30`
3. `no permit ... 30` (re-entering the full line)
4. `remove 30`

### 44. What happens if an ACL is applied to an interface, but the ACL contains no `permit` rules?
1. **✅ all traffic in that direction will be blocked due to an implicit `deny any`**
2. all traffic will be permitted
3. the ACL will be ignored by the interface
4. the interface will automatically enter a `shutdown` state

### 45. Which command creates a standard numbered ACL 10 that permits only host 192.168.1.5 (with all other traffic implicitly denied)?
1. **✅ access-list 10 permit host 192.168.1.5**
2. access-list 10 permit 192.168.1.5 255.255.255.255
3. access-list 10 deny any; access-list 10 permit 192.168.1.5
4. access-list 10 allow 192.168.1.5

### 46. Which extended ACL command permits TCP traffic from the 10.0.0.0/8 network to host 192.168.1.10 on port 80?
1. **✅ access-list 100 permit tcp 10.0.0.0 0.255.255.255 host 192.168.1.10 eq 80**
2. access-list 100 permit tcp 10.0.0.0 255.0.0.0 host 192.168.1.10 eq 80
3. access-list 100 permit 10.0.0.0 0.255.255.255 192.168.1.10 255.255.255.255 eq 80
4. access-list 100 permit tcp any host 192.168.1.10 eq 80

### 47. Which wildcard mask will match all hosts with an odd-numbered last octet in the 10.1.1.0/24 network?
1. **✅ 10.1.1.1 0.0.0.254 — the least significant bit is checked (set to 1), while the other 7 bits are ignored, thus selecting odd numbers**
2. 10.1.1.0 0.0.0.254
3. 10.1.1.1 0.0.0.255
4. 10.1.1.0 0.0.0.1

### 48. Which operator in an extended ACL specifies a range of TCP ports from 20 to 25, inclusive?
1. **✅ range 20 25**
2. eq 20-25
3. gt 20 lt 25
4. between 20 25

---

## ACL Logging, Sequence Numbers & Advanced Matching

### 49. What does the `log` keyword do when placed at the end of an ACL entry?
1. **✅ sends matching packets to the log — console/syslog — and continues processing with the next line**
2. blocks the packet and logs it
3. enables debugging for the entire interface
4. disables logging for a specific line

### 50. What is the difference between `log-input` and `log` in an ACL?
1. **✅ `log-input` additionally displays the ingress interface and the source L2 address — useful for tracking attacks originating from multiple input ports**
2. `log-input` only generates a log entry for the first match per second
3. `log-input` logs only inbound traffic, while `log` logs outbound traffic
4. there is no difference; they are synonyms

### 51. What is the key difference between the `log` keyword and `log-input` at the end of the Cisco IOS ACL line?
1. log-input records only incoming traffic, and log - only outgoing traffic
2. **✅ log-input additionally records the input interface and the MAC address of the packet source in the log**
3. log-input sends logs only to the Syslog server, and log - only to the console buffer
4. log-input does not load the central processing unit (CPU) of the router

### 52. Which command applies ACL 15 to inbound VTY connections (SSH/Telnet) on a Cisco device?
1. **✅ `access-class 15 in` — in `line vty 0 4` mode**
2. `ip access-group 15 in` — in `line vty 0 4` mode
3. `apply access-list 15 in vty`
4. `vty access-group 15 in`

### 53. What is the difference between applying an ACL in the `in` direction versus the `out` direction on an interface?
1. **✅ `in` filters packets arriving at an interface before they reach the routing table; `out` filters packets leaving an interface after the routing decision has been made**
2. `in` filters only inbound ICMP traffic, while `out` filters TCP traffic
3. `in` and `out` process the same traffic; the only difference is in the logs
4. `in` applies to the source address, while `out` applies to the destination address

### 54. Which command renumbers the lines of a named ACL called `WEB_FILTER`, starting from 10 with an increment of 20?
1. **✅ ip access-list resequence WEB_FILTER 10 20**
2. resequence access-list WEB_FILTER 10 20
3. ip access-list resequence extended WEB_FILTER 10 20
4. access-list WEB_FILTER renumber 10 20

### 55. Which command adds a new "permit" line to the middle of a named ACL at a specific position—number 25 (between existing entries 20 and 30)?
1. **✅ 25 permit tcp host 10.1.1.1 any eq 443 — while in "ip access-list extended NAME" configuration mode**
2. permit 25 tcp host 10.1.1.1 any eq 443
3. insert 25 permit tcp host 10.1.1.1 any eq 443
4. add line 25 permit tcp host 10.1.1.1 any eq 443

### 56. What does the "remark" command do within an ACL?
1. **✅ it adds a text comment or description to a specific line or the ACL as a whole, without affecting packet filtering**
2. it enables an extended packet inspection mode
3. it marks packets for subsequent QoS processing
4. it flags packets as suspicious and logs them

### 57. How does an extended ACL behave when processing fragmented IPv4 packets?
1. **✅ the first fragment is evaluated against the full ACL, including L4 fields; subsequent fragments, which lack an L4 header, are evaluated only against the L3 portion of the rules, while L4 conditions are ignored**
2. all fragments are evaluated identically against the full ACL
3. fragments are automatically blocked by any extended ACL
4. an ACL cannot see non-fragmented packets at all

### 58. What is a "reflexive ACL," and what is its advantage over the "established" keyword?
1. **✅ Reflexive ACLs dynamically create temporary "permit" rules for return traffic based on outbound sessions—for both TCP and UDP; the "established" keyword works only for TCP, relying on ACK/RST flags, and can be bypassed by a spoofed packet containing an ACK flag.**
2. A reflexive ACL is simply another name for the "established" feature.
3. Reflexive ACLs always perform faster at the hardware level.
4. Unlike the "established" feature, reflexive ACLs support only TCP.

### 59. Is it possible to mix "deny" and "permit" rules in any order within a single ACL (e.g., deny, permit, deny, permit)?
1. **✅ Yes, it is possible; the administrator determines the order, and an implicit "deny any" is added only at the very end.**
2. No, all "deny" rules must appear before any "permit" rules.
3. No, only one "deny" rule is permitted per ACL.
4. It is possible, but only if the ACL is a named ACL rather than a numbered one.

### 60. Which command allows only ICMP Echo Requests (Type 8, ping) from the 10.0.0.0/8 network to the host 192.168.1.10?
1. **✅ access-list 100 permit icmp 10.0.0.0 0.255.255.255 host 192.168.1.10 echo**
2. access-list 100 permit icmp 10.0.0.0 0.255.255.255 host 192.168.1.10 echo-request
3. access-list 100 permit icmp any host 192.168.1.10
4. access-list 100 permit icmp 10.0.0.0 0.255.255.255 host 192.168.1.10 eq 8

### 61. What does the "established" keyword do in an extended TCP ACL?
1. **✅ it permits TCP segments with the ACK or RST flag set—that is, return traffic for an already established connection initiated from the internal network**
2. it permits new TCP connections only from the internal network
3. it enables stateful inspection on a Cisco router
4. it blocks all UDP traffic on the interface

---

## ACL — Special Cases & Matching Scenarios

### 62. An incoming ACL is assigned on interface G0/0, allowing only HTTP traffic (permit tcp any any eq 80). Will ping from this same router towards the neighbor behind interface G0/0 work?
1. No, the incoming ACL will block the ICMP Echo Reply
2. **✅ No, the outgoing Echo Request will go away, but the Echo Reply will be dropped by the incoming ACL on G0/0**
3. Yes, since traffic initiated by the router itself completely bypasses the incoming ACL
4. No, the router will not be able to send even the outgoing Echo Request

### 63. Which line in the extended ACL will only match TCP packets whose destination port number is in the range 20 through 21, inclusive?
1. permit tcp any any eq 20 21
2. **✅ permit tcp any any range 20 21**
3. permit tcp any any gt 19 lt 22
4. permit tcp any any between 20 21

### 64. What happens to fragmented IP packets (the second and subsequent fragments) if the extended ACL has the rule deny tcp any any eq 80 followed by permit ip any any?
1. All fragments will be blocked by the first rule
2. **✅ The second and subsequent fragments do not contain a TCP header with a port number and can pass through the permit ip any any rule**
3. The router will automatically collect all fragments before checking the ACL
4. The second fragment will be discarded with an implicit deny any

### 65. What address and wildcard mask in the ACL will match all hosts whose second octet is 16, 17, 20 or 21 on the 10.0.0.0/8 network (and no others)?
1. 10.16.0.0 0.5.255.255
2. **✅ 10.16.0.0 0.5.255.255 - yes, since the difference between 16 and 20 is 4, and between 16 and 17 is 1; 4 + 1 = 5**
3. 10.16.0.0 0.4.255.255
4. 10.16.0.0 0.7.255.255

### 66. Which command will allow you to apply an ACL to traffic passing through an L2 switch within the same VLAN (without routing to L3)?
1. ip access-group VLAN_ACL in inside interface vlan 10
2. **✅ vlan filter VLAN_ACL vlan-list 10**
3. switchport access-group VLAN_ACL in
4. ip access-class VLAN_ACL in

### 67. What action will the VACL (VLAN Access Control List) perform if the action keyword is not specified in its vlan access-map construction?
1. Default is action drop
2. **✅ Default is action forward**
3. Cisco IOS will not allow you to exit configuration mode without explicitly specifying action
4. Packets will be sent to the CPU for further inspection

### 68. If you enter the `access-list 105 permit ip 192.168.1.10 0.0.0.0 any` command into the router configuration, how exactly does Cisco IOS store this line in `show running-config`?
1. Exactly in the same form: 192.168.1.10 0.0.0.0
2. **✅ Automatically replaces with host 192.168.1.10**
3. Replaces the mask with 255.255.255.255
4. Adds the word log to the end of the line

### 69. Is it possible to use ICMP protocol filtering within a single named standard ACL (`ip access-list standard TEST`)?
1. Yes, by specifying protocol number 1
2. **✅ No, standard ACLs only check the source IP address**
3. Yes, but only for the `ping` command (echo and echo-reply)
4. Yes, if the ACL is applied in the outbound (`out`) direction

### 70. Which protocol must be permitted in an extended ACL to allow GRE (tunneling) traffic to pass through an interface?
1. `permit udp any any eq 47`
2. `permit tcp any any eq 47`
3. **✅ `permit gre any any`**
4. `permit ipip any any`

### 71. What happens if you include `permit tcp any any ack` in an extended ACL?
1. Only the very first packet of the TCP handshake (SYN) will be permitted
2. **✅ All TCP packets with the ACK flag set will be permitted, including return traffic, but the initial SYN packet—which lacks the ACK flag—will be dropped**
3. Only connection-termination packets (FIN) will be permitted
4. The command will result in an error, as only the `established` flag can be checked

### 72. How will a router behave if a packet matches a `permit` rule in an ACL, but there is no route to the packet's destination network in the routing table (RIB)?
1. The packet will still be sent via the default gateway, even if one does not exist.
2. **✅ The ACL will permit the packet, but the router will subsequently drop it due to the lack of a route and send an "ICMP Destination Unreachable" message.**
3. The "matches" counter in the ACL will not increment.
4. The packet will be sent back for re-evaluation against the ACL.

### 73. Which ACL entry will match all addresses in the 172.16.10.0/24 subnet, EXCEPT for the very first address (172.16.10.0) and the final broadcast address (172.16.10.255)?
1. 172.16.10.1 0.0.0.254
2. **✅ It is not possible to specify this in a single ACL entry; it would require at least 2–3 rules using bitmasks, or explicit "deny" statements for .0 and .255.**
3. 172.16.10.1 0.0.0.253
4. 172.16.10.0 0.0.0.254

### 74. If an interface is configured with PBR (Policy-Based Routing) using a route-map that references an ACL named MATCH_WEB (permit tcp any any eq 80), what happens to a packet that does NOT match this ACL?
1. The packet is immediately dropped, as there is an implicit "deny any" at the end of the ACL
2. **✅ The packet is not subject to PBR and is routed in the standard way using the routing table**
3. The packet is sent to a "black hole" (Null0)
4. The router blocks the interface due to a policy mismatch

---

## NAT (Network Address Translation)

### 75. Which command marks the GigabitEthernet0/0 interface as "inside" for classic NAT?
1. **✅ ip nat inside - in interface configuration mode**
2. nat inside enable
3. ip nat interface inside
4. inside nat enable

### 76. Which command configures a 1:1 static NAT mapping the internal address 192.168.1.10 to the external public address 203.0.113.10?
1. **✅ ip nat inside source static 192.168.1.10 203.0.113.10**
2. ip nat static 192.168.1.10 203.0.113.10
3. nat inside static 192.168.1.10 203.0.113.10
4. ip nat source inside 192.168.1.10 203.0.113.10

### 77. Which command configures PAT (overload) using ACL 1 and the external IP address of the GigabitEthernet0/1 interface?
1. **✅ ip nat inside source list 1 interface GigabitEthernet0/1 overload**
2. ip nat inside source list 1 interface GigabitEthernet0/1
3. ip nat inside source list 1 GigabitEthernet0/1 overload
4. ip pat source list 1 interface GigabitEthernet0/1

### 78. How many external addresses are contained in a pool created by the command `ip nat pool OUT 203.0.113.10 203.0.113.20 netmask 255.255.255.0`?
1. **✅ 11 addresses: from .10 to .20 inclusive**
2. 10 addresses
3. one address (.10)
4. 256 addresses for the entire subnet

### 79. Which command associates ACL 1 with the pool named "OUT" and enables overload (PAT) for the address pool?
1. **✅ ip nat inside source list 1 pool OUT overload**
2. ip nat inside source pool OUT list 1 overload
3. ip nat inside source list 1 overload pool OUT
4. ip pat inside list 1 pool OUT

### 80. In what order is a packet processed when moving from an "inside" interface to an "outside" interface?
1. **✅ a routing decision is made first, followed by NAT translation as the packet exits the "outside" interface**
2. NAT is performed before the routing decision
3. NAT and routing are performed simultaneously
4. The ACL is applied before NAT, followed by routing

### 81. Which command displays the current active NAT translations (the translation table)?
1. **✅ show ip nat translations**
2. show nat translations
3. show ip translations
4. show ip nat sessions

### 82. Which command clears ALL dynamic translations from the NAT table (used when the public IP address changes)?
1. **✅ clear ip nat translation \***
2. clear ip nat all
3. clear nat translations
4. delete ip nat translations all

### 83. Which command configures port forwarding, mapping external TCP port 8080 on the GigabitEthernet0/1 interface to the internal address 192.168.1.10:80?
1. **✅ ip nat inside source static tcp 192.168.1.10 80 interface GigabitEthernet0/1 8080**
2. ip nat inside source static tcp 192.168.1.10 80 203.0.113.1 8080
3. ip port-forward 8080 to 192.168.1.10 80
4. ip nat static tcp 192.168.1.10 80 GigabitEthernet0/1 8080

### 84. What is the default timeout for TCP NAT translations on Cisco IOS?
1. **✅ 86400 seconds – 24 hours; the session remains active until it is closed via a FIN/RST packet or this timer expires**
2. 3600 seconds
3. 300 seconds
4. 60 seconds

### 85. What is the default timeout for UDP NAT translations on Cisco IOS?
1. **✅ 300 seconds – 5 minutes of inactivity**
2. 86400 seconds
3. 60 seconds
4. 30 seconds

### 86. What does Cisco IOS do by default for active-mode FTP through NAT (TCP/21 control connection)?
1. **✅ FTP ALG/fixup is enabled by default: the router inspects the control connection and rewrites the IP address within the PORT/PASV command to match the external NAT address**
2. It ignores the L7 payload and makes no modifications
3. It completely blocks active FTP
4. It forces the use of passive mode only

### 87. Which NAT model on Cisco devices allows a single interface to serve as both "inside" and "outside" simultaneously (e.g., for hairpinning/NAT-on-a-stick)?
1. **✅ NAT Virtual Interface – enabled using the `ip nat enable` command on interfaces, replacing `ip nat inside`/`outside`**
2. The classic model using `ip nat inside` and `ip nat outside` – this is supported on any interface
3. Only static NAT supports this
4. This is fundamentally impossible on Cisco IOS

### 88. What does the command `ip nat outside source static 203.0.113.50 10.0.0.50` do?
1. **✅ translates the external IP 203.0.113.50 to 10.0.0.50 for packets arriving at the outside interface from an external source — used when address spaces of two networks overlap**
2. translates the internal 10.0.0.50 to the external 203.0.113.50
3. forwards external port 50 to internal port 50
4. the same as `ip nat inside source static`

### 89. What happens if all addresses in a NAT pool are exhausted and `overload` (PAT) is NOT enabled?
1. **✅ new sessions will be blocked until a translation becomes available; messages indicating a lack of addresses in the pool will appear in the logs**
2. NAT will automatically switch to `overload` mode using the last available address
3. the router will automatically create static translations
4. nothing — NAT will continue to function using the single address from the pool

### 90. Which command displays statistics—such as the number of active translations, matches against rules, and misses?
1. **✅ show ip nat statistics**
2. show nat stats
3. show ip nat info
4. show ip nat translations detail
