# Lab 01 – Two offices: VLSM, static routing and DHCP

Cisco Packet Tracer 9.0 · 2 × Cisco 1941 routers · 2 × Catalyst 2960 switches · 9 laptops · 1 PC · 1 server

## About this lab (in my own words)

**What this network does**
This network connects two offices to each other. I practised something I did in college. First I configured the computers manually, then I continued with the terminal (CLI).

**What I did, step by step**
1. I built two offices, Rabat and Casa. Each office has a switch and a router, and the two routers are connected with a cable.
2. I split one network into three smaller networks: a big one for Rabat, a small one for Casa, and a tiny one for the link between the routers.
3. I added static routes, so each router knows the way to the other office.
4. I fixed a mistake on the server: the gateway was 192.169.10.1 instead of 192.168.10.1.
5. I made the routers give IP addresses to the laptops automatically (DHCP), so I did not need to type every IP by hand.
6. I gave every router and switch a name, and I protected them with passwords.
7. I tested with ping from Rabat to Casa, and it worked.

**The hardest part**
The hardest part was the terminal. There was too much to remember, so I wrote some commands down. I also made some typing mistakes on the Casa router, but I learned how to read the error and fix it.

**What I learned**
I learned many things, like how to build a server and connect it to the switch, the switch to the router, and then the laptops. I used cables to make my network more secure. In the next lab I will try to connect devices without cables (wireless), secure them and learn more about it.

---

## IP addressing plan (VLSM from 192.168.10.0/24)

| Network | Subnet | Usable hosts | Gateway |
|---------|--------|--------------|---------|
| Rabat office LAN | 192.168.10.0/28 | 14 | 192.168.10.1 (Rabat G0/0) |
| Casa office LAN | 192.168.10.16/29 | 6 | 192.168.10.17 (Casa G0/0) |
| Link between routers | 192.168.10.24/30 | 2 | Rabat G0/1 .25 ↔ Casa G0/1 .26 |

| Device | Address |
|--------|---------|
| Server0 | 192.168.10.10 (static) |
| Rabat laptops + PC1 | 192.168.10.2 – .9 (DHCP) |
| Casa laptops | 192.168.10.18 – .19 (DHCP) |

## What I configured

- **VLSM subnetting** – three subnet sizes (/28, /29, /30) to avoid wasting addresses
- **Static routes** on both routers so each office can reach the other
- **DHCP server on each router** (pools `RABAT-LAN` and `CASA-LAN`), with the router and server addresses excluded
- **Hostnames** on all routers and switches
- **Security basics** – `enable secret`, console password + `login`, `service password-encryption`
- `no ip domain-lookup` so a typo does not freeze the CLI with a DNS lookup

Key commands (Rabat):

```
ip dhcp excluded-address 192.168.10.1
ip dhcp excluded-address 192.168.10.10
ip dhcp pool RABAT-LAN
 network 192.168.10.0 255.255.255.240
 default-router 192.168.10.1
!
ip route 192.168.10.16 255.255.255.248 192.168.10.26
```

Full configs are in [`configs/`](configs/) (passwords removed).

## Testing

- All laptops and PC1 received an IP address by DHCP ✅
- `ping 192.168.10.18` from Laptop0 (Rabat) to Laptop7 (Casa): **4/4 replies, 0% loss** ✅
  (first try lost 2 packets while ARP learned the MAC addresses – normal)
- **TTL = 126** → 128 − 126 = 2 routers on the path (Rabat and Casa) ✅
- Console and enable passwords tested on all devices ✅

## Problems I fixed

| Problem | Cause | Fix |
|---------|-------|-----|
| Laptops had no IP | Not configured | DHCP pools on both routers |
| Server could not reach the other office | Gateway typo `192.169.10.1` | Changed to `192.168.10.1` |
| `% Invalid input detected` | Typos (`runing`, missing `pool`) | Read the `^` marker, use **Tab** to autocomplete |
| `copy` command failed | I was still in `(config)#` mode | `end` first, or use `do copy run start` |
| CLI froze: *Translating "end"…* | Router tried to resolve a typo with DNS | `no ip domain-lookup` |

## Files

- [`Worldwide-Progress.pkt`](Worldwide-Progress.pkt) – Packet Tracer file
- [`configs/`](configs/) – running-config of each device
