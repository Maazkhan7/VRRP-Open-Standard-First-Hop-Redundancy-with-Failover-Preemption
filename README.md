<div align="center">

# 🔁 VRRP – Open-Standard First Hop Redundancy with Failover & Preemption
### Master/Backup Gateway Redundancy using VRRP – EVE-NG (Cisco IOL)

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![EVE-NG](https://img.shields.io/badge/EVE--NG-Lab-blue?style=for-the-badge)
![CCNP](https://img.shields.io/badge/CCNP-ENCOR-orange?style=for-the-badge)
![VRRP](https://img.shields.io/badge/FHRP-VRRP-red?style=for-the-badge)
![High Availability](https://img.shields.io/badge/High-Availability-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Topology](#-topology)
4. [Addressing Plan](#-addressing-plan)
5. [Theory: How VRRP Works](#-theory-how-vrrp-works)
6. [Configuration](#-configuration)
7. [Stage-by-Stage Verification](#-stage-by-stage-verification)
8. [Failover & Failback Timeline](#-failover--failback-timeline)
9. [VRRP vs HSRP](#-vrrp-vs-hsrp)
10. [Key Takeaways](#-key-takeaways)
11. [Troubleshooting & Best Practices](#-troubleshooting--best-practices)
12. [Possible Improvements](#-possible-improvements)
13. [Files in this Repository](#-files-in-this-repository)
14. [Author](#-author)

---

## 🎯 Project Overview

A single default gateway is a **single point of failure**. This lab removes it with **VRRP (Virtual Router Redundancy Protocol)**, the open IETF standard defined in RFC 5798. It is the vendor-neutral counterpart to Cisco's HSRP.

Two Cisco routers (**R2** and **R3**) share one **virtual gateway IP and virtual MAC** on the LAN. Hosts only know the virtual IP, and the routers decide between themselves which one answers. A third router (**R1**) sits upstream and simulates the internet with a loopback.

| Item | Detail |
|---|---|
| Platform | EVE-NG, Cisco IOL (IOS 17.18.02), L2 IOL switch |
| Devices | 3 × routers (R1, R2, R3), 1 × switch (SW), 4 × VPCS (VPC5–VPC8) |
| FHRP | **VRRP**, group **1** |
| Master | **R2** (priority **160**) |
| Backup | **R3** (priority **150**) |
| Preemption | Enabled on both routers |
| Advertisement interval | 1 second (default) |
| Routing | OSPF process 1 (adjacency R2 ↔ R3 seen in the logs) |
| Upstream | R1 with loopback 100.100.100.1 (simulated internet) |

---

## 🎯 Objectives

- ✅ Configure VRRP group 1 with one virtual gateway IP on two routers
- ✅ Control the Master election with priority (160 vs 150)
- ✅ Enable preemption so the higher priority router always takes the Master role back
- ✅ Read `show vrrp brief` and `show vrrp interface` output
- ✅ **Test failover** by shutting down the Master router's LAN interface
- ✅ **Test failback** and confirm the preemption result
- ✅ Understand the master down timer calculation

---

## 🗺️ Topology

```
                      ◯ Loopback 100.100.100.1
                      │
                 ┌────┴────┐
                 │   R1    │   Cisco IOL
                 └──┬───┬──┘
          e0/0      │   │      e0/1
        10.1.1.0    │   │    20.1.1.0
          e0/0      │   │      e0/1
        ┌───────────┴┐ ┌┴───────────┐
        │     R2     │ │     R3     │
        │ Priority160│ │ Priority150│
        │   MASTER   │ │   BACKUP   │
        └─────┬──────┘ └──────┬─────┘
          e0/1│ 192.168.1.2   │e0/0  192.168.1.3
              └───────┬───────┘
                 e0/1 │ e0/0
                   ┌──┴──┐
                   │ SW  │  L2 switch
                   └┬─┬─┬┬┘
        VPC5   VPC6   VPC7   VPC8

   Virtual gateway:  192.168.1.1     Virtual MAC: 0000.5e00.0101
```

![Topology](vrrp-t.png)

---

## 🧾 Addressing Plan

### VRRP interfaces

| Router | Interface | Real IP | Role | Priority | **Virtual IP** |
|---|---|---|---|---|---|
| R2 | e0/1 | 192.168.1.2/24 | **Master** | **160** | **192.168.1.1** |
| R3 | e0/0 | 192.168.1.3/24 | **Backup** | **150** | **192.168.1.1** |

### VRRP parameters

| Parameter | R2 | R3 |
|---|---|---|
| Group | 1 | 1 |
| Virtual IP | 192.168.1.1 | 192.168.1.1 |
| Virtual MAC | 0000.5e00.0101 | 0000.5e00.0101 |
| Priority | 160 | 150 |
| Preempt | Yes | Yes |
| Advertisement interval | 1.000 sec | 1.000 sec |
| Master down interval | 3.375 sec | 3.414 sec |

### Other links

| Link | Network |
|---|---|
| R1 e0/0 ↔ R2 e0/0 | 10.1.1.0 |
| R1 e0/1 ↔ R3 e0/1 | 20.1.1.0 |
| R1 Loopback | 100.100.100.1 |

### Hosts

| Device | Connected To | Default Gateway |
|---|---|---|
| VPC5, VPC6, VPC7, VPC8 | SW (e0/2, e0/3, e1/0, e1/1) | **192.168.1.1** (virtual IP) |

> The hosts never use the real router IPs (.2 and .3). They only know the virtual IP.

---

## 📚 Theory: How VRRP Works

VRRP makes several routers appear as **one virtual router**.

| Concept | Description |
|---|---|
| **Virtual IP** | The gateway address configured on every host |
| **Virtual MAC** | `0000.5E00.01xx`, where `xx` is the group number in hex. Group 1 → `0000.5e00.0101` |
| **Master** | Answers ARP for the virtual IP and forwards the traffic |
| **Backup** | Listens for Master advertisements and takes over if they stop |
| **Priority** | Default 100, range 1–254. 255 is reserved for the router that owns the virtual IP. The highest priority wins. A tie goes to the highest real IP. |
| **Preempt** | Lets a higher-priority router take the Master role back. It is **on by default** on Cisco IOS. |
| **Advertisement** | The Master sends one every 1 second by default |
| **Transport** | IP protocol 112, multicast 224.0.0.18 |

### ⏱️ Master down interval (why the Time column shows 3375 and 3414)

```
Master Down Interval = (3 × Advertisement Interval) + Skew Time
Skew Time            = (256 − Priority) / 256
```

| Router | Priority | Skew | Master Down Interval |
|---|---|---|---|
| R2 | 160 | (256 − 160) / 256 = 0.375 s | 3 + 0.375 = **3.375 s** |
| R3 | 150 | (256 − 150) / 256 = 0.414 s | 3 + 0.414 = **3.414 s** |

A higher priority produces a shorter skew, so a higher-priority Backup reacts slightly faster than a lower-priority one.

---

## ⚙️ Configuration

### 🔹 R2 (Master, priority 160)

```cisco
R2(config)# interface e0/1
R2(config-if)# ip address 192.168.1.2 255.255.255.0
R2(config-if)# vrrp 1 ip 192.168.1.1
R2(config-if)# vrrp 1 priority 160
R2(config-if)# vrrp 1 preempt
R2(config-if)# no shutdown
```

### 🔹 R3 (Backup, priority 150)

```cisco
R3(config)# interface e0/0
R3(config-if)# ip address 192.168.1.3 255.255.255.0
R3(config-if)# vrrp 1 ip 192.168.1.1
R3(config-if)# vrrp 1 priority 150
R3(config-if)# vrrp 1 preempt
R3(config-if)# no shutdown
```

> 💡 On Cisco IOS, VRRP preemption is already enabled by default. Keeping `vrrp 1 preempt` in the config makes the intent clear and visible.

### 🔹 Useful verification commands

```cisco
show vrrp brief
show vrrp
show vrrp interface e0/1
```

---

## ✅ Stage-by-Stage Verification

### 🧪 Stage 1: Check R2 (summary)

```text
R2#show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Et0/1              1   160 3375      Y   Master  192.168.1.2     192.168.1.1
```

| Column | Meaning |
|---|---|
| `Grp 1` | VRRP group 1 |
| `Pri 160` | R2 has the higher priority |
| `Time 3375` | Master down timer in milliseconds (3 s + 0.375 s skew) |
| `Own` (blank) | R2 is not the owner of the virtual IP (the virtual IP differs from its real IP) |
| `Pre Y` | **Preemption** is on |
| `State Master` | R2 is forwarding for the LAN |
| `Master addr 192.168.1.2` | The Master's real IP, which is R2 itself |
| `Group addr 192.168.1.1` | The virtual gateway IP |

---

### 🧪 Stage 2: Check R3 (summary)

```text
R3#show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Et0/0              1   150 3414      Y   Backup  192.168.1.2     192.168.1.1
```

| Column | Meaning |
|---|---|
| `Pri 150` | Lower than R2, so R3 cannot win the election |
| `Time 3414` | Master down timer (3 s + 0.414 s skew) |
| `State Backup` | Ready to take over |
| `Master addr 192.168.1.2` | R3 has learned that **R2** is the Master |

✅ **Result:** R2 and R3 agree on their roles. The election is correct.

---

### 🧪 Stage 3: Detailed view of the Master (R2)

```text
R2#show vrrp interface e0/1
Ethernet0/1 - Group 1
  State is Master
  Virtual IP address is 192.168.1.1
  Virtual MAC address is 0000.5e00.0101
  Advertisement interval is 1.000 sec
  Preemption enabled
  Priority is 160
  Master Router is 192.168.1.2 (local), priority is 160
  Master Advertisement interval is 1.000 sec
  Master Down interval is 3.375 sec
  FLAGS: 1/1
```

| Line | Meaning |
|---|---|
| `State is Master` | R2 owns the virtual IP |
| `Virtual MAC 0000.5e00.0101` | VRRP format `0000.5E00.01xx`, here group 1 |
| `Advertisement interval 1.000 sec` | R2 announces itself every second |
| `Preemption enabled` | R2 takes the Master role back after a failure |
| `Master Router is 192.168.1.2 (local)` | The Master is this router |
| `Master Down interval 3.375 sec` | Matches the formula in the theory section |
| `FLAGS: 1/1` | Internal state flags. Compare with the Backup output (0/1) below. |

---

### 🧪 Stage 4: Detailed view of the Backup (R3)

```text
R3#show vrrp
Ethernet0/0 - Group 1
  State is Backup
  Virtual IP address is 192.168.1.1
  Virtual MAC address is 0000.5e00.0101
  Advertisement interval is 1.000 sec
  Preemption enabled
  Priority is 150
  Master Router is 192.168.1.2, priority is 160
  Master Advertisement interval is 1.000 sec
  Master Down interval is 3.414 sec (expires in 3.323 sec)
  FLAGS: 0/1
```

| Line | Meaning |
|---|---|
| `State is Backup` | R3 is waiting |
| `Virtual MAC 0000.5e00.0101` | The **same** virtual MAC as R2 |
| `Master Router is 192.168.1.2, priority is 160` | R3 sees R2 and its priority |
| `Master Down interval 3.414 sec (expires in 3.323 sec)` | The countdown that resets with every advertisement from R2 |
| `FLAGS: 0/1` | Differs from the Master (1/1) |

---

### 🧪 Stage 5: Failover test: shut down the Master's LAN interface

```text
R2#configure terminal
R2(config)#interface e0/1
R2(config-if)#shutdown
*Dec 13 00:09:47.083: %VRRP-6-STATECHANGE: Et0/1 Grp 1 state Master -> Init
```

| Event | Meaning |
|---|---|
| `shutdown` on e0/1 | Simulates a failure of the Master's LAN side |
| `state Master -> Init` | R2 leaves the VRRP group and stops sending advertisements |

---

### 🧪 Stage 6: R3 takes over

```text
R3#show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Et0/0              1   150 3414      Y   Master  192.168.1.3     192.168.1.1
```

| Column | Meaning |
|---|---|
| `State Master` | ✅ R3 is now the Master |
| `Master addr 192.168.1.3` | R3 points to **itself** as the Master |
| `Pri 150` | R3 won with its own priority because no higher-priority router is left |

✅ **Failover succeeded.** The hosts keep using the same gateway (the virtual IP) and the same virtual MAC. Only the router behind them changed.

---

### 🧪 Stage 7: Failback: R2 returns and preempts

```text
*Dec 13 00:12:57.370: %OSPF-5-ADJCHG: Process 1, Nbr 192.168.1.2 on Ethernet0/0 from FULL to DOWN, Neighbor Down: Dead timer expired
*Dec 13 00:13:11.469: %VRRP-6-STATECHANGE: Et0/0 Grp 1 state Master -> Backup
*Dec 13 00:13:15.600: %OSPF-5-ADJCHG: Process 1, Nbr 192.168.1.2 on Ethernet0/0 from LOADING to FULL, Loading Done

R3#show vrrp brief
Interface          Grp Pri Time  Own Pre State   Master addr     Group addr
Et0/0              1   150 3414      Y   Backup  192.168.1.2     192.168.1.1
```

| Log / Output | Meaning |
|---|---|
| `OSPF ... FULL to DOWN, Dead timer expired` | The OSPF adjacency with R2 was only declared dead when the **dead timer** ran out |
| `state Master -> Backup` | R3 stepped down because R2 came back with a higher priority (160 vs 150) |
| `OSPF ... LOADING to FULL` | The adjacency with R2 re-formed about **4 seconds** after the VRRP change |
| `State Backup`, `Master addr 192.168.1.2` | ✅ R2 is the Master again |

✅ **Failback succeeded.** Preemption is enabled and R2's priority (160) is higher than R3's (150), so R2 took the Master role back automatically.

> 📝 The first log line shows how slow routing protocols are at detecting a dead neighbor. The OSPF default dead interval on a broadcast network is 40 seconds, while VRRP reacts in about 3.4 seconds. That is why FHRPs exist: gateway failover should not wait for a routing protocol.

---

## ⏱️ Failover & Failback Timeline

| Step | Event | R2 | R3 |
|---|---|---|---|
| 1 | Normal operation | **Master** (160) | **Backup** (150) |
| 2 | `shutdown` on R2 e0/1 | Master → **Init** | Stops receiving advertisements |
| 3 | Master down timer (about 3.4 s) expires | Down | Backup → **Master** |
| 4 | Hosts keep using the virtual IP and virtual MAC | Down | **Master** |
| 5 | R2 interface restored | Higher priority, preempts | Master |
| 6 | Preemption completes | **Master** (160) | Master → **Backup** |
| 7 | OSPF adjacency re-forms | FULL | FULL |

---

## ⚖️ VRRP vs HSRP

| Feature | **VRRP** | HSRP |
|---|---|---|
| Standard | **Open (IETF, RFC 5798)** | Cisco proprietary |
| Roles | Master / Backup | Active / Standby |
| Virtual MAC | `0000.5E00.01xx` | v1 `0000.0C07.ACxx` · v2 `0000.0C9F.Fxxx` |
| Preempt default | **On** | Off |
| Multicast | 224.0.0.18 | 224.0.0.2 (v1) · 224.0.0.102 (v2) |
| Transport | IP protocol 112 | UDP 1985 |
| Default hello / advertisement | 1 sec | 3 sec |
| Dead detection | 3 × advertisement + skew | Hold time (default 10 sec) |
| Can use a real interface IP as virtual IP | **Yes** (that router becomes the owner, priority 255) | No |
| Multi-vendor | **Yes** | No |

---

## 🏆 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | VRRP hides two routers behind **one virtual IP and one virtual MAC**. |
| 2 | Hosts never change their gateway setting during a failure. |
| 3 | The **highest priority** becomes Master. A tie goes to the highest real IP. |
| 4 | VRRP preemption is **on by default** on Cisco IOS. HSRP is the opposite. |
| 5 | The master down interval is `3 × advertisement + (256 − priority) / 256`. |
| 6 | VRRP detects a dead gateway in about 3 seconds, much faster than waiting for an OSPF dead timer. |
| 7 | `show vrrp brief` is the fastest check. `show vrrp interface` gives timers, MAC and the Master's priority. |
| 8 | Always **test failover and failback**. A redundancy design is only proven when it is broken on purpose. |

---

## 🛠️ Troubleshooting & Best Practices

| Problem | Likely Cause | Fix |
|---|---|---|
| Both routers show **Master** | Advertisements are not passing (switch, VLAN, ACL, multicast blocked) | Check the switch ports and L2 path between the routers |
| Backup shows the wrong Master address | Group number or virtual IP mismatch | Compare `show vrrp` on both routers |
| Recovered router stays Backup | `preempt` removed or priority lower | Check `vrrp 1 preempt` and the priority |
| Failover takes too long | Default timers | Tune the advertisement interval, or use millisecond timers where supported |
| Hosts cannot leave the LAN | Gateway on the PC set to a real IP or the wrong address | Use the **virtual IP** as the gateway |
| Traffic blackholed after an uplink failure | VRRP only watches the LAN side | Add tracking on the uplink (see improvements) |

**Best practices**
- Match the group number, virtual IP and timers on both routers.
- Use different priorities and keep the preferred router at the higher value.
- Enable authentication where the platform supports it.
- Track the uplink so a failed upstream link lowers the Master's priority.
- Document the real IP of each router and the virtual IP clearly.

---

## 🚀 Possible Improvements

| Idea | Benefit |
|---|---|
| **Uplink tracking** (`vrrp 1 track`) | Failover also happens when the link toward R1 fails, not only the LAN side |
| **Load sharing** with a second VRRP group (R3 as Master for group 2) | Today R2 forwards everything and R3 sits idle |
| **Test pings from VPCs** to 100.100.100.1 during failover | Shows the real traffic impact |
| **VRRP authentication** | Blocks rogue VRRP speakers |
| **Preempt delay** | Smoother failback after a reload |
| **VRRPv3 / IPv6** | Modern address-family syntax and IPv6 gateway redundancy |

---

## 📁 Files in this Repository

| File | Description |
|---|---|
| `VRRP2.unl` | EVE-NG lab file |
| `vrrp-t.png` | Topology with configurations |
| `screenshots/` | CLI verification screenshots |
| `README.md` | This documentation |

---

## 📸 Screenshots

**R2 VRRP**

![R2 VRRP](01-r2-vrrp.png)

**R3 VRRP**

![R3 VRRP](02-r3-vrrp.png)

**R3 VRRP**

![R3 VRRP](03-r3-vrrp.png)

**R3 VRRP OSPF neighbor**

![R3 VRRP OSPF neighbor](04-r3-vrrp-ospf-neighbor.png)

**R2 VRRP**

![R2 VRRP](05-r2-vrrp.png)

**R3 VRRP**

![R3 VRRP](06-r3-vrrp.png)

---

## 👤 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)

⭐ If this lab helped you, please star the repository!

</div>
