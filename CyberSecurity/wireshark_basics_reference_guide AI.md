**CREATED BY GEMINI** => 2026-11-15
# Wireshark Basics & Reference Guide

## 1. Capture Filters vs. Display Filters

Understanding the difference between these two filter types is crucial for efficient packet analysis.

| Feature             | Capture Filters                                                                                                            | Display Filters                                                                                                                                     |
| :------------------ | :------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| **When it applies** | **Before** packets are captured (at the interface level).                                                                  | **After** packets are already captured (or loaded from a `.pcap`).                                                                                  |
| **Data retention**  | Dropped packets are **permanently lost** and not saved to memory/disk.                                                     | All captured packets remain intact; non-matching packets are just hidden.                                                                           |
| **Syntax Engine**   | **BPF** (Berkeley Packet Filter) — same as `tcpdump`.                                                                      | **Wireshark native syntax** (much richer and protocol-aware).                                                                                       |
| **Performance**     | High performance; reduces file size and prevents buffer drops on busy links.                                               | Can be CPU-intensive on massive capture files.                                                                                                      |
| **When to use**     | High-traffic networks, long-term captures, or when you *only* care about a specific host/port and want to save disk space. | Troubleshooting, deep packet inspection, and exploratory analysis where you don't want to risk missing related background traffic (e.g., DNS, ARP). |

---

## 2. Capture Filter Syntax (BPF)

Entered in the filter bar on the **Welcome Screen** before starting a capture (or under *Capture > Options*).

### Primitives & Qualifiers
* **Types:** `host`, `net`, `port`, `portrange`
* **Directions:** `src`, `dst`
* **Protocols:** `ether`, `ip`, `ip6`, `arp`, `tcp`, `udp`, `icmp`
* **Operators:** `and` (`&&`), `or` (`||`), `not` (`!`)

### Common Capture Examples
* **Specific IP (source or destination):**
  ```text
  host 192.168.1.50
  ```
* **Specific Source IP & Destination Port:**
  ```text
  src host 10.0.0.5 and dst port 443
  ```
* **Subnet / CIDR:**
  ```text
  net 192.168.1.0/24
  ```
* **Port Range:**
  ```text
  tcp portrange 8000-8080
  ```
* **Exclude Noise (e.g., your own SSH session):**
  ```text
  not port 22
  ```
* **Broadcast / Multicast only:**
  ```text
  ether broadcast or ether multicast
  ```

---

## 3. Display Filter Syntax

Entered in the **Apply a display filter** bar at the top of the main packet list window. The bar turns **green** for valid syntax, **red** for invalid syntax, and **yellow** for valid syntax that might produce unexpected results (like `!=` with multi-value fields).

### Comparison & Logical Operators
| Operator | Symbol | Text Equivalent | Example |
| :--- | :--- | :--- | :--- |
| Equal | `==` | `eq` | `ip.addr == 8.8.8.8` |
| Not Equal | `!=` | `ne` | `tcp.port != 80` |
| Greater Than | `>` | `gt` | `frame.len > 1500` |
| Less Than | `<` | `lt` | `tcp.window_size < 100` |
| Greater or Equal | `>=` | `ge` | `ip.ttl >= 64` |
| Less or Equal | `<=` | `le` | `tcp.len <= 64` |
| Logical AND | `&&` | `and` | `http && ip.src == 10.0.0.2` |
| Logical OR | `\|\|` | `or` | `dns \|\| dhcp` |
| Logical NOT | `!` | `not` | `!(arp \|\| icmp \|\| dns)` |
| Contains (substring/bytes) | `contains` | — | `http.request.uri contains "login"` |
| Matches (Regex) | `matches` | — | `http.host matches "\.(com\|net)$"` |
| Membership (In list) | `in` | — | `tcp.port in {80 443 8080}` |

> **Pro-Tip on `!=`:** Avoid `ip.addr != 10.0.0.1` because a packet has *two* `ip.addr` fields (source and destination). If one matches and the other doesn't, the expression still evaluates to true. Use `!(ip.addr == 10.0.0.1)` instead!

---

## 4. Essential Display Filter Recipes

### Network & IP Layer
* **Traffic to or from an IP:** `ip.addr == 192.168.1.10`
* **Conversation between two specific IPs:** `ip.addr == 192.168.1.10 && ip.addr == 192.168.1.20`
* **Traffic originating from a subnet:** `ip.src == 10.10.0.0/16`
* **ARP requests/replies:** `arp`
* **ICMP (Ping/Unreachable):** `icmp`

### Transport Layer (TCP/UDP)
* **Specific TCP port:** `tcp.port == 443`
* **Isolate a single TCP conversation:** `tcp.stream eq 5`
* **TCP SYN packets (New connections):** `tcp.flags.syn == 1 && tcp.flags.ack == 0`
* **TCP Resets (Abrupt disconnects):** `tcp.flags.reset == 1`
* **TCP Analysis Issues (Retransmissions, Dup ACKs, Zero Window):**
  ```text
  tcp.analysis.flags
  ```
* **Specifically Retransmissions:**
  ```text
  tcp.analysis.retransmission
  ```

### Application Layer (DNS, HTTP, TLS)
* **All DNS queries and responses:** `dns`
* **DNS queries for a specific domain:** `dns.qry.name contains "example.com"`
* **Failed DNS lookups (NXDOMAIN):** `dns.flags.rcode == 3`
* **HTTP GET or POST requests:** `http.request.method == "GET"` or `http.request.method == "POST"`
* **HTTP Errors (4xx and 5xx):** `http.response.code >= 400`
* **TLS Handshakes (Client Hello / Server Name Indication):** `tls.handshake.type == 1`
* **Filter TLS traffic by domain (SNI):** `tls.handshake.extensions_server_name contains "google"`

---

## 5. Essential Hotkeys & Shortcuts

### Capture & File Control
* `Ctrl + E` — Start / Stop capturing packets
* `Ctrl + K` — Open Capture Options
* `Ctrl + O` — Open a capture file
* `Ctrl + S` — Save capture file
* `Ctrl + W` — Close current capture file

### Navigation
* `Ctrl + F` — Find a packet (by display filter, hex value, or string)
* `Ctrl + N` — Find Next packet matching the find criteria
* `Ctrl + B` — Find Previous packet matching the find criteria
* `Ctrl + G` — Go to a specific packet number
* `Ctrl + Down` / `Ctrl + Up` — Move to next/previous packet in conversation
* `Ctrl + .` / `Ctrl + ,` — Next / Previous packet in the current TCP/UDP stream

### Packet Marking & Time
* `Ctrl + M` — Mark / Unmark selected packet (highlights it for reference)
* `Shift + Ctrl + N` — Jump to next marked packet
* `Ctrl + T` — Set / Unset a **Time Reference** (resets relative time to `0.000000` at that packet)
* `Ctrl + Alt + 1` through `8` — Switch Time Display Format (e.g., Time of Day vs. Seconds Since Previous Packet)

### UI & Workflow
* `Ctrl + /` — Focus the Display Filter bar
* `Alt + Right` / `Alt + Left` — Expand / Collapse packet detail tree nodes
* `Ctrl + Shift + A` — Open Expert Information (quick overview of errors, warnings, and notes)

---

## 6. Quick Troubleshooting Workflow
1. **Right-click > Follow > TCP/TLS/HTTP Stream:** Reconstructs the entire human-readable conversation between client and server and automatically applies the `tcp.stream eq X` filter.
2. **Right-click any field > Apply as Filter > Selected:** Instantly builds display filter syntax from a packet field without having to memorize the exact field name.
3. **Right-click any field > Apply as Column:** Adds that specific protocol field (e.g., `ip.ttl`, `http.host`, `tcp.window_size`) directly to the main packet list view.
4. **Statistics > Conversations / Endpoints:** Quickly identify "top talkers" consuming the most bandwidth or packets.