# Hardened Home Network Blueprint: Practical Segmentation & Privacy

A practical, prosumer home network design focused on **trust isolation**, **predictable DNS enforcement**, **policy-based VPN routing**, and **operational resilience**—without turning everyday browsing, banking, or local media streaming into a maintenance headache.

---

## Core Design Principles

1. **Isolate by Trust, Not Just Convenience:** Keep personal computers, work/guest devices, and untrusted IoT/smart-TV gear on separate VLANs so a single compromised device cannot freely scan or pivot across your network.
2. **Enforce DNS Without Breaking the Web:** Centralize local DNS filtering while avoiding over-broad port-443 IP blocks that break CDNs and legitimate services.
3. **Use Policy Routing Instead of Bludgeons:** Route specific traffic or devices through WireGuard rather than forcing every session on a VLAN through a tunnel that triggers CAPTCHAs, banking blocks, or latency spikes.
4. **Plan for Outages and Hairpinning:** Account for inter-VLAN traffic volume, tunnel dropouts, and emergency router access before locking down rules.

---

## Logical & Physical Topology

Place wireless access points and mesh nodes in **Access Point (AP) / Bridge mode** behind the core router so your router handles routing, DHCP, and VLAN enforcement cleanly without Double NAT.

```text
                        [ PUBLIC INTERNET ]
                                 │
                        (WireGuard Tunnel)
                                 │
                       ┌─────────┴─────────┐
                       │ VPN / VPS Endpoint│
                       └─────────┬─────────┘
                                 │
                        [   ISP Modem     ] (Bridge Mode)
                                 │
                            (WAN Port)
               ┌─────────────────┴─────────────────┐
               │        OPEN-SOURCE ROUTER         │
               │        (OPNsense / OpenWrt)       │
               │  • Firewall & RFC1918 Isolation   │
               │  • Policy-Based WireGuard Routing │
               │  • Primary DNS Sinkhole           │
               └─────────────────┬─────────────────┘
                                 │
                     (2.5GbE 802.1Q VLAN Trunk)
                                 │
               ┌─────────────────┴─────────────────┐
               │       MANAGED SWITCH & APs        │
               │         (AP / Bridge Mode)        │
               └───┬─────────────┬─────────────┬───┘
                   │             │             │
             [ VLAN 10 ]   [ VLAN 20 ]   [ VLAN 30 ]
              Trusted      Work/Guest     IoT/Media
```

---

## Network Segments & Routing Policy

| VLAN | Typical Devices | Inter-VLAN Access | Outbound Path | DNS & Protocol Notes |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 10: Trusted** | Personal PCs, phones, NAS | Can initiate allowed sessions to VLAN 30 (e.g., casting/media); no unsolicited inbound from VLAN 30 | **Policy-based WireGuard** (or selective tunnel) + direct WAN for latency/banking-sensitive flows | Local DNS sinkhole; consistent MAC/DHCP leases |
| **VLAN 20: Work / Guest** | Work laptops, visitors | **Isolated** from VLAN 10 and VLAN 30; client isolation on guest Wi-Fi | **Direct WAN** (avoids VPN-in-VPN or corporate conflicts) | Local DNS sinkhole; restricted router UI access |
| **VLAN 30: IoT & Media** | Smart TVs, cameras, plugs, consoles | **Isolated** from VLAN 10 and VLAN 20 (except narrow, explicit media/control ports if needed) | **Direct WAN** (or dedicated tunnel if desired) | Port 53 redirect to local DNS; block port 853 (DoT) |

---

## Firewall Rule Order (Per VLAN Interface)

Evaluate rules **top to bottom**; the first matching rule wins.

1. **Block Router Management Access (VLAN 20 & 30):** `BLOCK` destination `Router / Firewall` on management and SSH/web ports (`22`, `80`, `443`, or custom UI port) so untrusted segments cannot reach the control plane.
2. **Allow Local DNS:** `ALLOW` destination `Local DNS Resolver IP` on port `53` (`UDP/TCP`).
3. **Redirect Rogue Port-53 DNS:** `NAT / REDIRECT` outbound port `53` traffic not already targeting your local DNS resolver back to `Local DNS Resolver IP:53`.
4. **Block DoT & Known Bypass Ports:** `BLOCK` outbound port `853` (`TCP/UDP`) to stop standard DNS-over-TLS bypasses. *(Keep port `443` HTTPS open rather than maintaining fragile DoH IP blocklists that break CDNs.)*
5. **Drop Inter-VLAN Lateral Traffic:** `BLOCK` destination `RFC1918 Private Ranges` (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) so segments cannot cross-talk by default.
6. **Route Outbound Traffic:**
   - Apply **policy-based routing** rules for traffic designated for the **WireGuard interface** (with a fail-closed rule preventing tagged tunnel traffic from leaking to `WAN` if the tunnel drops).
   - Allow remaining authorized outbound traffic to `WAN` per segment policy.

---

## Client, DNS, and IPv6 Choices

- **Consistent Local Addressing on Trusted Gear:** Keep stable MAC addresses and DHCP reservations on home desktops, servers, and routers so firewall rules and local services stay predictable; save MAC randomization for untrusted/public networks.
- **Browser Alignment:** Pair the network setup with a standard, low-fingerprint browser setup rather than stacking dozens of conflicting extensions or extreme fingerprinting flags.
- **DNS Resolution:** Run a local sinkhole (such as AdGuard Home or Pi-hole) paired with an upstream resolver (such as Unbound in forwarding or recursive mode, depending on whether you want upstream encryption or direct root queries). Consider a secondary DNS instance for redundancy.
- **IPv6 Handling:** Either configure IPv6 consistently across WAN, LAN, and firewall rules (including IPv6 equivalents of your block/allow policies), or disable IPv6 cleanly on WAN/interfaces and drop `IPv6` traffic at the firewall so dual-stack clients do not bypass IPv4 rules.

---

## Bottlenecks & Practical Mitigations

- **Inter-VLAN Media / NAS Hairpinning:** Large transfers between VLAN 10 and VLAN 30 pass through the router if routed at Layer 3. Use a **2.5GbE trunk** (or multi-gig link) and, where needed, place media/NAS services thoughtfully with tight host/firewall rules so local streams stay fast.
- **VPN Throughput & CPU Limits:** WireGuard and firewall inspection scale with CPU performance and clean NIC drivers. Use capable router hardware (such as a low-power x86 mini-PC with Intel NICs for higher throughput, or capable open-source router hardware matched to your line speed).
- **Kill-Switch & Single-Point-of-Failure Risk:** A hard kill switch protects against IP leaks during tunnel drops, but can cut off internet access if a VPN endpoint blips. Keep an **out-of-band management path** (such as a dedicated admin port or direct console/LAN fallback) so a bad firewall rule never locks you out completely.