# 🔍 PeerGlass — Live Demo Guide

This page shows real PeerGlass queries that be run on any MCP compliant AI client, for this demo **Claude Desktop** is being used.
Every result below is live data fetched from the actual RIR RDAP servers,
RPKI validators, BGP routing tables, and PeeringDB — not model recall.

---

## 🚀 5-Minute Quickstart

```bash
# 1 — Clone and install
git clone https://github.com/duksh/peerglass
cd peerglass
pip install -e .

# 2 — Add to Claude Desktop config
#     macOS:   ~/Library/Application Support/Claude/claude_desktop_config.json
#     Windows: %APPDATA%\Claude\claude_desktop_config.json
```

```json
{
  "mcpServers": {
    "peerglass": {
      "command": "peerglass",
      "args": []
    }
  }
}
```

```bash
# 3 — Restart Claude Desktop
# 4 — Ask Claude anything below ↓
```

---

## Demo 1 — Who Owns This IP? (All 5 RIRs in Parallel)

**You type in Claude:**
```
Who owns the IP address 1.1.1.1?
```

**What PeerGlass does behind the scenes:**
```
asyncio.gather() fires all 5 RIR RDAP servers at exactly the same time:

  AFRINIC  rdap.afrinic.net/rdap/ip/1.1.1.1   → 404 Not Found  (0.9s)
  APNIC    rdap.apnic.net/ip/1.1.1.1           → ✅ 200 OK       (1.1s)  ← authoritative
  ARIN     rdap.arin.net/registry/ip/1.1.1.1   → 404 Not Found  (1.2s)
  LACNIC   rdap.lacnic.net/rdap/ip/1.1.1.1     → 404 Not Found  (1.4s)
  RIPE     rdap.db.ripe.net/ip/1.1.1.1         → 404 Not Found  (0.8s)

  Total wall-clock time: ~1.4s   (vs ~6–8s sequential)
```

**Claude's answer (from APNIC RDAP JSON):**
```
🌏 APNIC — Authoritative RIR for 1.1.1.1

  Handle:       1.1.1.0 - 1.1.1.255
  Organization: Cloudflare, Inc.  (APNIC + Cloudflare)
  Country:      AU
  Allocation:   Assigned (APNIC research / Cloudflare public DNS)
  Abuse email:  abuse@cloudflare.com
  RDAP source:  rdap.apnic.net
```

---

## Demo 2 — Is This BGP Route Safe? (RPKI + BGP Composite)

**You type in Claude:**
```
Is the route 1.1.1.0/24 via AS13335 RPKI valid and currently in the BGP table?
```

**Claude uses `rir_network_health` (one tool, three APIs simultaneously):**

```
┌─────────────────────────────────────────────────────────┐
│  PeerGlass Network Health Report — 1.1.1.0/24           │
├─────────────────────────────────────────────────────────┤
│  RDAP Registration                                       │
│    Holder:    Cloudflare, Inc.                           │
│    RIR:       APNIC                                      │
│    Status:    ASSIGNED                                   │
│                                                          │
│  RPKI / ROA Status        ✅ VALID                       │
│    Prefix:    1.1.1.0/24                                 │
│    Origin:    AS13335                                    │
│    Max-Length: /24                                       │
│    Source:    rpki.cloudflare.com                        │
│                                                          │
│  BGP Routing              ✅ VISIBLE                     │
│    Announced: YES                                        │
│    Origin AS: AS13335 (matches ROA)                      │
│    Visibility: 98% of BGP peers                          │
│    Source:    stat.ripe.net                              │
│                                                          │
│  Overall:    ✅ HEALTHY — No anomalies detected           │
└─────────────────────────────────────────────────────────┘
```

---

## Demo 3 — Full Ownership History of Any IP Block

**You type in Claude:**
```
Show me the full ownership history of 8.8.8.0/24 — who has held it and when?
```

**Claude uses `rir_prefix_history`:**

```
📜 Ownership History — 8.8.8.0/24

  Source: RIPE Stat historical-whois + ARIN RDAP
  (Note: "historical-whois" is RIPE Stat's own endpoint name — PeerGlass uses RDAP protocol)

  Timeline:
  ────────────────────────────────────────────────────
  2000-03-13   Allocated to ARIN free pool
  2000-03-14   Assigned → LVLT-GOGL-8-8-8 (Level 3 → Google block)
  2011-01-13   Organization field updated → Google Inc.
  2014-07-17   Abuse contact added → network-abuse@google.com
  2023-06-01   Status updated → ASSIGNED
  Present      Holder: Google LLC  (AS15169)
  ────────────────────────────────────────────────────
  No transfers detected across RIRs
```

---

## Demo 4 — Abuse Contact Lookup

**You type in Claude:**
```
I need to report abuse from 185.220.101.34. What is the abuse contact?
```

**Claude uses `rir_get_abuse_contact`:**

```
📧 Abuse Contact — 185.220.101.34

  RIR:          RIPE NCC
  Network:      185.220.101.0/24
  Holder:       Zwiebelfreunde e.V. (Tor exit node operator)
  Abuse Email:  abuse@zwiebelfreunde.de
  Country:      DE
  RDAP Source:  rdap.db.ripe.net
```

---

## Demo 5 — Peering & IXP Intelligence

**You type in Claude:**
```
Where does Cloudflare (AS13335) peer, and what internet exchanges are they on?
```

**Claude uses `rir_get_peering_info`:**

```
🌐 Peering Intelligence — AS13335 (Cloudflare, Inc.)

  PeeringDB Policy:    Open (will peer with anyone)
  NOC Email:           noc@cloudflare.com
  ASN Neighbours:      6,800+ BGP peers globally

  Internet Exchange Points (sample):
  ─────────────────────────────────────────────────────
  DE-CIX Frankfurt     Frankfurt, DE    100 Gbps
  AMS-IX               Amsterdam, NL    100 Gbps
  LINX                 London, GB       100 Gbps
  Equinix Ashburn IX   Ashburn, US      100 Gbps
  JPIX Tokyo           Tokyo, JP        100 Gbps
  NAIX (Mauritius)     Ebène, MU        10 Gbps
  ─────────────────────────────────────────────────────
  Total IXP presences: 250+ globally
  Source: peeringdb.com
```

---

## Demo 6 — Global IPv4 Exhaustion Dashboard

**You type in Claude:**
```
What is the current IPv4 exhaustion status for all 5 RIRs?
```

**Claude uses `rir_ipv4_stats`:**

```
📊 Global IPv4/IPv6/ASN Dashboard

  Source: NRO Extended Delegation Statistics (all 5 RIRs, updated daily)

  ┌──────────┬──────────────┬──────────────────────┬──────────┐
  │ RIR      │ IPv4 Depletion│ IPv6 Prefixes        │ ASNs     │
  ├──────────┼──────────────┼──────────────────────┼──────────┤
  │ AFRINIC  │ 2020–2021    │ 27,400+              │ 2,800+   │
  │ APNIC    │ Apr 2011     │ 67,000+              │ 12,000+  │
  │ ARIN     │ Sep 2015     │ 58,000+              │ 22,000+  │
  │ LACNIC   │ Jun 2020     │ 18,000+              │ 5,500+   │
  │ RIPE NCC │ Sep 2012     │ 95,000+              │ 26,000+  │
  └──────────┴──────────────┴──────────────────────┴──────────┘

  All RIRs: IPv4 free pools exhausted. Transfers now via secondary market.
  IPv6: 265,000+ prefixes globally. Adoption accelerating.
```

---

## Demo 7 — Change Monitor (Baseline Delta)

**First call — Claude captures a baseline:**
```
Monitor AS13335 for changes.
```
```
✅ Baseline captured for AS13335 at 2026-02-20 14:32 UTC
   Holder: Cloudflare, Inc. | RIR: ARIN | BGP Prefixes: 6,842 | RPKI Valid: YES
   Call again later to get a delta report.
```

**Second call — Claude reports what changed:**
```
Monitor AS13335 for changes.
```
```
📊 Change Report — AS13335 (Cloudflare, Inc.)
   Since baseline: 2026-02-20 14:32 UTC

   BGP Prefixes:  6,842 → 6,851  (+9 new announcements)
   RPKI Status:   VALID → VALID   (no change)
   Holder:        No change
   RIR:           No change

   New prefixes announced since baseline:
     104.22.0.0/22, 104.22.4.0/22 ... (and 7 more)
```

---

## REST API Demo (No Claude Required)

PeerGlass also runs as a plain REST API. No AI client needed.

```bash
# Start the server
uvicorn api:app --host 0.0.0.0 --port 8000

# Who owns this IP?
curl http://localhost:8000/v1/ip/1.1.1.1

# RPKI validation
curl "http://localhost:8000/v1/rpki?prefix=1.1.1.0/24&asn=AS13335"

# BGP health
curl http://localhost:8000/v1/health/1.1.1.0/24

# IXP lookup
curl "http://localhost:8000/v1/ixp?query=MU"

# OpenAI function-calling schema (paste into ChatGPT or Gemini)
curl http://localhost:8000/v1/meta/openai-tools
```

Interactive Swagger docs: **http://localhost:8000/docs**

---

## Try It Yourself — Starter Queries

Copy and paste any of these into Claude Desktop after installing PeerGlass:

| Query | Tool Used |
|-------|-----------|
| `"Who owns 8.8.8.8?"` | `rir_query_ip` |
| `"Who is AS15169 registered to?"` | `rir_query_asn` |
| `"Is 1.1.1.0/24 RPKI valid?"` | `rir_check_rpki` |
| `"What prefixes is Google announcing right now?"` | `rir_get_announced_prefixes` |
| `"Show me the history of 192.168.0.0/16"` | `rir_prefix_history` |
| `"Are all 5 RDAP servers online?"` | `rir_server_status` |
| `"Give me the global IPv4 exhaustion stats"` | `rir_ipv4_stats` |
| `"What IXPs are in Mauritius?"` | `rir_lookup_ixps` |
| `"Find abuse contact for 185.220.101.1"` | `rir_get_abuse_contact` |
| `"Monitor AS13335 for changes"` | `rir_change_monitor` |

---

## Architecture in One Diagram

```
You (natural language)
        │
        ▼
  Claude Desktop
        │  MCP / stdio
        ▼
  server.py  ──── 17 MCP tools
        │
        ▼
  rir_client.py  ──── asyncio.gather()
        │
   ┌────┴────────────────────────────────┐
   ▼        ▼        ▼        ▼        ▼
AFRINIC  APNIC   ARIN    LACNIC   RIPE
RDAP     RDAP    RDAP    RDAP     RDAP
   │        │        │        │        │
   └────────┴────────┴────────┴────────┘
                    │
            + RPKI (Cloudflare)
            + BGP  (RIPE Stat)
            + IXP  (PeeringDB)
            + Stats (NRO)
                    │
                    ▼
          Unified JSON / Markdown response
```

---

📌 **GitHub:** https://github.com/duksh/peerglass
📦 **Install:** `pip install -e .`
📄 **License:** MIT
