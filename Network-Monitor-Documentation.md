# Network Monitor Documentation (coming soon, not in the latest release)

In DistroAV NDI Settings, clicking on Network Monitor will bring up a dialog with tabs for Adapters, Receivers, Senders and Config. Each tab shows real time measurements of Adapters, Receivers (NDI Sources) and Senders (Output). This information can be used to troubleshoot connectivity, network, DistroAV and OBS performance. 

# Adapter Table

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
| **Multi** | Whether the adapter supports multicast traffic (a static NIC capability flag, not a live test). | NDI discovery relies on multicast (mDNS). If **No**, this adapter can send/receive NDI streams directly but can't be used for automatic discovery. |
| **Join** | Whether this specific adapter could actually join the `224.0.0.251` mDNS multicast group in the most recent check — a live test (`IP_ADD_MEMBERSHIP`), not just the static Multi capability. Shows **n/a** when the adapter is Down or doesn't support multicast (never attempted). | If **No** here despite Multi showing Yes, something is preventing the join at the OS/driver level (e.g. IGMP disabled system-wide, an upstream switch with IGMP snooping but no querier). |
| **Rtrip** | Whether a real UDP packet sent through this adapter to the mDNS group actually came back via multicast loopback — a materially stronger check than Join. Shows **n/a** if Join itself didn't succeed (round-trip is only attempted after a successful join). | **Join = Yes but Rtrip = No** is the fingerprint of something *below* the socket API silently eating multicast traffic on this adapter — most notably a VPN client's "block LAN traffic" driver filter. Every local check looks fine, but no real multicast is getting through. |
| **Virt** | Heuristic flag for "looks virtual" — true for loopback/tunnel interface types, or when the description contains terms like *virtual, vmware, hyper-v, vpn, tap-windows, tailscale, wireguard, teredo, vethernet, npcap, parsec*. | Virtual adapters (VPNs, hypervisor vswitches, etc.) are excluded from NDI candidacy even if they're up and support multicast, because they typically aren't the path you actually want NDI traffic to take. If your real NIC is being mis-flagged as virtual, check its description text. |
| **Cat** | This adapter's own Windows network category (**Public**, **Private**, **Domain**, or **Unknown**) — the same per-interface value PowerShell's `Get-NetConnectionProfile` reports. | This is why the firewall columns below are tracked *per adapter*: a machine can have one NIC on Private and another on Public at the same time, and Windows Firewall rules are scoped by profile, not by adapter — the profile actually assigned to *this* adapter is what determines whether traffic on it is let through. **Unknown** means non-Windows, or no matching network-category entry was found. |
| **FW** | Whether the Windows Firewall master on/off switch is enabled for *this adapter's own* network category. Shows **N/A** when Cat is Unknown. | If **No**, Windows Firewall isn't filtering this profile at all — everything passes regardless of rules, which also means the mDNS/Ports/F&P Sharing columns below report **N/A** rather than a possibly-misleading Allowed/Blocked. |
| **mDNS** | Whether Windows Firewall lets UDP port 5353 (mDNS discovery) through for this adapter's profile — **Allowed**, **Blocked**, or **N/A**. Only counts rules explicitly scoped to this process's own executable (a rule open to "All Programs" doesn't count), and requires **both** inbound and outbound to be open — a one-directional hole reports Blocked. **N/A** when FW is off for this profile, or Cat is Unknown. | If mDNS shows Blocked while the source is still visible from another machine, discovery is likely working through some other path (e.g. a broader rule on the *other* machine) rather than this one — don't assume Blocked here always means "invisible." |
| **Ports** | Same Allowed/Blocked/N/A model as mDNS, but for NDI's own TCP ports (the optional Discovery Server on 5959, and the stream range 5960–6000). | This is usually the one that actually matters for whether video/audio *plays*, as opposed to just being discoverable — mDNS can succeed (source selectable) while Ports stays Blocked (picture stays black). |
| **F&P Sharing** | Whether Windows' built-in "File and Printer Sharing" rule group (which also bundles the ICMPv4 Echo Request rule) is letting inbound traffic through for this adapter's profile — **Allowed**, **Blocked**, or **N/A**. Unlike mDNS/Ports, this is **not** scoped to this process's executable (the built-in rules have no program restriction at all), and only the inbound direction is checked (the rule group has no outbound rules). | Used to be a single machine-wide flag driven by `INetFwPolicy2::get_CurrentProfileTypes()`, which OR's together every currently-active profile on the machine — that made it possible for a rule still enabled on a *different*, unrelated adapter's profile (e.g. a Private-classified virtual switch from Hyper-V/WSL/Docker) to keep this reporting "on" even after you disabled File & Printer Sharing for the profile your real adapter is actually using. It's per-adapter now specifically to fix that. |
| **Type** | The Windows interface type code plus a friendly name (Ethernet, Wi-Fi, Loopback, PPP, Tunnel, FireWire, Other). | Confirms you're looking at the interface type you expect (e.g. wired Ethernet vs. Wi-Fi) — relevant since Wi-Fi is generally less reliable for NDI's bandwidth and multicast needs. |
| **In** | Current measured inbound throughput on this adapter (bits/sec, auto-scaled to Kbps/Mbps/Gbps). | Compare against the adapter's Rx Speed capacity — if In is close to Rx Speed, the adapter is saturated and that will hurt NDI performance. |
| **Out** | Current measured outbound throughput on this adapter. | Same idea as In — compare against Tx Speed. If you're sending multiple NDI streams and Out is near Tx Speed, you're bandwidth-limited. |
| **Rx Speed** | The adapter's negotiated/reported receive link capacity (not actual usage) — e.g. a 1 Gbps NIC reports 1 Gbps here regardless of current traffic. | A lower-than-expected value (e.g. a "Gigabit" port negotiating at 100 Mbps) points to a cabling, switch, or driver problem worth fixing before troubleshooting NDI itself. |
| **Tx Speed** | The adapter's negotiated/reported transmit link capacity. | Same as Rx Speed — this is capacity, not current load. |

## Diagnostic flags (below the table)

These are one-shot checks against the machine's mDNS socket state — not tied to any single adapter, since a UDP socket bound to `0.0.0.0:5353` covers every interface at once:

- **mDNS bind OK** — the app was able to open a UDP socket on port 5353 (used for mDNS-based NDI discovery). If this fails and the port isn't already in use by something else, discovery may not work.
- **mDNS port not in use** — the reverse check: whether something else already owns port 5353 in a way that conflicts with our own bind (e.g. an app that grabbed it exclusively). Most legitimate mDNS responders (Bonjour, NDI's own runtime) share the port cooperatively and won't trip this.
- **Avahi** *(Linux only)* — whether the `avahi-daemon` mDNS responder is running. Linux doesn't bundle an mDNS responder the way Windows/macOS do, so if this shows Not Running, discovery can fail even when every other check looks fine. Shows N/A on Windows/macOS.

Everything that used to live here as a machine-wide "Firewall" section — Private/Public profile, File & printer sharing, ICMP echo, and the one-shot multicast join check — has moved into the table itself as the **Cat**, **FW**, **mDNS**, **Ports**, **F&P Sharing**, **Join**, and **Rtrip** columns above, so each adapter shows its own answer instead of one machine-wide answer that could be wrong for the adapter you actually care about.

If sources or outputs aren't showing up on the network at all, start here (Up / Multi / Virt / Cat / FW / mDNS / Ports / F&P Sharing on the row for the adapter you expect to be carrying NDI traffic) before digging into the per-stream Sender/Receiver tables — a lot of "NDI isn't working" issues are actually adapter- or discovery-level problems, and on a machine with more than one active network profile, the answer genuinely differs per adapter.

# Receiver Table

The Receivers tab lists every NDI source this OBS instance is currently receiving. Use it to figure out why an incoming NDI **source** looks choppy, delayed, out of sync, or is dropping frames.

Click a column header to sort, drag headers to reorder, and right-click the header row to show/hide columns.

## Columns

| Column | What it shows | What to watch for |
|---|---|---|
| **OBS Source Name** | The name of the OBS source instance receiving this feed. | Identifies which source in your scene collection this row corresponds to. |
| **NDI Name** | The name of the remote NDI sender being received. | Confirms you're receiving from the machine/source you expect. |
| **Dropped** | Count of video frames dropped, as reported directly by the NDI SDK's own performance counters. | A non-zero and growing count means frames are being lost between the sender and this receiver — this is the clearest single "something is wrong" indicator on this table. |
| **Queued** | Number of video frames currently sitting in the NDI receive queue, waiting to be processed. | A queue that stays non-empty or keeps growing means OBS isn't draining incoming frames fast enough — a local processing bottleneck, not a network one. |
| **Format** | Resolution, pixel format, and frame rate of the incoming video. | An unexpectedly low resolution/frame rate here usually means the *sender* is producing less than you think, not a receive-side problem. |
| **FPS** | Actual measured frames received per second, based on wall-clock (real elapsed) time. | The number to trust for "is this source actually arriving at full rate." |
| **TS FPS** | Frames per second computed from the sender's NDI timestamps rather than real elapsed time. | Should closely track **FPS**. A persistent mismatch points to a timing/clock difference between sender and receiver rather than genuine frame loss. |
| **FPS Deficit %** | How far below the source's target frame rate the measured FPS is falling, as a percentage. | Rising values mean frames are genuinely being lost or arriving late over the network/pipeline — check **Dropped** and **Queued** alongside this. |
| **SPS Deficit %** | Same idea as FPS Deficit %, but for the audio sample rate. | Non-zero and growing indicates audio isn't keeping pace, which often shows up as audio glitches or drift even when video looks fine. |
| **Jitter Ratio** | The worst single frame-to-frame gap seen recently, divided by the average frame-to-frame gap. Near **1.0** means smooth, even delivery. | High values mean frames are arriving in an uneven, bursty pattern — this can cause visible stutter even when the *average* FPS looks fine. |
| **Capture %** | Percentage of the per-frame time budget spent inside the NDI receive-capture call itself. | High values suggest the network/NDI read path is the bottleneck — worth checking bandwidth and the Adapters tab for the interface this stream is arriving on. |
| **Process %** | Percentage of the per-frame time budget spent in OBS-side processing of each received frame. | High values suggest local CPU load or downstream processing is the bottleneck, not the network. |
| **Drift ms/hr** | Estimated audio/video sync drift rate, in milliseconds of drift accumulated per hour, computed via a running linear regression comparing audio and video timestamps against wall-clock arrival time. | Values near 0 mean audio and video are staying in sync over time. A large or steadily growing value (either direction) means audio and video will progressively drift apart the longer the stream runs — usually caused by a clock-rate mismatch between sender and receiver rather than a one-off glitch. |

## Reading it together

- **Dropped rising + Capture % high** → the network path or the sender itself can't deliver frames fast enough; check adapter throughput/link speed on the Adapters tab.
- **Queued growing + Process % high** → OBS isn't draining frames fast enough locally; look at overall system load or what else this source feeds into (filters, scaling, etc.).
- **FPS/TS FPS mismatch with Drift ms/hr non-trivial** → a clock/timestamp discrepancy between sender and receiver, separate from raw network performance.
- **Everything nominal except Drift ms/hr** → sync will degrade over long sessions even though moment-to-moment playback looks fine; worth keeping an eye on for long-running streams/recordings.

# Sender Table

The Senders tab lists every NDI output this OBS instance is currently sending. Use it to figure out why an NDI **output** is dropping frames, running behind, or not being found by receivers.

Click a column header to sort, drag headers to reorder, and right-click the header row to show/hide columns.

## Columns

| Column | What it shows | What to watch for |
|---|---|---|
| **NDI name** | The name this source is being advertised as on the network. | Confirms receivers are looking for the right name. |
| **Format** | The resolution, pixel format (FourCC), and frame rate currently being sent. | Unexpectedly low resolution/frame rate here (vs. your OBS canvas/output settings) points to an upstream OBS configuration issue rather than a network problem. |
| **Recvrs** | Number of receivers currently connected to this sender, as reported directly by the NDI SDK. | If this is **0** but you expect a receiver connected, the problem is on the connection/discovery side, not frame delivery. |
| **Disc?** | Whether this source currently appears in the local NDI discovery (mDNS) list. | If **No**, receivers that rely on automatic discovery won't be able to find and connect to this source even though it's actively sending — check the Adapters tab's mDNS/firewall diagnostics. |
| **FPS** | Actual measured frames sent per second, based on wall-clock (real elapsed) time. | This is the number to trust for "is it actually hitting target frame rate." |
| **TS FPS** | Frames per second computed from the NDI timestamps attached to each frame, rather than real elapsed time. | Should closely match **FPS**. A persistent gap between FPS and TS FPS suggests a timestamping/clock issue rather than genuinely slow frame delivery. |
| **FPS Deficit %** | How far below the target frame rate (from the video's frame rate numerator/denominator) the measured FPS is falling, as a percentage. | Should sit near 0%. Rising values mean OBS isn't producing/sending frames fast enough to hit the configured rate — look at Send Block % and Processing % below to see why. |
| **SPS Deficit %** | Same idea as FPS Deficit %, but for the audio sample rate. | Non-zero and growing points to audio pipeline problems (often alongside video issues, but not always). |
| **Jitter Ratio** | The worst single frame-to-frame gap seen recently, divided by the average frame-to-frame gap. A value near **1.0** means very even, consistent frame pacing. | High values (well above 1) mean frames are being sent in a stuttery, uneven pattern even if the *average* FPS looks acceptable — this shows up as visible judder on the receiving end. |
| **Send Block %** | Percentage of the available per-frame time budget (1 ÷ target FPS) spent blocked inside the NDI SDK's send call. | High values mean the bottleneck is *downstream* — the NDI SDK/network/receiver can't accept frames fast enough, so OBS is stalling waiting to hand off each frame. This points to network bandwidth, a slow receiver, or too many simultaneous NDI outputs, not an OBS/CPU problem. |
| **Processing %** | Percentage of the per-frame time budget spent on OBS-side frame preparation (e.g. color conversion) before the frame is handed to the NDI SDK. | High values mean the bottleneck is *local* — CPU load, conversion overhead, or scene complexity is eating your frame budget before the frame even reaches the network stack. |
| **Recvr Changes** | Running count of how many times the connected-receiver count has changed since this source started sending. | Frequent changes indicate a receiver repeatedly connecting/disconnecting (flapping) — often a sign of network instability or a receiver that's struggling to keep up. |
| **Disc Changes** | Running count of how many times the Discoverable status has flipped on/off. | Frequent flapping here points to intermittent mDNS/multicast problems (see the Adapters tab) rather than anything wrong with the video/audio pipeline itself. |

## Reading it together

- **Send Block % high, Processing % low** → the network or the receiving end is the bottleneck, not this machine's CPU.
- **Processing % high, Send Block % low** → this machine can't prepare frames fast enough; look at scene/source complexity or overall system load.
- **FPS Deficit % rising with Jitter Ratio also high** → frames are both late on average and unevenly spaced — usually a resource contention issue (CPU, GPU, or network) rather than a single clean bottleneck.
- **Recvrs correct but Disc? is No and flapping** → the stream itself is healthy; the problem is discovery (mDNS/firewall), not delivery.

Documentation written by Claude. Verified by humans.


