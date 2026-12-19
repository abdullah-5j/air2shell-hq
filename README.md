<p align="center">
  <img src="assets/a2s.png" width="96" alt="Air2Shell">
</p>

# Air2Shell HQ

**Network design and security in Cisco Packet Tracer** · Muhammad Abdullah

Air2Shell (A2S) is a cybersecurity startup I imagined with four founders, ten employees and an academy for twenty interns. I built its office network around a question I could test at two desks. **Could an analyst read the shift handover on a company PC while the same page stayed private on their personal laptop?**

The company PC loaded the handover. The personal laptop could reach the simulated provider website, but its request to the staff server timed out. The most useful part of this project was learning how to tell a deliberate restriction from a broken network.

[Topology](#topology) · [Access tests](#access-tests) · [Routing and NAT](#routing-and-nat) · [Public website](#public-website) · [Operations](#operations) · [Lessons](#lessons)

## Topology

[![Air2Shell office, two intern academies, server room, public DMZ and simulated provider in Packet Tracer](assets/hq-topology.png)](assets/hq-topology.png)

*Five access switches feed one multilayer core. The branch on the right leads to the edge router, public server and simulated ISP. Select the image to read the device labels.*

I used a **collapsed core** for this 61-device lab. One Cisco 3560 connects five Cisco 2960 access switches, routes between VLANs and applies access rules. A Cisco 2911 at the office boundary handles address translation and the public server network. A second 2911 simulates the provider.

The two academy rooms share VLAN 30 because their users need the same resources. At the staff switch, two adjacent ports lead to different networks. Port 12 serves guest Wi-Fi and port 13 serves personal devices. Each access point uses WPA2-PSK with AES. The switch port determines which VLAN receives its traffic.

<details>
<summary><strong>IP plan and trunk map</strong> · 10 VLANs, 5 DHCP pools, 43 DHCP clients</summary>

I matched each VLAN number to the third octet. The office gateways use `.1` on the core. The edge owns `10.42.70.1` for the public network.

| VLAN | Purpose | Subnet | Allocation |
|---:|---|---|---|
| 10 | Founders | `10.42.10.0/27` | DHCP .10–.30 |
| 20 | Staff | `10.42.20.0/27` | DHCP .10–.30 |
| 30 | Academies A and B | `10.42.30.0/26` | DHCP .10–.62 |
| 40 | Personal devices | `10.42.40.0/27` | DHCP .10–.30 |
| 45 | Guests | `10.42.45.0/27` | DHCP .10–.30 |
| 50 | Internal services | `10.42.50.0/27` | DHCP/DNS .10, staff portal .11, logs and time .12 |
| 60 | Training | `10.42.60.0/28` | Training portal .10 |
| 70 | Public DMZ | `10.42.70.0/28` | Public server .10 |
| 90 | Management | `10.42.90.0/28` | Access switches .2–.6, admin PC .10 |
| 254 | Transit | `10.42.254.0/30` | Core .1, edge .2 |

The /26 gives both academies room for 53 leases after reserving the lower addresses. The /30 transit subnet has exactly two usable addresses for the two routing devices.

| Core port | Access switch | VLANs carried on the 802.1Q trunk |
|---|---|---|
| Fa0/1 | Founders | 10, 90 |
| Fa0/2 | Staff and Wi-Fi | 20, 40, 45, 90 |
| Fa0/3 | Academy A | 30, 90 |
| Fa0/4 | Academy B | 30, 90 |
| Fa0/5 | Server room | 50, 60, 90 |

Each access switch uses `Fa0/24` for its trunk. On the core, `Fa0/24` serves a different purpose. It connects to the edge router in VLAN 254.

</details>

## Access tests

The core checks requests as they enter from each user VLAN. I allowed DHCP first so new devices could get an address, followed by the services each group needs. Each list ends with `deny ip any any`.

| Source | Internal DNS | Staff portal | Training portal | ISP test site |
|---|:---:|:---:|:---:|:---:|
| Founders and staff | Allow | Allow | Allow | Allow |
| Interns | Allow | Deny | Allow | Allow |
| BYOD and guests | Deny | Deny | Deny | Allow |

The table describes routed access to specific services. Each web permission covers TCP port 80 on one server. Devices sharing a VLAN can exchange local traffic without passing through these rules.

### The same staff address from two devices

![Intern PC16 opens the training portal by name and the staff PC opens the handover at 10.42.50.11](assets/internal-portals.png)

*On the right, the staff PC loads `10.42.50.11`. On the left, PC16 opens the training site by name.*

![The guest laptop reaches the ISP test page while the BYOD laptop times out at the staff server IP](assets/wireless-access.png)

*The guest laptop reaches the simulated ISP. The personal laptop on the right times out at the same staff IP that worked above.*

I also loaded `198.51.100.10` from the personal laptop to check its connection. Using the staff server's numeric address ruled out a missing DNS setting as the reason for its timeout. The working server, working laptop connection and matching ACL make the result meaningful.

<details>
<summary><strong>Trace an intern request through DHCP, DNS and the core ACL</strong></summary>

PC16 received `10.42.30.10/26`. Its gateway relayed DHCP to `10.42.50.10`, which also hosts two DNS records.

| Name | Address |
|---|---|
| `training.air2shell.test` | `10.42.60.10` |
| `staff.air2shell.test` | `10.42.50.11` |

Both names can resolve for an intern. Only the training server has a matching internal HTTP permit. Here is the relevant core configuration with numeric port values.

```text
interface Vlan30
 ip address 10.42.30.1 255.255.255.192
 ip helper-address 10.42.50.10
 ip access-group A2S-INTERNS-IN in
!
ip access-list extended A2S-INTERNS-IN
 permit udp any eq 68 host 255.255.255.255 eq 67
 permit udp 10.42.30.0 0.0.0.63 eq 68 host 10.42.50.10 eq 67
 permit udp 10.42.30.0 0.0.0.63 host 10.42.50.10 eq 53
 permit tcp 10.42.30.0 0.0.0.63 host 10.42.50.10 eq 53
 permit tcp 10.42.30.0 0.0.0.63 host 10.42.60.10 eq 80
 permit tcp 10.42.30.0 0.0.0.63 host 198.51.100.10 eq 80
 deny ip any any
```

The core routes the permitted request directly from VLAN 30 into VLAN 60. The training server sends its response through `10.42.60.1`. The whole exchange stays inside HQ.

</details>

## Routing and NAT

Two addresses on the provider side have different jobs.

| Traffic | Address at the edge | What happens |
|---|---|---|
| Office client opens the ISP website | `203.0.113.2` | Port address translation (PAT) lets five client networks share one address. The edge tracks each connection so the response reaches the correct device. |
| Outside visitor opens the A2S homepage | `203.0.113.10:80` | Static TCP forwarding delivers the request to `10.42.70.10:80` in the DMZ. |

The core sends external traffic to the edge at `10.42.254.2`. The edge sends it on to the ISP at `203.0.113.1`. **The return path matters.** After reversing a client's translation, the edge uses one of eight static routes through the core at `10.42.254.1`.

<details>
<summary><strong>See the routing commands and the live translation table</strong></summary>

The edge and ISP share `203.0.113.0/30`. The website address falls outside that link, so the ISP needs the separate /32 route shown below. These are excerpts from three devices.

```text
! A2S-CORE-SW
ip route 0.0.0.0 0.0.0.0 10.42.254.2

! A2S-EDGE-R1
ip route 0.0.0.0 0.0.0.0 203.0.113.1
ip nat inside source list A2S-PAT interface GigabitEthernet0/2 overload
ip nat inside source static tcp 10.42.70.10 80 203.0.113.10 80

! A2S-ISP-R1
ip route 203.0.113.10 255.255.255.255 203.0.113.2
```

![Guest and BYOD connectivity checks beside the edge router's NAT table with one static and ten dynamic entries](assets/edge-translations.png)

*This capture predates the final client ACLs. The temporary ICMP entries came from early ping checks. The permanent TCP mapping publishes the website. I used HTTP for the final access tests because the client rules restrict ICMP.*

</details>

## Public website

The outside test PC sits on the ISP network at `192.0.2.10`. The edge permits HTTP from that specific host to the published address. On the server switch, VLAN 70 connects the public server directly to its edge gateway through ports 5 and 23. The internal trunk never carries VLAN 70.

![The designated outside visitor opens the public Air2Shell site and sees a fictional staff meeting notice](assets/outside-visitor.png)

**The visitor could read the meeting details.** I put a fictional staff notice on the public page to demonstrate a publishing mistake. The visitor never had to connect to the staff portal. The network delivered exactly the page it was configured to serve.

For a real deployment, I would move that notice to the staff portal and include an outside view of the public page in the release check.

## Operations

| Control | Implementation | What I checked |
|---|---|---|
| Wired access | Sticky port security on 44 endpoint ports, one MAC per port, restrict mode. Trunks and APs are excluded. | Staff `Fa0/1` was secure-up with one learned address and zero recorded violations. |
| Remote administration | SSHv2 and local login on six switches and the edge. VTY list 19 permits the admin PC at `10.42.90.10`. | The admin PC reached the edge prompt and ran `show ip interface brief`. |
| Event history | Seven HQ devices send Syslog to `10.42.50.12` and use it for NTP. | The server received events from seven sources. The core reported stratum 2 and selected that time source. |

<details>
<summary><strong>Core ACL output, clock synchronization and verification commands</strong></summary>

![Intern, guest and BYOD access lists followed by the core switch's selected NTP peer](assets/core-acls-and-ntp.png)

| Device | Commands | Look for |
|---|---|---|
| Access switch | `show vlan brief` | The endpoint port in the intended VLAN |
| Both ends of an uplink | `show interfaces trunk` | Required VLANs active and forwarding |
| Core and edge | `show ip route` and `show access-lists` | Next hop, return route and service permits |
| Edge | `show ip nat translations` and `show ip nat statistics` | The permanent HTTP mapping and temporary entries during a request |
| Staff switch | `show port-security interface fastEthernet0/1` | Port state, learned MAC count and violations |
| Core | `show ntp status` and `show ntp associations` | Synchronization and the selected peer |

</details>

## Lessons

**The DHCP failure taught me where to start.** Several clients had `169.254.x.x` addresses. The clue was that the infrastructure server could not reach its own gateway. Its switch port was in VLAN 1, and only VLAN 1 was active on the trunk. After restoring VLAN 50 and correcting the staff port assignments, I waited until the required VLANs appeared in the forwarding list. PC16 then received `10.42.30.10`.

For the next network, I would start with four questions.

1. Which devices can share a local network, and which need a routed boundary?
2. For each service, which client should succeed and which should be denied?
3. Where does the reply go after routing and any address translation?
4. What can a visitor actually read on the public page?

This simulation uses plain HTTP and a single core. My first upgrades would be HTTPS, individual portal accounts and a second path for internal traffic if the core fails.
