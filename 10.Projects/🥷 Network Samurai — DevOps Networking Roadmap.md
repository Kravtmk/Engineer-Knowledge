# 🥷 Network Samurai — DevOps Networking Roadmap

**Goal:** уверенный уровень сетей, достаточный для DevOps / Linux / Docker / Kubernetes troubleshooting.

**Target:** ~25–35 часов практики.

**Rule:** понять → проверить руками → объяснить своими словами → идти дальше.

---

## Progress

-  Stage 1 — Host & LAN basics — **~1.5 h**
    
-  Stage 2 — TCP / UDP / Ports — **2–3 h**
    
-  Stage 3 — DNS — **3–4 h**
    
-  Stage 4 — Routing — **3–4 h**
    
-  Stage 5 — NAT & Firewall — **3–4 h**
    
-  Stage 6 — Linux Network Toolkit — **3–4 h**
    
-  Stage 7 — Docker Networking — **3–4 h**
    
-  Stage 8 — Kubernetes / K3s Networking — **4–6 h**
    
-  Stage 9 — Production Troubleshooting — **3–4 h**
    

**Current progress:** ~5–7%

---

# Stage 1 — Host & LAN Basics

**Time:** 2–3 h  
**Status:** 🟡 In progress

## Goal

Understand how one Linux host communicates with another.

## Theory

-  Network interface
    
-  IPv4 address
    
-  `/24` and subnet
    
-  Loopback `127.0.0.1`
    
-  Default gateway
    
-  MAC address
    
-  ARP / neighbor discovery
    
-  Local network vs remote network
    
-  Encapsulation basics
    
-  IP destination vs MAC destination
    
-  `LISTEN`
    
-  Bind address
    
-  `127.0.0.1` vs specific IP vs `0.0.0.0`
    
-  CIDR practice `/8 /16 /24 /25 /26`
    
-  Broadcast / network / usable addresses
    

## Commands

```bash
ip addr
ip route
ip neigh
ping
ss -lntp
```

## Exit test

I can explain:

> My IP → my subnet → local/remote decision → ARP → destination MAC → gateway.

---

# Stage 2 — TCP / UDP / Ports

**Time:** 2–3 h

## Goal

Understand how network traffic reaches a specific application.

## Theory

-  Socket
    
-  Source port
    
-  Destination port
    
-  Ephemeral ports
    
-  TCP connection
    
-  SYN → SYN-ACK → ACK
    
-  TCP states
    
-  TCP vs UDP
    
-  `LISTEN` vs `ESTABLISHED`
    
-  Connection refused
    
-  Connection timeout
    

## Practice

```bash
ss -lntp
ss -tunap
nc
curl
ssh -v
```

Capture one real SSH connection.

---

# Stage 3 — DNS

**Time:** 3–4 h

## Goal

Understand exactly how:

```text
app.example.com
```

becomes an IP address.

## Theory

-  Resolver
    
-  Stub resolver
    
-  Recursive DNS
    
-  Authoritative DNS
    
-  Root servers
    
-  TLD
    
-  A / AAAA
    
-  CNAME
    
-  NS
    
-  MX
    
-  TTL
    
-  DNS caching
    
-  `/etc/hosts`
    
-  `/etc/resolv.conf`
    
-  systemd-resolved
    

## Practice

```bash
dig
dig +trace
resolvectl
getent hosts
```

Use `infrahome.dev` as our real example.

---

# Stage 4 — Routing

**Time:** 3–4 h

## Goal

Be able to answer:

> Where will Linux send this packet, and why?

## Theory

-  Routing table
    
-  Default route
    
-  Next hop
    
-  Longest prefix match
    
-  Static route
    
-  Multiple interfaces
    
-  Metric
    
-  Hop
    
-  TTL
    
-  ICMP
    
-  traceroute
    

## Practice

```bash
ip route
ip route get
traceroute
tracepath
ping
```

Use LAN + Tailscale as the lab.

---

# Stage 5 — NAT & Firewall

**Time:** 3–4 h

## Goal

Understand how private networks communicate with the Internet and how traffic is filtered.

## Theory

-  Private vs public IP
    
-  NAT
    
-  SNAT
    
-  DNAT
    
-  Masquerade
    
-  Port forwarding
    
-  Stateful firewall
    
-  INPUT
    
-  OUTPUT
    
-  FORWARD
    
-  Connection tracking
    

## Practice

```bash
ufw status
nft list ruleset
```

Trace:

```text
T470
 ↓
Beryl
 ↓
NAT
 ↓
Internet
```

---

# Stage 6 — Linux Network Toolkit

**Time:** 3–4 h

## Goal

Stop guessing when networking breaks.

Master:

```bash
ip
ss
ping
curl
dig
nc
traceroute
tcpdump
```

Most important tool:

```bash
tcpdump
```

## Practice incidents

-  DNS broken
    
-  Wrong gateway
    
-  Port closed
    
-  Service bound to localhost
    
-  Firewall blocks traffic
    
-  Service stopped
    
-  Route missing
    

For every incident:

```text
Symptom
↓
Hypothesis
↓
Command
↓
Evidence
↓
Cause
↓
Fix
```

---

# Stage 7 — Docker Networking

**Time:** 3–4 h

## Goal

Understand what Docker actually changes in Linux networking.

## Theory

-  Network namespace
    
-  Docker bridge
    
-  veth pair
    
-  Container IP
    
-  Docker DNS
    
-  Port publishing
    
-  NAT
    
-  `localhost` inside container
    
-  Docker Compose networks
    

Understand:

```bash
docker run -p 8001:8000 myapp
```

not as magic, but as networking.

---

# Stage 8 — Kubernetes / K3s Networking

**Time:** 4–6 h

## Goal

Understand the networking already running in our K3s lab.

## Theory

-  Node IP
    
-  Pod IP
    
-  CNI
    
-  Pod-to-Pod
    
-  Service
    
-  ClusterIP
    
-  Endpoint
    
-  CoreDNS
    
-  NodePort
    
-  Ingress
    
-  kube-proxy / service routing basics
    

Trace:

```text
Client
 ↓
Ingress
 ↓
Service
 ↓
Pod
 ↓
Application
```

---

# Stage 9 — Production Troubleshooting Kata

**Time:** 3–4 h

## Goal

Given:

> Application doesn't work.

Do not guess.

Diagnose systematically.

## Checklist

```text
1. Interface UP?
        ↓
2. Correct IP?
        ↓
3. Correct route?
        ↓
4. Neighbor reachable?
        ↓
5. DNS resolves?
        ↓
6. Host reachable?
        ↓
7. TCP connection possible?
        ↓
8. Port LISTEN?
        ↓
9. Firewall allows?
        ↓
10. Proxy / Service / Container?
        ↓
11. Application healthy?
```

## Final Kata

I deliberately break several parts of the lab.

Find the failures using network evidence.

---

# What We Do NOT Need Yet

Do not disappear into:

- BGP
    
- OSPF
    
- MPLS
    
- VXLAN internals
    
- enterprise Cisco configuration
    
- advanced IPv6
    
- complex VLAN design
    
- SD-WAN
    
- deep Wi-Fi engineering
    

These are future specializations, not our current DevOps foundation.

---

# Definition of Done

Networking foundation is complete when I can look at:

```text
Client
  ↓
DNS
  ↓
IP / Route
  ↓
Firewall
  ↓
TCP :443
  ↓
Reverse Proxy / Ingress
  ↓
Service
  ↓
Container / Pod
  ↓
Application
```

and systematically determine:

**where the traffic stopped, why it stopped, and which tool proves it.**

---

## Current Position

```text
Network Samurai
│
├── Host & LAN       ← 🥷 WE ARE HERE
├── TCP/UDP
├── DNS
├── Routing
├── NAT/Firewall
├── Linux Debugging
├── Docker
├── K3s
└── Troubleshooting
```

**Next kata:** finish Stage 1 with CIDR/subnet practice, then enter TCP/UDP.