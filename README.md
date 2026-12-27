# National Disaster Management and Emergency Coordination Network (NDMECN)

A six-department network built in Cisco Packet Tracer. It has automatic addressing, DNS, two websites, email between two domains, and a backup path that takes over when the main link of the weather department fails.




## Features

- **VLSM addressing:** 12 subnets from `10.5.0.0/16`
- **DHCP:** one router-based server and two dedicated servers, with relay for three departments
- **Dynamic routing:** RIPv2 on DOH, WMD and SCC
- **Static routing:** next-hop, exit-interface, default and floating routes
- **DNS and web:** two websites opened by name
- **Email:** two domains that can send mail to each other (SMTP and POP3)
- **Failover:** traffic from WMD to DOH moves to a backup path when the main link is lost

## Departments

| Department | Hosts | Routing | Servers |
|---|---|---|---|
| Disaster Operations Headquarters (DOH) | 375 | RIPv2 and static | DNS, web |
| Regional Distribution Hub (RDH) | 340 | Exit-interface static | DHCP |
| Supply Chain Coordination (SCC) | 285 | RIPv2 | None |
| Weather Monitoring Division (WMD) | 195 | RIPv2 and floating static | Email |
| Community Assistance Desk (CAD) | 145 | Default static | Email |
| Emergency Field Response (EFR) | 120 | Next-hop static | DHCP, web |

Each department has one router, one switch, one printer and three PCs that stand for all its hosts.

## Addressing

| Network | Address | Gateway |
|---|---|---|
| DOH LAN | `10.5.0.0/23` | `10.5.0.1` |
| RDH LAN | `10.5.2.0/23` | `10.5.2.1` |
| SCC LAN | `10.5.4.0/23` | `10.5.4.1` |
| WMD LAN | `10.5.6.0/24` | `10.5.6.1` |
| CAD LAN | `10.5.7.0/24` | `10.5.7.1` |
| EFR LAN | `10.5.8.0/25` | `10.5.8.1` |

| Network between routers | Address |
|---|---|
| Central switch (DOH, WMD, SCC) | `10.5.8.128/29` |
| DOH – EFR | `10.5.8.136/30` |
| SCC – EFR | `10.5.8.140/30` |
| EFR – RDH | `10.5.8.144/30` |
| RDH – WMD | `10.5.8.148/30` |
| RDH – CAD | `10.5.8.152/30` |

### Servers

| Server | Address | Service |
|---|---|---|
| DOH-DNS | `10.5.0.3` | DNS |
| DOH-Web | `10.5.0.4` | `www.disaster-command.lab` |
| EFR-Web | `10.5.8.4` | `www.field-alert.lab` |
| EFR-DHCP | `10.5.8.3` | DHCP for EFR |
| RDH-DHCP | `10.5.2.3` | DHCP for RDH and CAD |
| WMD-Email | `10.5.6.3` | `wmd.lab` |
| CAD-Email | `10.5.7.3` | `cad.lab` |

The DOH router gives addresses to DOH, WMD and SCC.

## How the failover works

WMD normally reaches DOH through the central switch, using a RIPv2 route with an administrative distance of 120. WMD and DOH also have floating static routes with a distance of 130. These stay out of the routing table until the RIP route is lost.

| State | Path from WMD to DOH | Hops to the DOH web server |
|---|---|---|
| Normal | WMD → central switch → DOH | 3 |
| Main link down | WMD → RDH → EFR → DOH | 5 |

## Getting started

1. Install Cisco Packet Tracer 8.2.1 or newer from [Cisco Networking Academy](https://www.netacad.com).
2. Open `NDMECN.pkt`.
3. Wait about one minute, until all links are green.

These logins are for the simulation only.

| Login | Password |
|---|---|
| Router console and Telnet | `cisco` |
| Router privileged mode (`enable`) | `class` |
| Email accounts | `cisco` |

## Testing

| Test | Where | What to do | Expected result |
|---|---|---|---|
| DHCP | DOH router | `show ip dhcp binding` | Leases for DOH, WMD and SCC |
| Connectivity | CAD-PC1 | `ping 10.5.0.3` | Replies from the DNS server |
| RIPv2 | WMD router | `show ip route` | Routes marked `R` |
| Static routes | EFR or RDH router | `show ip route` | Routes marked `S` |
| Websites | Any PC | Open both names in the Web Browser | Each department's own page |
| Email | WMD-PC1 | Send to `support@cad.lab` | Mail arrives on CAD-PC1 |

### Failover test

1. On WMD-PC1, run `tracert 10.5.0.4`. It shows 3 hops.
2. On the WMD router, turn off the main link:

   ```
   configure terminal
   interface g0/1
   shutdown
   end
   ```

3. Click **Fast Forward Time** until `show ip route` on DOH marks `10.5.6.0/24` with `S`. This can take up to 4 minutes, because DOH waits for its RIP timers.
4. Run `tracert 10.5.0.4` again. It now shows 5 hops.
5. Use `no shutdown` on the same port to restore the link.



## Known limitations

- CAD connects only to RDH, so it has no backup path.
- If the DOH–EFR link fails, EFR, RDH and CAD lose access to DOH and its DNS server.
- There is only one DNS server.
