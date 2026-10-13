# 📡 Networking Lab — Cisco Packet Tracer

Hands-on networking topologies built in **Cisco Packet Tracer** for BSc lab practice and exams — covering static routing, RIP dynamic routing, and DHCP.

> Open any `.pkt` file in Cisco Packet Tracer (8.x or later) and use **Simulation / Realtime** mode to explore traffic flow.

---

## 📦 What's Inside

| File | What it practices |
|------|-------------------|
| `STATIC.pkt` | Basic static routing between routers |
| `Simple CompanySTATIC.pkt` | Small company LAN with static routes |
| `RIP.pkt` | Dynamic routing with RIP |
| `Simple company DHCP.pkt` | Company LAN with DHCP auto-addressing |
| `ALL3-static,dhcp,rip.pkt` | Combined topology: static + DHCP + RIP |
| `Lab5.pkt` | Lab exam topology (numbered lab task) |

File sizes are 50–100 KB — lightweight, no external dependencies.

---

## ⚡ How to Use

1. Install [Cisco Packet Tracer](https://www.netacad.com/) (free with a Networking Academy account, 8.x+ recommended).
2. Clone or download this repo:
   ```bash
   git clone https://github.com/hellomoinul/Networking.git
   ```
3. Double-click any `.pkt` file to open it.
4. Press **Play** (Realtime) or switch to **Simulation** mode to step through packets.
5. Inspect configs via **CLI** tab on each router/switch (`show ip route`, `show running-config`).

---

## 🎯 Concepts Covered

- Static route configuration (`ip route`)
- RIP dynamic routing (`router rip`, `network`)
- DHCP server setup and address pools
- LAN design: switches, PCs, addressing & subnetting
- Connectivity testing with `ping` / `traceroute` in simulation

---

## 🎓 Context

Built as BSc coursework / lab-exam preparation (NITER, University of Dhaka) — simple, exam-focused topologies rather than production networks.

---

## 📄 License

Educational use — free to reuse for study and lab practice.
