# HoloPort Workshop Guide: Running Moss on HolOS + Edge Node

**Workshop Goal:** Deploy and demonstrate Moss (collaborative groupware) running on HoloPort hardware using the new HolOS + Edge Node infrastructure.

**Duration:** 4-5 hours (minimum 4 hours recommended)

**Audience:** Developers, tech enthusiasts, and anyone interested in decentralized hosting infrastructure

**Note on Technology Maturity:** This workshop features recently released software (October-December 2025). While functional, you may encounter rough edges. The guide includes troubleshooting sections and backup options to handle unexpected issues gracefully.

---

## What We're Building

**Moss** is a peer-to-peer collaborative workspace that includes:
- Real-time collaborative drawing (Slate/Excalidraw)
- Shared Markdown documents (Notebooks)
- Encrypted chat (Vines)
- KanBan boards for project management
- Video conferencing (Presence)

**Website:** https://moss.social/

**Edge Node** provides the infrastructure to run Holochain applications as always-on nodes, ensuring data availability even when participants are offline.

**Documentation:**
- Edge Node Usage Guide: https://github.com/Holo-Host/edgenode/blob/main/USAGE.md
- HolOS Documentation: https://github.com/Holo-Host/edgenode/blob/main/holos/README.md

**Key difference from traditional apps:** No central servers, no cloud hosting bills, no vendor lock-in. Data lives only on the devices you control.

---

## Current Software Versions

| Component | Version | Release Date | Notes |
|-----------|---------|--------------|-------|
| Moss | v0.15.0 | Dec 17, 2025 | Alpha software, recent release |
| Holochain | 0.6.0 | Current | Latest stable |
| Edge Node | v0.0.8-alpha31 | Oct 2025 | Active development |
| HolOS | v0.0.7 GA | Dec 2025 | Production-ready ISO |

Given the recent releases (particularly Moss at 9 days old and Edge Node at 2 months), allocate extra time for troubleshooting during the workshop. The software is functional but evolving rapidly.

---

## Hardware Requirements

**Minimum specs:**
- 8GB RAM
- 30GB storage
- Ethernet connection (WiFi not supported out-of-box)
- Any x86_64 hardware (HoloPort, HoloPort+, or generic PC)

**Network requirements:**
- Outbound HTTPS access to `bootstrap.holo.host` (peer discovery)
- Outbound WebSocket access to `wss://signal.holo.host` (WebRTC signaling)
- UDP ports 16384-32768 open for WebRTC (often blocked by institutional firewalls)
- Local network connectivity between demo devices
- Minimum 10 Mbps bandwidth recommended per node

**External dependencies:** The workshop connects to Holo's bootstrap and signal servers for peer discovery and WebRTC signaling. These are test servers with rate limiting. The troubleshooting section includes alternative approaches if these services are unavailable.

---

## Part 1: Installing HolOS on HoloPort (45-90 minutes)

**Official HolOS Documentation:** https://github.com/Holo-Host/edgenode/blob/main/holos/README.md

**Time breakdown:** While HolOS marketing mentions a "60-second install," that refers specifically to the automated installation step itself. The complete setup process typically takes 45-90 minutes:

- ISO download + USB flashing: 10-15 min
- BIOS configuration: 2-5 min
- Actual installation: ~1 min (the automated portion)
- First boot + updates: 5-10 min (can extend to 2-3 hours if extensive updates are queued)
- Network verification: 5-10 min
- Edge Node container check: 5-10 min

### Step 1: Prepare Installation Media
1. Download HolOS ISO: https://github.com/Holo-Host/edgenode/releases
2. Flash to USB drive using:
   - **macOS/Linux:** `dd` command or Balena Etcher
   - **Windows:** Rufus or Balena Etcher

### Step 2: Install HolOS
1. Insert USB into HoloPort
2. Power on and enter BIOS (usually F2, F12, or Del key)
3. Select USB boot device
4. Choose "Install HolOS" from Grub menu
5. **Wait ~60 seconds** for installation to complete
6. Remove USB and reboot
7. Login as `root` (no password required)

### Step 3: Verify Network Connectivity
```bash
# Check IP address
ip addr show

# Test internet connectivity
ping -c 3 holo.host

# Verify Edge Node container is running
docker ps
```

---

## Part 2: Verifying Edge Node Container (15-30 minutes)

**Official Edge Node Usage Guide:** https://github.com/Holo-Host/edgenode/blob/main/USAGE.md

**Platform differences:** HolOS uses `runc` (OCI runtime) with automatic startup via `tini`, rather than the Docker daemon. The commands below are separated by platform—use the HolOS section for HoloPorts and the Docker section for standard Linux machines.

```bash
# Check Edge Node container status
systemctl status edgenode

# View Edge Node logs
journalctl -u edgenode -f

# Verify Holochain conductor is running
ps aux | grep holochain
```

### On Standard Linux (Laptop/Desktop): Using Docker

### On Standard Linux (Laptop/Desktop): Using Docker

```bash
# Pull latest Edge Node image
docker pull ghcr.io/holo-host/edgenode:latest

# Create persistent data directory
mkdir -p ~/holo-data

# Run Edge Node container
docker run --name edgenode -dit \
  -v ~/holo-data:/data \
  --network host \
  ghcr.io/holo-host/edgenode:latest

# Verify container is running
docker ps

# Access container shell
docker exec -it edgenode su - nonroot
```

---

## Part 3: Installing Moss (30-45 minutes)

### Method 1: Direct Installation (Client Devices)

Download Moss from: https://moss.social/

Available for:
- macOS (.dmg)
- Windows (.exe)
- Linux (.AppImage)

### Method 2: Running Moss on Edge Node (Server Mode)

Create hApp configuration file:

```bash
# Inside Edge Node container
cat > ~/moss-config.yaml << 'EOF'
---
self_hosted_happs:
  - app_id: moss
    version: "0.15.0"
    # Note: You'll need to specify the actual .webhapp URL
    # Check https://github.com/lightningrodlabs/moss/releases
EOF
```

Install and start Moss:
```bash
# Load hApp configuration
happ-config load ~/moss-config.yaml

# Verify installation
happ-config list
```

---

## Part 4: Creating a Multi-Node Network (60-120 minutes)

Multi-node synchronization requires several factors to work together smoothly:

**Dependencies:**
- External Holo servers available (bootstrap/signal)
- Network firewall allowing WebRTC (UDP ports 16384-32768)
- Proper NAT traversal (works ~70% of time; remaining ~30% may need TURN relay)
- All nodes online simultaneously

**Expected DHT sync timing:**
- Initial peer discovery: 1-2 minutes
- Full DHT synchronization: 1-2 minutes
- Gossip cycle after sync: every 5 minutes
- Node declaring "full arc": ~2 minutes

If multi-node setup proves difficult, the troubleshooting section offers simulation alternatives that work on a single machine.

For a true P2P demonstration, set up at least 2-3 nodes:

1. **Node 1 (HoloPort):** Always-on Edge Node server
2. **Node 2 (Laptop):** Client running Moss desktop app
3. **Node 3 (Another device):** Another client for collaboration demo

### Network Configuration

All nodes must be able to:
- Reach each other on local network
- Connect to bootstrap.holo.host (port 443)
- Connect to signal.holo.host (WebRTC signaling)

For Edge Node always-on peers, you can configure full DHT serving:
```bash
# In Holochain conductor config
gossip_arc_clamping = "full"
```

**Note:** For a short workshop (4-5 hours), this configuration is unnecessary. The default settings work well for temporary demos. The `gossip_arc_clamping` parameter applies primarily to long-running production nodes with accumulated data.

### Testing Peer Discovery

```bash
# Inside Edge Node container
holochain-runner --version

# Check conductor logs
tail -f ~/.local/share/holochain/conductor/logs/conductor.log
```

---

## Part 5: Demo Flow (45-60 minutes)

The demo assumes successful multi-node connectivity. If you encountered issues during setup, refer to the simulation alternatives in the Troubleshooting section before proceeding.

### 1. Opening Demo (10 minutes)
- Open Moss on two devices simultaneously
- Create a new group/workspace
- Show that both devices see the same group

### 2. Real-Time Collaboration (10 minutes)

**Slate (Collaborative Drawing):**
1. Open Slate tool
2. Both users draw on same canvas simultaneously
3. Demonstrate zero-latency sync
4. Show that closing/reopening preserves state

**Notebooks (Shared Documents):**
1. Create a new Markdown document
2. Edit from multiple devices at once
3. Show conflict-free collaborative editing

### 3. Communication Tools (10 minutes)

**Vines (P2P Chat):**
1. Create a channel
2. Send encrypted messages
3. Show that messages appear in real-time

**KanBan Boards:**
1. Create project board
2. Add tasks and move cards
3. Demonstrate team coordination

**Behavioral note:** During the demo, if a peer disconnects unexpectedly (without proper shutdown), other peers continue attempting connection for approximately 20 minutes. On a small 2-3 node network, this represents 33-50% of participants and is quite noticeable. Always close Moss cleanly when switching between demo scenarios.

### 4. Infrastructure Explanation (10-15 minutes)

Show the HoloPort running Edge Node:
```bash
docker stats edgenode
docker logs edgenode --tail 50
```

Explain:
- This small device serves the entire group's data
- No monthly hosting fees
- No vendor lock-in
- Data lives only where the group chooses
- Add more nodes for redundancy

---

## Troubleshooting Guide

### External Service Dependencies

The workshop relies on several external Holo services for peer discovery and connectivity. These are test servers with rate limiting and no uptime guarantee.

**Services and their roles:**
- `bootstrap.holo.host` - Peer discovery; if unavailable, new peers cannot find each other
- `signal.holo.host` - WebRTC signaling; if unavailable, WebRTC connections fail
- TURN servers (`turn.holo.host`) - Relay for connections that cannot establish direct P2P (~30% of cases)

**Checking service availability:**
```bash
# Test bootstrap server
curl -I https://bootstrap.holo.host

# Test signal server (should show WebSocket upgrade)
curl -I https://signal.holo.host
```

If these services are unavailable, use the simulation alternatives in the "Multi-Node Setup Failing" section below.

### Moss Won't Connect to Peers

**Check 1: Bootstrap server reachable**
```bash
curl -I https://bootstrap.holo.host
```

**Check 2: Signal server reachable**
```bash
# Should show WebSocket protocol upgrade
curl -I https://signal.holo.host
```

**Check 3: Firewall rules**
```bash
# Verify no blocking of outbound HTTPS
iptables -L OUTPUT -v
```

### Edge Node Container Not Starting

**Check Docker status:**
```bash
systemctl status docker
docker logs edgenode
```

**Restart container:**
```bash
docker restart edgenode
```

**Check storage space:**
```bash
df -h
```

### Multi-Node Setup Failing

When network issues prevent real multi-node connectivity, these simulation alternatives allow you to demonstrate the concepts effectively:

**Option 1: hc sandbox (single machine simulation)**
```bash
# Install Holochain development tools
nix-shell https://holochain.love

# Create 3-node sandbox on one machine
hc sandbox gen -a "moss-demo" -n 3 ./moss.webhapp network mdns
hc sandbox run --all
```
The `network mdns` option enables local discovery without requiring external servers.

**Option 2: Multiple Docker containers (standard Linux only)**
```bash
# Run 3 Edge Node containers with separate data volumes
docker run --name node1 -dit -v $(pwd)/data1:/data ghcr.io/holo-host/edgenode
docker run --name node2 -dit -v $(pwd)/data2:/data ghcr.io/holo-host/edgenode
docker run --name node3 -dit -v $(pwd)/data3:/data ghcr.io/holo-host/edgenode

# Each container uses same internal ports but isolated data
```

**Option 3: Single-node demo + conceptual explanation**
Run Moss on a single node and explain multi-node concepts using diagrams and verbal explanation. While less visually impressive, this approach is reliable and guaranteed to work.

### Moss Desktop App Issues

**Clear app data and restart:**
- **macOS:** `~/Library/Application Support/Moss`
- **Linux:** `~/.config/Moss`
- **Windows:** `%APPDATA%\Moss`

**Check Holochain conductor logs:**
```bash
# Inside Moss app data directory
tail -f conductor/logs/conductor.log
```

---

## Backup Demo Options

### If HoloPorts Fail: Test Moss Directly on Laptops

If HoloPort hardware proves problematic, run Moss directly on participant laptops as a fallback demonstration:

**Setup:**
1. Download Moss for each platform from https://moss.social/
   - macOS: .dmg installer
   - Windows: .exe installer
   - Linux: .AppImage package

2. Install on 2-3 participant laptops

3. Connect on the same local network and create a shared workspace

This demonstrates the same peer-to-peer collaboration features without requiring HoloPort hardware. The experience is identical from the user perspective—Moss doesn't care whether it's running on dedicated hardware or a laptop.

### If Hardware Fails Entirely: Docker on Laptop

Run Edge Node directly on a laptop:
```bash
docker run -it --rm \
  -v $(pwd)/demo-data:/data \
  ghcr.io/holo-host/edgenode:latest
```

### Pre-Record Success Case

Before the workshop, record a successful demo showing:
1. Group creation
2. Real-time collaboration in Slate
3. Document editing in Notebooks
4. Chat in Vines

Use this recording if live demo encounters issues, while troubleshooting in background.

---

## Key Talking Points

### Why This Matters

**For users:**
- True data ownership
- No vendor lock-in
- Privacy by design (encrypted P2P)
- Works without internet (local network only)

**For organizations:**
- No monthly SaaS fees
- Compliance-friendly (data never leaves your control)
- Resilient (no single point of failure)
- Customizable (open source)

**For developers:**
- Agent-centric architecture
- Built-in cryptographic integrity
- No database management
- Horizontal scalability

### The Vision

Holochain + Edge Node enables:
1. **Decentralized infrastructure** without blockchain overhead
2. **Collaborative tools** without corporate surveillance
3. **Economic coordination** without financial intermediaries
4. **Community governance** without central authority

---

## Workshop Considerations

### Software Maturity

**Edge Node** (released October 2025, 2 months old): Active development with frequent updates. The project has 44 open GitHub issues as of December 2025, indicating rapid evolution.

**Moss** (v0.15.0, December 17, 2025): Labeled alpha software. Very recent release on Holochain 0.6.0. Expect some rough edges in the user experience.

### External Dependencies

The workshop depends on services outside your control:
- **bootstrap.holo.host** - Test server for peer discovery, rate-limited with no SLA
- **signal.holo.host** - Test server for WebRTC signaling, rate-limited with no SLA
- **TURN servers** - Required relay for approximately 30% of WebRTC connections

The troubleshooting section includes simulation alternatives that work without these services.

### Known Behaviors

1. **Peer offline handling:** When a peer disconnects unexpectedly, other peers attempt reconnection for approximately 20 minutes
2. **Network requirements:** Institutional firewalls often block the required UDP ports (16384-32768)
3. **Initial sync:** New users may experience temporary unresponsiveness during first synchronization
4. **Small network effects:** 2-3 node networks are more sensitive to individual node issues than larger networks

### Planning Recommendations

- Allocate **30-60 minutes** for troubleshooting within your workshop schedule
- Prepare **multiple backup options** (simulation alternatives, pre-recorded demo)
- Test **everything at the actual venue** before the workshop date
- Accept that **live demos may encounter issues** despite thorough preparation

---

## Resources & Support

### Documentation
- **Moss website:** https://moss.social/
- **Edge Node repo:** https://github.com/Holo-Host/edgenode
- **Edge Node usage guide:** https://github.com/Holo-Host/edgenode/blob/main/USAGE.md
- **HolOS documentation:** https://github.com/Holo-Host/edgenode/blob/main/holos/README.md
- **Edge Node setup guide:** https://docs.google.com/document/d/1f3_5Ddff50pFIuzRJAmqGwT9nE873TKQC182LKyJJ4k
- **Holochain docs:** https://developer.holochain.org
- **The Weave (UI framework):** https://dev.theweave.social

### Community Support
- **Edge Node Telegram:** https://t.me/+8JV9ibBHBDpmOTg0
- **Holo Forum:** https://forum.holo.host
- **Live support:** https://calendly.com/rob-lyon-holo/30min
- **Holochain Forum:** https://forum.holochain.org

### Download Links
- **HolOS ISO:** https://github.com/Holo-Host/edgenode/releases
- **Moss releases:** https://github.com/lightningrodlabs/moss/releases

---

## Pre-Workshop Checklist

**Two weeks before:**
- [ ] Download all software (HolOS ISO, Moss installers, Acorn backup)
- [ ] Order or prepare sufficient USB drives (need 2-3)
- [ ] Verify HoloPorts boot and hardware is functional
- [ ] Test workshop venue network (see network verification below)

**One week before:**
- [ ] Flash HolOS to USB sticks (prepare 2-3)
- [ ] Install HolOS on ALL demo HoloPorts (do NOT wait for workshop day)
- [ ] Test Moss installation on at least 2 client devices
- [ ] Verify multi-node sync works with your HoloPorts
- [ ] Join Edge Node Telegram for support access

**Network verification (CRITICAL - do this at actual venue):**
- [ ] Test connectivity to bootstrap.holo.host from venue WiFi/ethernet
- [ ] Test WebRTC connection between 2 devices on venue network
- [ ] Verify UDP ports not blocked (use WebRTC test sites)
- [ ] Measure bandwidth (minimum 10 Mbps per node)
- [ ] Test with venue firewall active (institutional networks often restrictive)

**Two days before:**
- [ ] Create test group in Moss and verify P2P sync still works
- [ ] Record backup demo video of successful multi-node operation
- [ ] Download Moss installers for all platforms (macOS, Windows, Linux) as backup
- [ ] Prepare laptop with Docker + hc sandbox as fallback
- [ ] Print QR codes for download links
- [ ] Charge all devices

**Day of workshop:**
- [ ] Arrive 1 hour early to test network connectivity
- [ ] Verify all HoloPorts boot correctly
- [ ] Test peer discovery between devices
- [ ] Have backup demo video ready and tested
- [ ] Have laptop with Docker containers ready
- [ ] Verify bootstrap/signal servers are accessible

---

## Post-Workshop: Next Steps

### For Participants

**Continue exploring:**
- Set up your own Edge Node at home
- Try other apps in the Holochain ecosystem
- Join community forums and contribute

**Get involved:**
- Report bugs to Moss/Edge Node GitHub repos
- Participate in beta testing
- Contribute to documentation

### For Organizers

**Gather feedback:**
- What worked well?
- What technical issues came up?
- What features generated most interest?

**Share learnings:**
- Post workshop report to Holo Forum
- Share technical issues with Edge Node team
- Document any workarounds discovered

**Plan follow-ups:**
- Monthly meetups for ongoing users
- Advanced workshops (developing hApps)
- Production deployment planning

---

## Technical Architecture Notes

### How Edge Node Works

```
┌─────────────────┐
│  Moss Desktop   │  (Client device - laptop, phone)
│     App         │
└────────┬────────┘
         │
         │ P2P Gossip Protocol
         │
    ┌────┴──────────────────┐
    │                       │
┌───▼─────────┐     ┌──────▼──────┐
│  Edge Node  │     │  Edge Node  │  (HoloPorts)
│  Container  │────▶│  Container  │
│             │     │             │
│ Holochain   │     │ Holochain   │
│ Conductor   │     │ Conductor   │
└─────────────┘     └─────────────┘
     │                     │
     │                     │
     └─────────┬───────────┘
               │
          ┌────▼────┐
          │   DHT   │  (Distributed Hash Table)
          │  (P2P   │
          │ Network)│
          └─────────┘
```

### Key Concepts

**DHT (Distributed Hash Table):**
- Peer-to-peer data storage
- No central database
- Cryptographic validation of all data
- Gossip protocol for sync

**Always-On Nodes:**
- Ensure data availability 24/7
- Serve data to offline/online peers
- Can run on low-power hardware
- Multiple nodes = redundancy

**Agent-Centric:**
- Each user has their own source chain
- No global consensus required
- Scales horizontally
- Fast transaction validation

---

## License & Attribution

This workshop guide is provided as-is for educational purposes.

**Software mentioned:**
- Moss: Open source, developed by Lightningrod Labs
- Holochain: Open source, Apache 2.0 license
- Edge Node: Open source, developed by Holo
- HolOS: Open source, developed by Holo

**Contributing:**
Feel free to adapt, remix, and improve this guide. Share your improvements with the community!

---

*Last updated: December 23, 2025*
*Workshop prepared for Sensorica Laboratory, Montreal*
