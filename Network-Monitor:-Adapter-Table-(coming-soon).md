# Network Monitor: Adapter Table

The Adapters tab lists every network interface on the machine (from Windows `GetAdaptersAddresses`) and tells you which ones are actually usable for NDI. Rows highlighted in **blue** are flagged as NDI candidates — if the adapter you expect NDI to use isn't highlighted, that's usually your first clue.

Click a column header to sort, drag headers to reorder, and right-click the header row to show/hide columns.

## Columns

| Column | What it shows | What to watch for |
|---|---|---|
| **NDI** | Yes/No — whether this adapter is treated as a viable NDI interface. True only when the adapter is *Up*, does **not** *look virtual*, *supports multicast*, and has an IPv4 address. | If your main NIC shows **No**, one of those four conditions is failing — check the Up, Multi, and Virt columns for that row to see which. |
| **Friendly Name** | The short Windows name for the adapter (e.g. "Ethernet", "Wi-Fi 2"). | Use this to match against what's shown in Windows network settings. |
| **Description** | The full driver/hardware description string. | Useful for telling apart multiple similarly-named adapters, or spotting virtual adapters by name (VPN clients, VMware, Hyper-V, etc.). |
| **IPv4 Address** | The adapter's current IPv4 address. | Empty means no address is bound — that adapter can't carry NDI traffic. |
| **Subnet Mask** | The adapter's subnet mask. | NDI sources/receivers must be on the same subnet (or routed) to discover each other without a manual connection. |
| **Up** | Whether the adapter currently reports link-up (cable connected / Wi-Fi associated). | If **No**, nothing will flow over this adapter regardless of other settings. |
| **Multi** | Whether the adapter supports multicast traffic. | NDI discovery relies on multicast (mDNS). If **No**, this adapter can send/receive NDI streams directly but can't be used for automatic discovery. |
| **Virt** | Heuristic flag for "looks virtual" — true for loopback/tunnel interface types, or when the description contains terms like *virtual, vmware, hyper-v, vpn, tap-windows, tailscale, wireguard, teredo, vethernet, npcap, parsec*. | Virtual adapters (VPNs, hypervisor vswitches, etc.) are excluded from NDI candidacy even if they're up and support multicast, because they typically aren't the path you actually want NDI traffic to take. If your real NIC is being mis-flagged as virtual, check its description text. |
| **Type** | The Windows interface type code plus a friendly name (Ethernet, Wi-Fi, Loopback, PPP, Tunnel, FireWire, Other). | Confirms you're looking at the interface type you expect (e.g. wired Ethernet vs. Wi-Fi) — relevant since Wi-Fi is generally less reliable for NDI's bandwidth and multicast needs. |
| **In** | Current measured inbound throughput on this adapter (bits/sec, auto-scaled to Kbps/Mbps/Gbps). | Compare against the adapter's Rx Speed capacity — if In is close to Rx Speed, the adapter is saturated and that will hurt NDI performance. |
| **Out** | Current measured outbound throughput on this adapter. | Same idea as In — compare against Tx Speed. If you're sending multiple NDI streams and Out is near Tx Speed, you're bandwidth-limited. |
| **Rx Speed** | The adapter's negotiated/reported receive link capacity (not actual usage) — e.g. a 1 Gbps NIC reports 1 Gbps here regardless of current traffic. | A lower-than-expected value (e.g. a "Gigabit" port negotiating at 100 Mbps) points to a cabling, switch, or driver problem worth fixing before troubleshooting NDI itself. |
| **Tx Speed** | The adapter's negotiated/reported transmit link capacity. | Same as Rx Speed — this is capacity, not current load. |

## Diagnostic flags (below the table)

These are one-shot checks run against the machine's current network/firewall state, not per-adapter:

**mDNS / multicast discovery**
- **mDNS bind OK** — the app was able to open a UDP socket on port 5353 (used for mDNS-based NDI discovery). If this fails and the port isn't already in use by something else, discovery may not work.
- **mDNS port not in use** — the reverse check: whether something else already owns port 5353 (e.g. Bonjour, NDI Access Manager). This is normal and expected on most NDI-enabled machines.
- **Multicast join OK** — whether the app could successfully join the mDNS multicast group (`224.0.0.251`) on at least one non-virtual, up, multicast-capable adapter. If this fails, NDI auto-discovery is likely broken even if unicast NDI connections still work.

**Firewall**
- **Private profile** — whether the active Windows network profile is Private (vs. Public). NDI discovery traffic is commonly blocked under a Public profile.
- **File & printer sharing** — whether the inbound "File and Printer Sharing" firewall rule group is enabled. NDI's discovery mechanism piggybacks on rules in this group; if disabled, other machines may not be able to discover you.
- **ICMP echo allowed** — whether inbound ICMP Echo (ping) is allowed through the firewall. Useful as a general reachability signal between machines, and some NDI tooling/diagnostics rely on it.

If sources or outputs aren't showing up on the network at all, start here (Up / Multi / Virt / mDNS / Firewall) before digging into the per-stream Sender/Receiver tables — a lot of "NDI isn't working" issues are actually adapter- or discovery-level problems.
