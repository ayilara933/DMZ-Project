# DMZ Network Security Lab (Cisco Packet Tracer)

## Objective
Design and implement a Demilitarized Zone (DMZ) that lets the public reach a web server while keeping the internal network protected. A Cisco 2911 router with NAT and extended ACLs acts as the firewall.

## Topology

| Zone | Network | Devices |
|---|---|---|
| Inside | 192.168.10.0/24 | PC0, Switch0 |
| DMZ | 172.16.1.0/24 | Server0 (web server), Switch1 |
| Outside | 198.51.100.0/24 | PC1 (external user) |
| Firewall-to-ISP link | 203.0.113.0/24 | FW (Router1), ISP (Router2) |

The two switches are **not** connected to each other. Each connects only to its own firewall interface, which keeps the zones separate.

## IP Addressing

| Device | Interface | IP address | Gateway |
|---|---|---|---|
| FW | Gi0/0 (Outside) | 203.0.113.2/24 | 203.0.113.1 |
| FW | Gi0/1 (Inside) | 192.168.10.1/24 | n/a |
| FW | Gi0/2 (DMZ) | 172.16.1.1/24 | n/a |
| ISP | Gi0/0 | 203.0.113.1/24 | n/a |
| ISP | Gi0/1 | 198.51.100.1/24 | n/a |
| PC0 | NIC | 192.168.10.10/24 | 192.168.10.1 |
| Server0 | NIC | 172.16.1.10/24 | 172.16.1.1 |
| PC1 | NIC | 198.51.100.10/24 | 198.51.100.1 |

Public address of the web server (static NAT): **203.0.113.10**

## Security Policy

| Traffic | Decision | Reason |
|---|---|---|
| Outside to DMZ web server (TCP 80) | Allow | Public service |
| Outside to anything else | Deny | Protect internal network and DMZ |
| Outside to Inside | Deny | Internal network is private |
| DMZ to Inside (new connections) | Deny | A compromised server cannot reach internal hosts |
| Inside to DMZ | Allow | Users and admins manage the server |
| Inside to Outside | Allow (PAT) | Internet access |

## Configuration Summary

**NAT**
```
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface gigabitEthernet 0/0 overload
ip nat inside source static 172.16.1.10 203.0.113.10
```

**Access control lists**
```
ip access-list extended OUTSIDE-IN
 permit tcp any host 203.0.113.10 eq 80
 permit tcp any any established
 permit icmp any any echo-reply
 deny ip any any

ip access-list extended DMZ-IN
 permit tcp 172.16.1.0 0.0.0.255 192.168.10.0 0.0.0.255 established
 permit icmp 172.16.1.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 deny ip 172.16.1.0 0.0.0.255 192.168.10.0 0.0.0.255
 permit ip any any
```
OUTSIDE-IN is applied inbound on Gi0/0. DMZ-IN is applied inbound on Gi0/2.

## Test Results

| # | Test | Expected | Result |
|---|---|---|---|
| 1 | PC1 opens `http://203.0.113.10` | Allowed | Pass |
| 2 | PC1 pings 192.168.10.10 | Blocked | Pass |
| 3 | PC0 opens `http://172.16.1.10` | Allowed | Pass |
| 4 | PC0 pings 198.51.100.10 | Allowed | Pass |
| 5 | Server0 pings 192.168.10.10 | Blocked | Pass |
| 6 | ISP pings FW 203.0.113.2 | Blocked | Pass |

Verification on the firewall:
- `show access-lists` showed hit counters on the permit rule for web traffic and on the deny rules.
- `show ip nat translations` showed the static NAT entry and a live TCP session from 198.51.100.10 to the server.

Screenshots of every test are included in this repository as PNG files.

## Troubleshooting Notes
- **Swapped IP addresses on the ISP router:** the two interface addresses were entered on the wrong ports. This caused an overlap error and a web timeout. Fixed by clearing one address and re-entering both correctly.
- **Website timeout from outside:** the ACL counters showed the request was allowed and NAT created the session, so the fault was on the return path. Checking the routing and clearing stale NAT entries fixed it.

## Conclusion
The DMZ allows the public to reach only the web server on port 80. Outside users cannot reach the internal network, and the DMZ server cannot start connections to it. Inside users keep full access to the DMZ and the outside.

## Possible Improvements
- Restrict outbound traffic from the DMZ to only what the server needs
- Add HTTPS (port 443) with a certificate
- Add an IDS/IPS between the outside and the DMZ
- Use a second firewall for a layered (dual-firewall) DMZ
- Replace the router with a dedicated firewall such as an ASA

## Files
- `dmz-lab.pkt`: Packet Tracer file
- `*.png`: topology and test screenshots
- `fw-router.txt`, `isp-router.txt`: router configurations
