# CCNA – IPv4 Addressing (Module 11)

Quick-reference notes for NetAcad CCNA – **Module 11: IPv4 Addressing**.  
Focus is on *really* understanding IPv4: how addresses + masks define networks,
how to subnet, and how to design efficient address plans with VLSM.

I use this repo to revise:

- How an **IPv4 address + subnet mask / prefix length** defines  
  **network, host and broadcast** addresses.
- How to distinguish **unicast, broadcast and multicast** traffic and address ranges.
- The difference between **public, private and special-use IPv4 addresses**.
- How to **subnet** /24, /16 and /8 networks (fixed-length subnetting).
- How to subnet to **meet requirements** (given #subnets and #hosts).
- How to design and implement **VLSM** and structured IPv4 address plans.

---

## Table of Contents

- [Module 11 Overview](#module-11-overview)  
- [Module Map](#module-map)  

- [11.0 Introduction](#110-introduction)  
  - [11.0.1 Why should I take this module?](#1101-why-should-i-take-this-module)  
  - [11.0.2 What will I learn to do in this module?](#1102-what-will-i-learn-to-do-in-this-module)  

- [11.1 IPv4 Address Structure](#111-ipv4-address-structure)  
  - [11.1.1 Network and Host Portions](#1111-network-and-host-portions)  
  - [11.1.2 The Subnet Mask](#1112-the-subnet-mask)  
  - [11.1.3 The Prefix Length](#1113-the-prefix-length)  
  - [11.1.4 Determining the Network – Logical AND](#1114-determining-the-network--logical-and)  
  - [11.1.5 Video – Network, Host and Broadcast Addresses](#1115-video--network-host-and-broadcast-addresses)  
  - [11.1.6 Network, Host, and Broadcast Addresses](#1116-network-host-and-broadcast-addresses)  
  - [11.1.7 Activity – ANDing to Determine the Network Address](#1117-activity--anding-to-determine-the-network-address)  
  - [11.1.8 Check Your Understanding – IPv4 Address Structure](#1118-check-your-understanding--ipv4-address-structure)  

- [11.2 IPv4 Unicast, Broadcast, and Multicast](#112-ipv4-unicast-broadcast-and-multicast)  
  - [11.2.1 Unicast](#1121-unicast)  
  - [11.2.2 Broadcast](#1122-broadcast)  
  - [11.2.3 Multicast](#1123-multicast)  
  - [11.2.4 Activity – Unicast, Broadcast, or Multicast](#1124-activity--unicast-broadcast-or-multicast)  

- [11.3 Types of IPv4 Addresses](#113-types-of-ipv4-addresses)  
  - [11.3.1 Public and Private IPv4 Addresses](#1131-public-and-private-ipv4-addresses)  
  - [11.3.2 Routing to the Internet](#1132-routing-to-the-internet)  
  - [11.3.3 Activity – Pass or Block IPv4 Addresses](#1133-activity--pass-or-block-ipv4-addresses)  
  - [11.3.4 Special Use IPv4 Addresses](#1134-special-use-ipv4-addresses)  
  - [11.3.5 Legacy Classful Addressing](#1135-legacy-classful-addressing)  
  - [11.3.6 Assignment of IP Addresses](#1136-assignment-of-ip-addresses)  
  - [11.3.7 Activity – Public or Private IPv4 Address](#1137-activity--public-or-private-ipv4-address)  
  - [11.3.8 Check Your Understanding – Types of IPv4 Addresses](#1138-check-your-understanding--types-of-ipv4-addresses)  

- [11.4 Network Segmentation](#114-network-segmentation)  
  - [11.4.1 Broadcast Domains and Segmentation](#1141-broadcast-domains-and-segmentation)  
  - [11.4.2 Problems with Large Broadcast Domains](#1142-problems-with-large-broadcast-domains)  
  - [11.4.3 Reasons for Segmenting Networks](#1143-reasons-for-segmenting-networks)  
  - [11.4.4 Check Your Understanding – Network Segmentation](#1144-check-your-understanding--network-segmentation)  

- [11.5 Subnet an IPv4 Network](#115-subnet-an-ipv4-network)  
  - [11.5.1 Subnet on an Octet Boundary](#1151-subnet-on-an-octet-boundary)  
  - [11.5.2 Subnet within an Octet Boundary](#1152-subnet-within-an-octet-boundary)  
  - [11.5.3 Video – The Subnet Mask](#1153-video--the-subnet-mask)  
  - [11.5.4 Video – Subnet with the Magic Number](#1154-video--subnet-with-the-magic-number)  
  - [11.5.5 Packet Tracer – Subnet an IPv4 Network](#1155-packet-tracer--subnet-an-ipv4-network)  

- [11.6 Subnet a Slash 16 and a Slash 8 Prefix](#116-subnet-a-slash-16-and-a-slash-8-prefix)  
  - [11.6.1 Create Subnets with a /16 Prefix](#1161-create-subnets-with-a-16-prefix)  
  - [11.6.2 Create 100 Subnets with a /16 Prefix](#1162-create-100-subnets-with-a-16-prefix)  
  - [11.6.3 Create 1000 Subnets with a /8 Prefix](#1163-create-1000-subnets-with-a-8-prefix)  
  - [11.6.4 Video – Subnet Across Multiple Octets](#1164-video--subnet-across-multiple-octets)  
  - [11.6.5 Activity – Calculate the Subnet Mask](#1165-activity--calculate-the-subnet-mask)  
  - [11.6.6 Lab – Calculate IPv4 Subnets](#1166-lab--calculate-ipv4-subnets)  

- [11.7 Subnet to Meet Requirements](#117-subnet-to-meet-requirements)  
  - [11.7.1 Subnet Private versus Public IPv4 Address Space](#1171-subnet-private-versus-public-ipv4-address-space)  
  - [11.7.2 Minimize Unused Host IPv4 Addresses and Maximize Subnets](#1172-minimize-unused-host-ipv4-addresses-and-maximize-subnets)  
  - [11.7.3 Example – Efficient IPv4 Subnetting](#1173-example--efficient-ipv4-subnetting)  
  - [11.7.4 Activity – Determine the Number of Bits to Borrow](#1174-activity--determine-the-number-of-bits-to-borrow)  
  - [11.7.5 Packet Tracer – Subnetting Scenario](#1175-packet-tracer--subnetting-scenario)  

- [11.8 VLSM](#118-vlsm)  
  - [11.8.1 Video – VLSM Basics](#1181-video--vlsm-basics)  
  - [11.8.2 Video – VLSM Example](#1182-video--vlsm-example)  
  - [11.8.3 IPv4 Address Conservation](#1183-ipv4-address-conservation)  
  - [11.8.4 VLSM](#1184-vlsm)  
  - [11.8.5 VLSM Topology Address Assignment](#1185-vlsm-topology-address-assignment)  
  - [11.8.6 Activity – VLSM Practice](#1186-activity--vlsm-practice)  

- [11.9 Structured Design](#119-structured-design)  
  - [11.9.1 IPv4 Network Address Planning](#1191-ipv4-network-address-planning)  
  - [11.9.2 Device Address Assignment](#1192-device-address-assignment)  
  - [11.9.3 Packet Tracer – VLSM Design and Implementation Practice](#1193-packet-tracer--vlsm-design-and-implementation-practice)  

- [11.10 Module Practice and Quiz](#1110-module-practice-and-quiz)  
  - [11.10.1 Packet Tracer – Design and Implement a VLSM Addressing Scheme](#11101-packet-tracer--design-and-implement-a-vlsm-addressing-scheme)  
  - [11.10.2 Lab – Design and Implement a VLSM Addressing Scheme](#11102-lab--design-and-implement-a-vlsm-addressing-scheme)  
  - [11.10.3 What did I learn in this module?](#11103-what-did-i-learn-in-this-module)  
  - [11.10.4 Module Quiz – IPv4 Addressing](#11104-module-quiz--ipv4-addressing)  

---

## Module 11 Overview

> **Goal:** Be able to design, configure, and troubleshoot IPv4 addressing:
> understand network/host portions, create subnets that meet requirements,
> and build efficient VLSM-based address plans for real networks.

---

## Module Map

| Topic                             | Focus                                                                 |
|-----------------------------------|-----------------------------------------------------------------------|
| 11.1 IPv4 Address Structure       | Network vs host, masks, prefix lengths, ANDing                       |
| 11.2 IPv4 Traffic Types           | Unicast, broadcast, multicast                                        |
| 11.3 Types of IPv4 Addresses      | Public, private, special-use, classful, allocation                   |
| 11.4 Network Segmentation         | Broadcast domains, segmentation benefits                             |
| 11.5 Subnet an IPv4 Network       | Classic subnetting, magic-number tricks                              |
| 11.6 Subnet /16 and /8 Prefixes   | Multi-octet subnetting, big-network math                             |
| 11.7 Subnet to Meet Requirements  | Design by required hosts/subnets, minimise waste                     |
| 11.8 VLSM                         | Variable-length subnetting and address conservation                  |
| 11.9 Structured Design            | End-to-end address planning and device conventions                   |
| 11.10 Practice and Quiz           | VLSM design activities and final review                              |

---
## 11.0 Introduction

This module is all about **IPv4 addressing and subnetting**.  
Even though the world is slowly moving to IPv6, IPv4 is still everywhere in real networks, so being fluent in IPv4 math and design is a core CCNA skill.

By the end of the module I should be comfortable taking a block of IPv4 addresses, slicing it into subnets, and assigning those subnets efficiently in a real design.

### 11.0.1 Why should I take this module?

IPv4 is still the “working language” of many production networks.  
Network admins are expected to:

- Understand how an IPv4 address is split into **network vs host**.
- Read and configure **subnet masks** and **prefix lengths**.
- Break larger address blocks into **smaller subnets** that match business needs.

Subnetting can feel confusing at first, but once the patterns click it becomes just arithmetic.  
This module uses explanations, examples, Packet Tracer, and labs to build that intuition.

> **My takeaway:** If I can subnet confidently in my head / on paper, I’m much faster at designing, troubleshooting, and talking to other engineers.

### 11.0.2 What will I learn to do in this module?

**Module Title:** IPv4 Addressing  
**Module Objective:** Calculate IPv4 subnetting schemes that efficiently segment a network.

High-level learning objectives:

- **IPv4 Address Structure**  
  - Describe how an IPv4 address is built (32 bits) and how those bits are split into **network**, **host**, and the **subnet mask**.
- **IPv4 Unicast, Broadcast, Multicast**  
  - Compare how each traffic type behaves and when it’s used.
- **Types of IPv4 Addresses**  
  - Explain **public**, **private**, and **reserved / special-use** addresses.
- **Network Segmentation**  
  - Explain how subnetting creates multiple smaller networks to improve performance and control.
- **Subnet an IPv4 Network (/24)**  
  - Calculate subnets and host ranges for a **/24** network.
- **Subnet /16 and /8 Prefixes**  
  - Extend subnetting skills to bigger starting blocks such as **/16** and **/8**.
- **Subnet to Meet Requirements**  
  - Given requirements for number of subnets and hosts, design a matching addressing scheme.
- **Variable Length Subnet Masking (VLSM)**  
  - Build flexible address plans using different prefix lengths within the same major network.
- **Structured Design**  
  - Apply all of the above to implement a complete VLSM addressing scheme in a planned topology.

---

## 11.1 IPv4 Address Structure

This topic introduces how an IPv4 address is laid out in bits and how the **subnet mask / prefix length** tells you which part is the network and which part is the host.

Key skills here:

- Read IPv4 addresses in **binary and dotted decimal**.
- Identify the **network**, **host**, and **broadcast** addresses for a given subnet.
- Use **logical AND** to calculate the network address from an IP and mask.

### 11.1.1 Network and Host Portions

An IPv4 address:

- Is **32 bits** long.
- Is usually shown as four decimal numbers: `192.168.10.10`.
- Under the hood, each decimal octet is **8 bits** of binary.

The address is logically split into:

- **Network portion** – identifies the subnet the device belongs to.
- **Host portion** – identifies the specific device within that subnet.

Devices in the **same subnet** share the same **network bits** and have different **host bits**.  
If two hosts have identical network portions, they are on the same IPv4 network and can talk directly (layer 2) without a router.

> **For myself:** Whenever I see an IPv4 address, I need to think “which bits are network, which bits are host?” – that’s the foundation of everything else.

### 11.1.2 The Subnet Mask

To know where the network part ends and the host part starts, we use a **subnet mask**.

Example configuration:

- IP address: `192.168.10.10`
- Subnet mask: `255.255.255.0`
- Default gateway: `192.168.10.1`

The subnet mask:

- Is also **32 bits**, written like `255.255.255.0`.
- Uses:
  - **1-bits** to mark the **network portion**.
  - **0-bits** to mark the **host portion**.
- Does **not** contain the actual network address by itself; it only defines where to “cut” the address into network vs host.

When a device gets its IPv4 config (manually or via DHCP), the **IP + mask + gateway** together decide:

- Which hosts are considered **local** (same subnet).
- Which traffic must go to the **gateway** (another subnet).

### 11.1.3 The Prefix Length

Writing masks as dotted decimal can be clumsy, so we often use **prefix length** (slash notation).

- The **prefix length** is the **number of 1-bits** in the subnet mask.
- Notation: a slash `/` followed by that number, e.g.:
  - `255.0.0.0` → `/8`
  - `255.255.0.0` → `/16`
  - `255.255.255.0` → `/24`

So instead of writing:

- `192.168.10.10 255.255.255.0`

we write:

- `192.168.10.10/24`

In this module, the main focus is on **/24 networks** (`255.255.255.0`), and then extending the same logic to other prefix lengths.

> **Recruiter note:** Being comfortable switching between **mask ↔ prefix length ↔ binary** is expected from a junior network engineer.

### 11.1.4 Determining the Network – Logical AND

To find the **network address** of a host, we use a bitwise operation called **logical AND** between the IPv4 address and the subnet mask.

Logical AND rules (per bit):

- `1 AND 1 = 1`
- `1 AND 0 = 0`
- `0 AND 1 = 0`
- `0 AND 0 = 0`

Steps:

1. Write the **IPv4 address** in binary.
2. Write the **subnet mask** in binary under it.
3. AND them **bit by bit**.
4. The result is the **network address** (in binary, which we convert back to dotted decimal).

Example idea (not full table, just the concept):

- Host IP: `192.168.10.10`
- Mask: `255.255.255.0` (`/24`)
- After ANDing, the result is: `192.168.10.0` → the **network address**.

This operation is crucial because:

- Every host uses it internally to decide if another IP is **local** or needs to be sent to the **gateway**.
- Routers use the **network address** (with prefix length) in their **routing tables**.

> **My mental model:** “Network address = IP AND mask”. When in doubt, convert to binary and AND.

---

### 11.1.5 Video – Network, Host and Broadcast Addresses

The video ties together everything from 11.1.1–11.1.4 and shows how to find:

- The **network address**
- The **broadcast address**
- The **first usable host**
- The **last usable host**

Key rules:

- All devices on the same IPv4 network share the **same network bits**.
- Within that range:
  - **Network address** = all host bits are `0`.
  - **Broadcast address** = all host bits are `1`.
  - **Usable hosts** = everything **between** those two.

> **Shortcut to remember:**  
> For any subnet:  
> `first host = network address + 1`  
> `last host = broadcast address - 1`

---

### 11.1.6 Network, Host, and Broadcast Addresses

In every IPv4 subnet there are three categories of addresses:

1. **Network address**
2. **Host addresses**
3. **Broadcast address**

#### Network address

Represents the **subnet as a whole**, not a single device.

A host belongs to that network if:

- It uses the **same subnet mask**.
- Its network bits (after ANDing with the mask) match the **network address**.
- It lives in the same **broadcast domain** as other hosts with that network.

The network address always has **all host bits = 0** and **cannot be assigned** to a device.

Example: `192.168.10.0/24`

- Network portion: `192.168.10`
- Host portion: `.0` (all zeros) → **network address**

#### Host addresses

These are the addresses that can be assigned to devices (PCs, phones, printers, routers, cameras, etc).

For a given subnet:

- Host bits can be **any combination** except:
  - **All 0s** (network address)
  - **All 1s** (broadcast address)
- All hosts in that subnet:
  - Share the **same subnet mask**
  - Share the **same network bits**
  - Have **unique host bits**

Using the example `192.168.10.0/24`:

- **First usable host:** `192.168.10.1`  
  - Host bits: all 0s **except** the last bit = 1
- **Last usable host:** `192.168.10.254`  
  - Host bits: all 1s **except** the last bit = 0
- **Usable host range:** `192.168.10.1 – 192.168.10.254`

Any address in that range can be assigned to a device.

#### Broadcast address

Used to send a packet to **all hosts on the subnet** at once.

- Host bits are **all 1s**.
- Cannot be assigned to a single host.

For `192.168.10.0/24`:

- **Broadcast address:** `192.168.10.255`

> **Mental picture:**  
> Think of each subnet as a line of addresses:  
> `[network] [hosts …] [broadcast]`  
> Only the middle block is usable for devices.

---

### 11.1.7 Activity – ANDing to Determine the Network Address

This interactive activity gives random host IP + subnet mask pairs and asks you to compute the **network address** in:

- Binary
- Decimal

Steps you practice every time:

1. Convert the **host IP** to binary.
2. Convert the **subnet mask** to binary.
3. Perform **bitwise AND** (IP AND mask).
4. Convert the result back to decimal → **network address**.

Example pattern from the activity:

- Host IP: `172.149.93.78`
- Mask: `255.255.192.0`
- Resulting network: `172.149.64.0`

> **Why this matters:**  
> This is exactly what hosts and routers do internally.  
> Being able to do it yourself (or at least reason it out) is key for troubleshooting.

---

### 11.1.8 Check Your Understanding – IPv4 Address Structure

Mini-quiz: 5 questions, need ≥ 70% to pass.  
Here are the **concepts** and **correct answers** I recorded for revision.

> ⚠️ I summarised the questions instead of copying them word-for-word.

**Q1 – Find the network address (10.5.4.100 / 255.255.255.0)**  
- Network = **10.5.4.0**  
- Reason: `/24` → first three octets are the network (`10.5.4`), last octet host bits → set to 0.

**Q2 – Find the network address (172.16.4.100 / 255.255.0.0)**  
- Network = **172.16.0.0**  
- Reason: `/16` → first two octets are network (`172.16`), last two octets host bits → set to 0.

**Q3 – Same network as 10.5.4.100 / 255.255.255.0 (select all that apply)**  
Options include addresses like `10.5.100.4`, `10.0.0.98`, `10.5.4.99`, `10.5.0.1`, `10.5.4.1`.

- Network = `10.5.4.0/24`, so valid answers are:
  - **10.5.4.99**
  - **10.5.4.1**

**Q4 – Same network as 172.16.4.100 / 255.255.0.0 (select all that apply)**  
Options include `172.17.4.99`, `172.17.4.1`, `172.18.4.1`, `172.16.4.99`, `172.16.0.1`.

- Network = `172.16.0.0/16`, so valid answers are:
  - **172.16.4.99**
  - **172.16.0.1**

**Q5 – Same network as 192.168.1.50 / 255.255.255.0 (select all that apply)**  
Options include `192.168.2.1`, `192.168.1.100`, `192.168.1.1`, `192.168.0.100`, `192.168.0.1`.

- Network = `192.168.1.0/24`, so valid answers are:
  - **192.168.1.100**
  - **192.168.1.1**

> **My checklist for these questions:**
> 1. Convert the mask to **prefix length** (`/24`, `/16`, etc).  
> 2. Identify which octets are **network**.  
> 3. Compare only those octets – if they match, it’s the same subnet.

---

## 11.2 IPv4 Unicast, Broadcast, and Multicast

This topic looks at **how** IPv4 packets are delivered:

- **Unicast** – one sender → one receiver  
- **Broadcast** – one sender → everyone in the subnet  
- **Multicast** – one sender → a selected group

Understanding these patterns is key for reading Wireshark captures, tuning networks, and knowing why large flat networks can be a problem.

---

### 11.2.1 Unicast

**Unicast transmission** = one device sends a packet to exactly **one** receiver.

- The destination IPv4 address is a **single host address**.
- The source address is always **unicast**, because packets originate from a single host.
- Most normal traffic is unicast: web browsing, SSH, file transfers, etc.

In the example topology, PCs in `172.16.4.0/24` talk directly to each other using unicast addresses like:

- `172.16.4.1/24`
- `172.16.4.2/24`
- `172.16.4.3/24`
- `172.16.4.253/24`

> **My mental model:** Unicast = “private conversation” between two hosts.

---

### 11.2.2 Broadcast

**Broadcast transmission** = one device sends a packet to **all hosts** in the same broadcast domain (subnet).

Key points:

- Broadcast address has **all host bits = 1**.  
  - For `172.16.4.0/24`, the broadcast is `172.16.4.255`.
- All devices in that subnet must **receive and process** broadcast packets.
- Broadcast traffic should be **kept under control** because:
  - Every broadcast interrupts every host on the subnet.
  - Too many broadcasts → performance issues.

Types of broadcasts:

- **Limited broadcast** – `255.255.255.255`
  - Stays within the **local subnet**; routers do not forward it.
- **Directed broadcast** – highest address of a specific network.
  - Example: for `192.168.10.0/24`, directed broadcast is `192.168.10.255`.
  - Can be used to send a packet to all hosts in a remote network, but is **disabled by default** in Cisco IOS (security reasons, abuse in the past).

Also note:

- IPv4 uses broadcasts; **IPv6 does not** (it relies on multicast instead).

> **Recruiter note:** I know why big flat Layer 2 networks are dangerous – too many broadcasts.

---

### 11.2.3 Multicast

**Multicast transmission** reduces traffic by sending **one packet** to a **group of interested receivers**.

- Destination address is a **multicast address**.
- IPv4 multicast range: **224.0.0.0 – 239.255.255.255**.
- Hosts that subscribe to a multicast group are called **multicast clients**.
- A multicast group is identified by a single **multicast destination IPv4 address**.

Examples:

- Routing protocols like **OSPF** use multicast (e.g. `224.0.0.5`) so routers can talk to each other without bothering every other host on the subnet.
- Only devices that joined that multicast group will process the packets; others ignore them.

> **My takeaway:** Multicast = “group chat” that only invited members listen to.

---

### 11.2.4 Activity – Unicast, Broadcast, or Multicast

Interactive exercise:

- You’re given a **destination IPv4 address**.
- You must decide which hosts will receive the packet based on whether the destination is:
  - **Unicast** (one host),
  - **Broadcast** (all hosts in subnet),
  - **Multicast** (only members of the multicast group).

This reinforces:

- Recognising **multicast ranges** vs normal unicast.
- Spotting the **broadcast address** for a subnet.
- Mapping each address type to how many hosts are actually hit.

> **Check for myself:**  
> - 224.0.0.0–239.255.255.255 → multicast  
> - All host bits = 1 → broadcast  
> - Anything else → unicast

---

## 11.3 Types of IPv4 Addresses

Here, IPv4 addresses are grouped by **how they’re used**:

- **Public** vs **Private** (RFC 1918)
- How private networks reach the internet using **NAT**
- **Special-use** addresses (loopback, link-local, etc.)
- Historical **classful** addressing (Class A/B/C)

---

### 11.3.1 Public and Private IPv4 Addresses

There are different types of IPv4 addresses:

- Some cannot be routed on the public internet.
- Some are reserved for internal use.
- Others are globally unique and routed across the internet.

**Public IPv4 addresses**

- Globally routable on the internet.
- Used on ISP routers, public-facing servers, etc.

**Private IPv4 addresses (RFC 1918)**

- **Not** routable on the public internet.
- Used inside organisations, home networks, labs, etc.
- Reused by many networks worldwide.

Private address blocks (RFC 1918):

| Network / Prefix | Private Range                |
|------------------|-----------------------------|
| 10.0.0.0/8       | 10.0.0.0 – 10.255.255.255   |
| 172.16.0.0/12    | 172.16.0.0 – 172.31.255.255 |
| 192.168.0.0/16   | 192.168.0.0 – 192.168.255.255 |

- These ranges are used internally and then **translated** to public addresses to reach the internet.
- Long-term fix for address exhaustion is **IPv6**, but IPv4 with NAT is still heavily used.

> **Memory hook:**  
> - “10 /8, 172.16–31 /12, 192.168 /16” = classic private ranges.

---

### 11.3.2 Routing to the Internet

Most organisations and home networks:

- Use **private addresses internally**.
- Need to reach the internet using **public addresses**.

This is handled by **Network Address Translation (NAT)** on the edge router:

- Internal hosts use private addresses like:
  - `10.0.0.0/8`
  - `172.16.0.0/16`
  - `192.168.0.0/24`
- When sending traffic to the internet, the router:
  - Translates the **source private IP** → **public IP**.
  - Forwards the packet to the ISP.
- Replies come back to the router’s **public IP** and are mapped back to the original internal host.

Common design:

- **Intranet:** internal network with private IPv4 addresses.
- **DMZ:** segment with public-facing servers using public IPv4 addresses (e.g. web servers).
- Router sits between intranet, DMZ, and internet, doing **routing, NAT, and often firewalling**.

> **Recruiter note:** I understand how NAT lets many private hosts share a small number of public addresses.

---

### 11.3.3 Activity – Pass or Block IPv4 Addresses

Interactive exercise:

- For each IPv4 address, decide if the ISP should:
  - **Pass** it to the internet (public), or
  - **Block** it (private, should not be routed globally).

This reinforces:

- Recognising **RFC 1918 ranges** quickly.
- Understanding that ISPs **filter private addresses**, since they’re not globally routable.

---

### 11.3.4 Special Use IPv4 Addresses

Some addresses can’t be used as normal host addresses or have special rules.

#### Loopback addresses

- Range: **127.0.0.0/8** (commonly seen as `127.0.0.1`).
- Used by a host to send traffic **to itself**.
- Useful for:
  - Testing local TCP/IP stack (`ping 127.0.0.1`).
  - Local services binding to loopback only.

Any address in 127.0.0.0/8 loops back to the local device.

#### Link-local addresses

- Range: **169.254.0.0/16**.
- In Windows, often called **APIPA** (Automatic Private IP Addressing).
- Used when:
  - A host is set to obtain an IP via DHCP.
  - No DHCP server is reachable.
- Host self-assigns a 169.254.x.x address to allow limited local connectivity.

> **My takeaway:**  
> - 127.x.x.x → local loopback.  
> - 169.254.x.x → “DHCP failed, I gave myself an address”.

(Other special ranges like test networks, documentation, etc., are mentioned later in the module.)

---

### 11.3.5 Legacy Classful Addressing

Historically (pre-CIDR), IPv4 addressing used **classful** network classes:

- **Class A** – `0.0.0.0 – 127.255.255.255`
  - Default mask `/8`
  - Very few networks, **huge** number of hosts per network (>16 million)
- **Class B** – `128.0.0.0 – 191.255.255.255`
  - Default mask `/16`
  - Medium number of networks, ~65k hosts per network
- **Class C** – `192.0.0.0 – 223.255.255.255`
  - Default mask `/24`
  - Lots of networks, up to 254 hosts per network

There are also:

- **Class D** – `224.0.0.0 – 239.255.255.255` (multicast)
- **Class E** – `240.0.0.0 – 255.255.255.255` (experimental)

Problems with classful addressing:

- Huge waste of addresses (Class A/B way too big).
- Couldn’t flexibly match real organisation sizes.

Solution:

- **Classless addressing (CIDR)** replaced classful addressing.
- Today we use **prefix lengths** (like `/20`, `/27`, etc.) instead of fixed A/B/C class masks.

> **Recruiter note:** I know classful addressing mostly as historical context; modern networks use CIDR and flexible prefix lengths.

---

### 11.3.6 Assignment of IP Addresses

**Public IPv4 addresses** are globally routed on the internet and must be **unique**.

Address hierarchy:

- **IANA** (Internet Assigned Numbers Authority) manages the global IP pool.
- IANA allocates big blocks of addresses to **Regional Internet Registries (RIRs)**.
- **RIRs** then allocate address space to:
  - ISPs
  - Large organisations
  - Sometimes directly to smaller organisations (depending on policies).

The five main **RIRs**:

- **ARIN** – American Registry for Internet Numbers (North America)
- **RIPE NCC** – Europe, Middle East, Central Asia
- **APNIC** – Asia-Pacific
- **LACNIC** – Latin America + some Caribbean
- **AfriNIC** – Africa

> **Recruiter note:** I know how public IP space is managed globally (IANA → RIRs → ISPs/organisations).

---

### 11.3.7 Activity – Public or Private IPv4 Address

Exercise: classify each address as **Public** or **Private**.

Examples (based on RFC 1918 rules):

- `172.16.35.2` → **Private** (`172.16.0.0/12`)
- `192.168.3.5` → **Private** (`192.168.0.0/16`)
- `192.0.3.15` → **Public** (not in a private block)
- `64.104.0.22` → **Public**
- `209.165.201.30` → **Public**
- `192.168.11.5` → **Private**
- `172.16.30.30` → **Private**
- `10.55.3.168` → **Private** (`10.0.0.0/8`)

> **My quick rule:**  
> - 10.x.x.x → always private  
> - 172.16–31.x.x → private  
> - 192.168.x.x → private  
> - Everything else (outside special ranges) → public

---

### 11.3.8 Check Your Understanding – Types of IPv4 Addresses

5-question quiz; here are the **key ideas and correct options** I’m keeping for revision.

> ⚠️ Questions paraphrased in my own words (not copied).

**Q1 – Properties of private IPv4 addresses (choose two)**

Correct statements:

- ✅ Private addresses are used on devices **inside an organisation’s intranet** (internal network).
- ✅ **Any organisation** (home, school, company) can use the `10.0.0.0/8` private block.

Why the others are wrong:

- `172.99.1.1` is **not** private (it’s outside `172.16.0.0 – 172.31.255.255`).
- Internet routers **do not** forward packets whose destination is a private address.

---

**Q2 – Properties of public IPv4 addresses (choose two)**

Correct statements:

- ✅ Exhaustion of public IPv4 addresses is a reason:
  - Private IPv4 ranges were introduced.
  - Organisations are moving toward **IPv6**.
- ✅ To access a device over the **public internet**, the destination address must be **public** (globally routable).

Why the others are wrong:

- Public addresses **can** technically be used inside a network, but that’s not the point of this question and is not common for internal hosts.
- `192.168.1.10` is **not** public – it’s in the private `192.168.0.0/16` block.

---

**Q3 – Who allocates addresses to ISPs and organisations?**

Question (paraphrased):  
> Which group receives IP addresses from IANA and allocates them to ISPs and some organisations?

Correct answer:

- ✅ **RIRs** (Regional Internet Registries)

Other options (IETF, Tier 1 ISPs, IEEE) perform different roles and do **not** manage the address pool directly from IANA.

> **My takeaway:**  
> - IANA → RIRs → ISPs/orgs  
> - Private vs public vs special-use is exam material, but also daily networking knowledge.

---

## 11.4 Network Segmentation

Here the focus moves from individual addresses to how networks are **logically sliced** to control broadcast traffic and improve performance.

Big ideas:

- What a **broadcast domain** is.
- Why large broadcast domains are bad.
- How **subnetting** + **routers** solve the problem.

---

### 11.4.1 Broadcast Domains and Segmentation

A good analogy:  
- An email sent to “everyone@company.com” = **broadcast**.  
- Most people don’t need it, but everyone still receives it.

On an Ethernet LAN:

- Protocols like **ARP** and **DHCP** use **broadcasts**.
- Switches forward broadcasts out **all ports** in the same VLAN (except the incoming one).
- Every host on that segment must **process** each broadcast frame.

Key terms:

- **Broadcast domain** – all devices that will receive a Layer 2 broadcast.
- **Segmentation** – splitting one big broadcast domain into multiple smaller ones.

**Routers and broadcast domains**

- Routers **do not forward** Layer 2 broadcasts.
- Each router interface typically marks the **boundary** of a broadcast domain.
- Broadcasts are kept **inside** that subnet; traffic between subnets is routed at Layer 3.

> **My takeaway:** Switches flood broadcasts; routers contain them.  
> Designing good subnets = controlling broadcast domains.

---

### 11.4.2 Problems with Large Broadcast Domains

A **large broadcast domain** has many hosts in one subnet (e.g. `172.16.0.0/16` with hundreds of users).

Problems:

- Every broadcast must be processed by **every host**.
- More hosts = **more broadcasts** (ARP, DHCP, discovery protocols, etc.).
- This leads to:
  - Slower network operations (more unnecessary traffic).
  - Slower end devices (each one has to handle more broadcast frames).

Example from the module:

- LAN 1 uses `172.16.0.0/16` with **400 users**.
- Solution: split into two smaller subnets of 200 users each:
  - **LAN 1:** `172.16.0.0/24`
  - **LAN 2:** `172.16.1.0/24`
- Router R1 connects both LANs:
  - Broadcasts in LAN 1 stay in LAN 1.
  - Broadcasts in LAN 2 stay in LAN 2.
  - Traffic between LANs is **routed**, not broadcast.

This is the essence of **subnetting**:

- Use host bits to create **additional subnets**.
- Reduce broadcast domain size.
- Keep performance and control high as networks grow.

> **Recruiter note:** I understand that subnetting is not just math; it’s a way to manage broadcast domains and scale networks cleanly.

---

### 11.4.3 Reasons for Segmenting Networks

Subnetting is not only about “making more networks”; it’s about:

- Reducing **overall traffic** and broadcast load
- Improving **performance** and **stability**
- Enforcing **security policies** (which subnets may talk to each other)
- Limiting the **blast radius** of misconfigurations, malware, or hardware issues

Common ways to design subnets:

#### 1) Segmenting by Location

Example: each floor of a building is its own subnet:

- LAN 1 – `10.0.1.0/24` (1st floor)  
- LAN 2 – `10.0.2.0/24` (2nd floor)  
- LAN 3 – `10.0.3.0/24` (3rd floor)  
- LAN 4 – `10.0.4.0/24` (4th floor)  
- LAN 5 – `10.0.5.0/24` (5th floor)

Benefits:

- Easier troubleshooting (“issue only on 3rd floor users”).
- Local traffic stays local; broadcasts do not leak between floors.

#### 2) Segmenting by Group or Function

Example: departments get their own subnet:

- LAN 1 – `10.0.1.0/24` – Administration  
- LAN 2 – `10.0.2.0/24` – Students  
- LAN 3 – `10.0.3.0/24` – Human Resources  
- LAN 4 – `10.0.4.0/24` – Accounting  

Benefits:

- **Security policies** per department (ACLs, firewalls, VLANs).  
- Easier to apply QoS or monitoring per group.

#### 3) Segmenting by Device Type

Example: all devices of a type share a subnet:

- LAN 1 – `10.0.1.0/24` – User hosts  
- LAN 2 – `10.0.2.0/24` – Printers  
- LAN 3 – `10.0.3.0/24` – Servers  

Benefits:

- Tighter controls for sensitive devices (servers, printers, IoT).
- Cleaner firewall rules (“users → server subnet allowed on ports X,Y,Z”).

> **My takeaway:** Subnets are a design tool: location, people, or device type are all valid axes to cut the network.

---

### 11.4.4 Check Your Understanding – Network Segmentation

Mini-quiz focusing on broadcast behaviour and its impact.

> Questions paraphrased for my notes.

**Q1 – Which device will *not* forward IPv4 broadcast packets by default?**

Options include Windows PC, “none of the above”, router, Ethernet switch.

- ✅ **Correct:** **Router**
- Why:
  - Switches flood broadcasts within the VLAN.
  - End hosts receive and process broadcasts on their NICs.
  - Routers stop L2 broadcasts – they mark the **boundary** of the broadcast domain.

---

**Q2 – Which two situations result from excessive broadcast traffic? (Choose two)**

Options include slow network operations, adjacent networks being affected, slow device operations, router forwarding excessive packets.

Correct:

- ✅ **Slow network operations**
  - The link is busy carrying many broadcasts.
- ✅ **Slow device operations**
  - Every host must inspect/process each broadcast frame.

Incorrect:

- “Devices on adjacent networks are affected” – routers do **not** forward broadcasts.
- “Router has to forward an excessive number of packets” – same reason; broadcasts usually stop at routers.

> **Mental model:** Too many broadcasts = both the **network** and the **end devices** get overloaded.

---

## 11.5 Subnet an IPv4 Network

Goal of this section:

- Turn big IP blocks into **smaller subnets** that:
  - Match host requirements
  - Reduce broadcast domains
  - Support future growth

Subnetting is done by **borrowing host bits** and turning them into **network bits** – this changes the prefix length (`/24`, `/25`, etc).

---

### 11.5.1 Subnet on an Octet Boundary

“On an octet boundary” = we borrow host bits in **blocks of 8**, so prefixes end on full octets:

- `/8` → `255.0.0.0`
- `/16` → `255.255.0.0`
- `/24` → `255.255.255.0`

Approximate host capacities:

| Prefix | Subnet Mask     | Hosts per Subnet (2^hostBits − 2) |
|--------|-----------------|------------------------------------|
| /8     | 255.0.0.0       | 16,777,214                        |
| /16    | 255.255.0.0     | 65,534                            |
| /24    | 255.255.255.0   | 254                               |

Example with **10.0.0.0/8** as the organisation’s block:

- As a single `/8`, it is one **huge** broadcast domain with >16 million hosts → not realistic.
- Option 1 – subnet to **/16**:
  - `10.0.0.0/16`, `10.1.0.0/16`, `10.2.0.0/16`, …, `10.255.0.0/16`
  - 256 subnets, each with ~65k hosts.
- Option 2 – subnet to **/24**:
  - `10.0.0.0/24`, `10.0.1.0/24`, … `10.255.255.0/24`
  - 65,536 subnets, each with 254 hosts.

Trade-off:

- **Larger prefix (/24 → /25 → /26 …)**  
  → more subnets, fewer hosts per subnet.
- **Smaller prefix (/16, /8)**  
  → fewer subnets, many more hosts per subnet.

> **Recruiter note:** I can reason about how a block like 10.0.0.0/8 can be carved into /16 or /24 networks and what that means operationally.

---

### 11.5.2 Subnet within an Octet Boundary

Now we start from a `/24` and borrow bits **inside** the 4th octet:

- Original network: e.g. `192.168.1.0/24`
- Every bit we borrow from the host part:
  - **Doubles** the number of subnets.
  - **Halves (roughly)** the number of hosts per subnet.

For a `/24` network:

| Prefix | Subnet Mask     | # Subnets | Hosts per Subnet |
|--------|-----------------|-----------|------------------|
| /25    | 255.255.255.128 | 2         | 126              |
| /26    | 255.255.255.192 | 4         | 62               |
| /27    | 255.255.255.224 | 8         | 30               |
| /28    | 255.255.255.240 | 16        | 14               |
| /29    | 255.255.255.248 | 32        | 6                |
| /30    | 255.255.255.252 | 64        | 2                |

Quick formulas:

- `#subnets = 2^borrowedBits`
- `hostsPerSubnet = 2^hostBits − 2`

So:

- Borrow 1 bit → `/25` → 2 subnets, 126 hosts each.
- Borrow 2 bits → `/26` → 4 subnets, 62 hosts each.
- Borrow 3 bits → `/27` → 8 subnets, 30 hosts each.
- Borrow 4 bits → `/28` → 16 subnets, 14 hosts each.
- Borrow 5 bits → `/29` → 32 subnets, 6 hosts each.
- Borrow 6 bits → `/30` → 64 subnets, 2 hosts each (often used for point-to-point links).

> **My takeaway:** borrowing bits is a balancing act – more subnets vs enough host addresses.

---

### 11.5.3 Video – The Subnet Mask

The video ties together:

- Binary **ANDing** of IP + subnet mask
- Moving from **classful** masks (/8,/16,/24) to **classless** (/25,/18,/12, etc.)
- How borrowing host bits creates new subnets

Key points I noted:

1. **ANDing refresher**

   - Convert IP and mask to **binary**.
   - Perform `AND` bit by bit:
     - 1 AND 1 → 1  
     - Anything with a 0 → 0
   - Result = **network address**.

   Example:  
   `192.168.1.10` AND `255.255.255.0` → `192.168.1.0`.

2. **From classful to classless**

   - Class C default: `/24` → `255.255.255.0`
   - By changing the mask, e.g. to `/25` or `/18`, we create **new subnet structures**.
   - This process is what we call **subnetting**.

3. **Borrowing 1 bit (from /24 to /25)**

   - Start with network `192.168.1.0/24`.
   - In binary, the 4th octet mask is `00000000` for hosts.
   - Change the first 0 to 1 → `10000000`:
     - New mask = `255.255.255.128` → `/25`.
   - Borrowed bits:
     - Subnet bits = 1 → `2^1 = 2` subnets.
     - Host bits = 7 → `2^7 − 2 = 126` hosts per subnet.

   Resulting subnets:

   - Subnet 1: `192.168.1.0/25`
     - Hosts: `192.168.1.1 – 192.168.1.126`
     - Broadcast: `192.168.1.127`
   - Subnet 2: `192.168.1.128/25`
     - Hosts: `192.168.1.129 – 192.168.1.254`
     - Broadcast: `192.168.1.255`

4. **Checking which subnet a host belongs to**

   Example hosts:

   - `192.168.1.68` with `/25`:
     - AND with `255.255.255.128` → network **192.168.1.0/25**.
   - `192.168.1.138` with `/25`:
     - AND with same mask → network **192.168.1.128/25**.

   So:

   - `.68` belongs to the **first** subnet.
   - `.138` belongs to the **second** subnet.

5. **Network vs broadcast addresses**

   - The **first address** in each subnet = **network address**.
   - The **last address** in each subnet = **broadcast address**.
   - Everything in between = usable host range.

> **My summary:**  
> - Subnetting = borrowing host bits for more networks.  
> - Math: `2^subnetBits` and `2^hostBits − 2`.  
> - Tool: binary ANDing to confirm which subnet an address lives in.

---
### 11.5.4 Video – *Subnet with the Magic Number*

**Idea:** the “magic number” = *place value of the last 1 in the subnet mask*.  
Subnets in that octet increase *by that number*.

From a `/24` (255.255.255.0) we borrow bits in the 4th octet:

| Prefix | Mask             | Last 1 place value (magic #) | Subnet increments |
|--------|------------------|------------------------------|-------------------|
| /25    | 255.255.255.128  | 128                          | 0, 128            |
| /26    | 255.255.255.192  | 64                           | 0, 64, 128, 192   |
| /27    | 255.255.255.224  | 32                           | 0, 32, 64, …, 224 |
| /28    | 255.255.255.240  | 16                           | 0, 16, 32, …, 240 |
| /29    | 255.255.255.248  | 8                            | 0, 8, 16, …, 248  |
| /30    | 255.255.255.252  | 4                            | 0, 4, 8, …, 252   |

**How to use it:**

1. Find the last 1 in the mask.
2. Convert its position to decimal (128, 64, 32, 16, 8, 4, 2…).
3. That number = step size for network addresses in that octet.

Works in **any octet** (e.g. subnetting /16 in the 3rd octet or /8 in the 2nd/3rd octet).

Example from the video:

* 172.16.0.0/16 → /23
* Mask /23 = 255.255.254.0  
  * Last 1 in *3rd octet* at **2’s place → magic number = 2**.
* Subnets in 3rd octet: 0, 2, 4, 6, …  
  * First two: 172.16.0.0/23, 172.16.2.0/23.
* Hosts per /23: host bits = 9 → 2⁹ − 2 = 510 usable.

---

## 11.5.5 Packet Tracer – Subnet an IPv4 Network (Answers)

Based on the official worksheet. :contentReference[oaicite:0]{index=0}  

### Step 1 – Design the Subnetting Scheme

Requirements:

* Base network: **192.168.0.0/24**
* LAN-A: **min 50 hosts**
* LAN-B: **min 40 hosts**
* Plus **≥ 2 extra subnets**
* **No VLSM** – all subnets use same mask.

#### Q&A

1. **How many host addresses are needed in the largest subnet?**  
   → **50**

2. **What is the minimum number of subnets required?**  
   *LAN-A, LAN-B, + 2 future* → **4 subnets**

3. **/24 mask in binary?**

   `11111111.11111111.11111111.00000000`

4. **In the mask, what do the 1s represent?**  
   → The **network (and subnet) bits**.

5. **In the mask, what do the 0s represent?**  
   → The **host bits**.

---

#### Binary masks → subnets & hosts

1. **(/25)**  
   * Binary: `11111111.11111111.11111111.10000000`  
   * Dotted decimal: **255.255.255.128**  
   * Borrowed bits: 1 → **2 subnets**  
   * Host bits: 7 → 2⁷ − 2 = **126 hosts/subnet**

2. **(/26)**  
   * Binary: `11111111.11111111.11111111.11000000`  
   * Dotted decimal: **255.255.255.192**  
   * Borrowed bits: 2 → **4 subnets**  
   * Host bits: 6 → 2⁶ − 2 = **62 hosts/subnet**

3. **(/27)**  
   * Mask: **255.255.255.224**  
   * Subnets: 2³ = **8**  
   * Hosts: 2⁵ − 2 = **30**

4. **(/28)**  
   * Mask: **255.255.255.240**  
   * Subnets: 2⁴ = **16**  
   * Hosts: 2⁴ − 2 = **14**

5. **(/29)**  
   * Mask: **255.255.255.248**  
   * Subnets: 2⁵ = **32**  
   * Hosts: 2³ − 2 = **6**

6. **(/30)**  
   * Mask: **255.255.255.252**  
   * Subnets: 2⁶ = **64**  
   * Hosts: 2² − 2 = **2**

---

#### Which masks satisfy the requirements?

* **Min hosts (≥ 50):**  
  * `/25` (126 hosts)  
  * `/26` (62 hosts)

* **Min subnets (≥ 4):**  
  * `/26`, `/27`, `/28`, `/29`, `/30`

* **Meets *both* host and subnet requirements:**  
  → **/26 (255.255.255.192)**

---

#### Derived /26 Subnets for 192.168.0.0/24

Magic number for /26 = 64 (4th octet).

| Subnet # | Network Address     | Prefix | Mask              | Host Range                      | Broadcast        |
|---------:|---------------------|--------|-------------------|---------------------------------|------------------|
| 0        | 192.168.0.0         | /26    | 255.255.255.192   | 192.168.0.1 – 192.168.0.62      | 192.168.0.63     |
| 1        | 192.168.0.64        | /26    | 255.255.255.192   | 192.168.0.65 – 192.168.0.126    | 192.168.0.127    |
| 2        | 192.168.0.128       | /26    | 255.255.255.192   | 192.168.0.129 – 192.168.0.190   | 192.168.0.191    |
| 3        | 192.168.0.192       | /26    | 255.255.255.192   | 192.168.0.193 – 192.168.0.254   | 192.168.0.255    |

*LAN-A uses Subnet 0. LAN-B uses Subnet 1. Subnets 2 & 3 are available for future use.*

---

### Step 2 – Fill the Addressing Table (Customer side)

Using:

* LAN-A subnet: **192.168.0.0/26**
* LAN-B subnet: **192.168.0.64/26**
* First host = router, second = switch, last host = PC.

#### Final Addressing Table

| Device         | Interface | IP Address        | Subnet Mask        | Default Gateway     |
|----------------|-----------|-------------------|--------------------|---------------------|
| CustomerRouter | G0/0      | 192.168.0.1       | 255.255.255.192    | N/A                 |
| CustomerRouter | G0/1      | 192.168.0.65      | 255.255.255.192    | N/A                 |
| CustomerRouter | S0/1/0    | 209.165.201.2     | 255.255.255.252    | N/A                 |
| LAN-A Switch   | VLAN1     | 192.168.0.2       | 255.255.255.192    | 192.168.0.1         |
| LAN-B Switch   | VLAN1     | 192.168.0.66      | 255.255.255.192    | 192.168.0.65        |
| PC-A           | NIC       | 192.168.0.62      | 255.255.255.192    | 192.168.0.1         |
| PC-B           | NIC       | 192.168.0.126     | 255.255.255.192    | 192.168.0.65        |
| ISPRouter      | G0/0      | 209.165.200.225   | 255.255.255.224    | N/A                 |
| ISPRouter      | S0/1/0    | 209.165.201.1     | 255.255.255.252    | N/A                 |
| ISPSwitch      | VLAN1     | 209.165.200.226   | 255.255.255.224    | 209.165.200.225     |
| ISP Workstation| NIC       | 209.165.200.235   | 255.255.255.224    | 209.165.200.225     |
| ISP Server     | NIC       | 209.165.200.240   | 255.255.255.224    | 209.165.200.225     |

(Only the **bolded** blanks from the worksheet are what you had to calculate; ISP values were already given.)

---

### Part 3 – Connectivity Checks (expected results)

Once interfaces, switches, and PCs are configured correctly:

* PC-A → default gateway (192.168.0.1): **ping succeeds (Yes)**  
* PC-B → default gateway (192.168.0.65): **ping succeeds (Yes)**  
* PC-A ↔ PC-B: **ping succeeds (Yes)**  

If any fail, re-check IP address, mask, and default gateway values.

---

## 11.6 Subnet a /16 and a /8 Prefix

### 11.6.1 Subnet a /16 Network – Overview

Starting from a **/16** (e.g. 172.16.0.0/16):

* Network bits: 16, host bits: 16.
* You can borrow **up to 14 host bits** (3rd + 4th octet) for subnetting.
* Same formulas as before:
  * Subnets = 2^(borrowed_bits)
  * Hosts/subnet = 2^(remaining_host_bits) − 2

Example partial table (from the figure):

| Prefix | Mask           | # Subnets | Usable Hosts/Subnet |
|--------|----------------|----------:|---------------------:|
| /17    | 255.255.128.0  | 2         | 32,766              |
| /18    | 255.255.192.0  | 4         | 16,382              |
| /19    | 255.255.224.0  | 8         | 8,190               |
| ...    | ...            | ...       | ...                 |
| /24    | 255.255.255.0  | 256       | 254                 |
| /30    | 255.255.255.252| 16,384    | 2                   |

---

### 11.6.2 Example – Create 100 Subnets with a /16 Prefix

Base network: **172.16.0.0/16**  
Goal: **≥ 100 subnets**

1. Need *n* such that **2ⁿ ≥ 100** → 2⁷ = 128 → **borrow 7 bits**.
2. Borrow bits from **3rd octet**:  
   *Mask becomes /23 → 255.255.254.0*

   * Binary 3rd+4th octet: `11111110.00000000`

3. **Subnets**: 2⁷ = **128** possible /23 subnets.
4. **Host bits** remaining: 9 → 2⁹ − 2 = **510 usable hosts/subnet**.

**Subnets (using magic number in 3rd octet = 2):**

* 172.16.0.0/23
* 172.16.2.0/23
* 172.16.4.0/23  
  …  
* 172.16.254.0/23

Example first /23 host range:

* Network: 172.16.0.0/23  
* First host: 172.16.0.1  
* Last host: 172.16.1.254  
* Broadcast: 172.16.1.255

---

### 11.6.3 Example – Create 1000 Subnets with a /8 Prefix

Base network: **10.0.0.0/8**  
Goal: **≥ 1000 subnets**

1. Need *n* such that **2ⁿ ≥ 1000** → 2¹⁰ = 1024 → **borrow 10 bits**.
2. Start with /8 (255.0.0.0), borrow:
   * 8 bits from **2nd octet**  
   * 2 bits from **3rd octet**
3. New prefix: **/18**  
   * Mask: **255.255.192.0**

Binary (2nd & 3rd octets):

* `nnnnnnnn.nnnnnnnn.hh000000.00000000`

Host bits remaining: 14 → 2¹⁴ − 2 = **16,382 hosts/subnet**.

**Magic number** in 3rd octet (last 1 of mask) sits in **64’s place**,  
so subnets increment by **64** in the 3rd octet.

Example /18 subnets:

* 10.0.0.0/18
* 10.0.64.0/18
* 10.0.128.0/18
* 10.0.192.0/18  
  …  
* up to 10.255.192.0/18

(That’s 1024 /18 subnets across the 10.0.0.0/8 space.)

---

## Quick Subnetting Recipe (Magic Number Style)

1. Start with base prefix (e.g. /24, /16, /8).
2. Decide **how many subnets** and **hosts/subnet** you need.
3. Choose number of borrowed bits:
   * 2^(borrowed_bits) ≥ required subnets
   * 2^(remaining_host_bits) − 2 ≥ required hosts
4. Build new mask, find **last 1 → magic number** in that octet.
5. List networks by adding the magic number in that octet until you reach 256.
6. For any subnet:
   * Network = first address
   * Broadcast = last address
   * First host = network + 1
   * Last host = broadcast − 1


---

## 11.6.4 – Subnet Across Multiple Octets (Magic Number in Any Octet)

### Idea: magic number still works even when you subnet in 2nd or 3rd octet

- Subnetting = **borrowing host bits** to create subnet bits.
- The **magic number** is:
  - The **place value of the last 1** in the subnet mask (in the octet where subnetting happens).
  - It tells you the **step size between network addresses**.

### Example 1 – Class A 10.0.0.0 with /11

- Start network: `10.0.0.0/8`
- Borrow **3 bits** from the host portion in the **second octet** → `/11` mask  
  - Mask: `255.224.0.0`
  - 2³ = **8 subnets**
- Last borrowed 1 in the second octet is in **32’s place** → **magic number = 32**.
- Networks go up by **32 in the 2nd octet**:

| Subnet # | Network Address   | Prefix |
|---------:|-------------------|--------|
| 0        | 10.0.0.0          | /11    |
| 1        | 10.32.0.0         | /11    |
| 2        | 10.64.0.0         | /11    |
| 3        | 10.96.0.0         | /11    |
| …        | …                 | /11    |
| Last     | 10.224.0.0        | /11    |

- Hosts per subnet:
  - 32 bits total − 11 network bits = **21 host bits**
  - 2²¹ = 2,097,152 addresses − 2 = **2,097,150 usable hosts** per /11.

Example host range for subnet `10.192.0.0/11`:
- First host: `10.192.0.1`
- Last host:  `10.223.255.254`
- Broadcast:  `10.223.255.255`
- Next network: `10.224.0.0/11`

---

### Example 2 – Need >300 subnets AND ≥20,000 hosts each

**Requirement**

- Starting network: `10.0.0.0/8`
- Need **at least 300 equal-size subnets**
- Each subnet must support **≥20,000 hosts**

**Step 1 – Subnets**

- Number of subnet bits (borrowed bits) must satisfy:  
  2ⁿ ≥ 300 → n = 9 (2⁹ = 512)
- So we borrow **9 bits** from the host portion:
  - Original prefix: /8  
  - New prefix: **/17** (8 network bits + 9 borrowed bits)
  - New mask: **255.255.128.0**

**Step 2 – Hosts per subnet**

- Host bits = 32 − 17 = **15 host bits**
- Hosts: 2¹⁵ = 32,768 total − 2 = **32,766 usable hosts**
- This satisfies the ≥20,000 requirement.

**Step 3 – Magic number & networks**

- Borrowed bits cross into the **3rd octet**.
- Last borrowed 1 is the **128’s place** in 3rd octet → magic number **128**.
- Subnets go up by:
  - Every value 0–255 in **2nd octet**, and
  - **+128 in 3rd octet**.

Pattern of /17 subnets (partial):

- 10.0.0.0/17
- 10.0.128.0/17
- 10.1.0.0/17
- 10.1.128.0/17  
- …  
- 10.255.0.0/17
- 10.255.128.0/17 (last)

// Total = 512 subnets, each with 32,766 usable hosts.

---

### Key Takeaways – Magic Number Across Multiple Octets

1. **Find where subnetting happens** (which octet has mixed 1s and 0s).
2. In that octet:
   - Convert to binary.
   - Find the **right-most 1**.
   - The place value (128, 64, 32, 16, 8, 4, 2, 1) is the **magic number**.
3. Networks **increase by the magic number in that octet**, while earlier octets run through all their possible values.

---

## 11.6.5 – Activity: Calculate the Subnet Mask

Given: Subnet mask in decimal → fill in:

1. Binary for each octet.
2. Prefix notation `/x` (count of 1s).

### Example from the screenshot

**Subnet mask:** `255.255.255.0`

- Binary:

  - 255 → `11111111`
  - 255 → `11111111`
  - 255 → `11111111`
  - 0   → `00000000`

- So:

  | Octet | Decimal | Binary     |
  |-------|---------|-----------|
  | 1     | 255     | 11111111  |
  | 2     | 255     | 11111111  |
  | 3     | 255     | 11111111  |
  | 4     | 0       | 00000000  |

- **Prefix notation:** count the 1s → 8 + 8 + 8 + 0 = **/24**

> General rule:  
> 255 = 11111111  
> 254 = 11111110  
> 252 = 11111100  
> 248 = 11111000  
> 240 = 11110000  
> 224 = 11100000  
> 192 = 11000000  
> 128 = 10000000  

Use this to quickly map decimal ↔ binary ↔ prefix.

---

## 11.6.6 – Lab Overview: Calculate IPv4 Subnets

*(No fixed answers here – the lab generates a scenario.)*

Typical steps:

1. **Read the addressing requirements**
   - Number of **subnets** needed.
   - Number of **hosts per subnet**.
2. **Choose the prefix**
   - For subnets: 2ⁿ ≥ required subnets.
   - For hosts: 2ʰ − 2 ≥ required hosts.
3. **Calculate**
   - New prefix and subnet mask.
   - Magic number (step size).
   - List:
     - Network address.
     - First & last usable host.
     - Broadcast address.
4. **Apply addresses** to the topology (routers, switches, PCs).

This lab is pure practice for everything in 11.5–11.6.

---

## 11.7 Subnet to Meet Requirements

### 11.7.1 Private vs Public IPv4 Address Space

- **Intranet**
  - Internal company network.
  - Uses **private IPv4 addresses** (e.g. 10.0.0.0/8).
  - Private ranges (RFC1918):
    - 10.0.0.0 – 10.255.255.255 (/8)
    - 172.16.0.0 – 172.31.255.255 (/12)
    - 192.168.0.0 – 192.168.255.255 (/16)
- **DMZ (Demilitarized Zone)**
  - Hosts **public-facing services** (web, mail, DNS…).
  - Uses **public IPv4 addresses**.
- 10.0.0.0/8 example:
  - Can be subnetted with many different prefixes: /16, /24, /18, /20…
  - /16 → 256 subnets with **65,534 hosts** each.  
  - /24 → 65,536 subnets with **254 hosts** each.

> Key idea: pick **bigger prefixes (/16, /18, /20)** when you need **fewer, larger subnets**; pick **smaller prefixes (/24, /25, /26, …)** when you want **many, smaller subnets**.

---

### 11.7.2 Minimize Unused Hosts & Maximize Subnets

You usually have **two constraints**:

1. **Hosts per subnet** (largest LAN size).
2. **Number of subnets** needed.

For a /24 network (256 total addresses):

| Prefix | Mask            | # of Subnets | Usable Hosts/Subnet |
|--------|-----------------|--------------|----------------------|
| /25    | 255.255.255.128 | 2            | 126                  |
| /26    | 255.255.255.192 | 4            | 62                   |
| /27    | 255.255.255.224 | 8            | 30                   |
| /28    | 255.255.255.240 | 16           | 14                   |
| /29    | 255.255.255.248 | 32           | 6                    |
| /30    | 255.255.255.252 | 64           | 2                    |

Formulas:

- **Hosts per subnet**: `2^h − 2` (h = host bits).
- **Subnets** from a given block: `2^s` (s = borrowed subnet bits).

> Design rule: choose **the smallest host size that still fits your largest LAN** to reduce wasted addresses.

---

### 11.7.3 Example – Efficient IPv4 Subnetting (172.16.0.0/22)

Given:

- Network: **172.16.0.0/22**
- /22 → 10 host bits → `2^10 − 2 = 1,022` hosts total.
- Enterprise needs **10 subnets** (DMZ + 4 branches + router links etc.).
- **Largest subnet** needs **40 hosts**.

#### 1. Determine host bits (h)

Need `2^h − 2 ≥ 40`:

- `2^5 − 2 = 30` ❌ (too small)
- `2^6 − 2 = 62` ✅

So **h = 6** host bits.

New prefix: `32 − 6 = /26`  
New mask: **255.255.255.192**

Each `/26` gives:

- **62 usable hosts** (enough for the 40-host site).
- **4 subnet bits** borrowed (22 → 26), so `2^4 = 16` subnets total.

Enough to cover **10 required subnets**, with room for growth.

The diagrams show example allocations like:

- Corporate HQ: **172.16.0.64/26** (40 hosts)
- Branch 1: **172.16.0.192/26** (25 hosts)
- Branch 2: **172.16.1.64/26** (30 hosts)
- Branch 3: **172.16.1.192/26** (10 hosts)
- Branch 4: **172.16.2.64/26** (15 hosts)
- Router-to-ISP links: other /26 ranges from the same /22

> Core idea:  
> 1) **Size subnets for the biggest LAN**,  
> 2) **Borrow enough bits to create enough subnets**,  
> 3) Then assign specific /26 blocks to each site.

---

### 11.7.4 Activity – Determine the Number of Bits to Borrow

Activity idea: For each **“Hosts Needed”** value, you must find:

1. **Host bits (h)** such that `2^h − 2 ≥ hosts_needed`.
2. **Prefix**: `prefix = 32 − h`.
3. **Mask (binary)**: `prefix` ones followed by `h` zeros.
4. **Mask (decimal)**: convert each 8-bit group to decimal.

**Generic method (use for each row):**

1. Solve `2^h − 2 ≥ N` for `h`.
2. Example for **250 hosts**:
   - Try `h = 8` → `2^8 − 2 = 254` ✅
   - So prefix `/24` (32 − 8).
   - Mask: `255.255.255.0` (already shown in table).
3. Convert remaining host counts the same way.

> I can’t fill Cisco’s whole activity table line-by-line for you, but if you’d like, we can walk through any **specific row step-by-step** until you’re comfortable doing them all.

---

### 11.7.5 Packet Tracer – Subnetting Scenario (192.168.100.0/24)

**Scenario summary (from the PDF):**

- Given network: **192.168.100.0/24**.
- Topology: R1, R2, four LANs (each with switch + PCs) and one WAN link.
- Each LAN needs **≥ 25 addresses** (hosts + switch + router interface).
- The **R1–R2 serial link** needs **2 addresses** (one per end). :contentReference[oaicite:0]{index=0}  

**Design steps you’re expected to do:**

1. **Count required subnets**
   - 4 LANs + 1 WAN = **5 subnets** minimum.
2. **Choose number of bits to borrow (s)**
   - Must give at least 5 subnets → `2^s ≥ 5`.
   - Work out new prefix `/24 + s` and host bits `h = 8 − s`.
   - Check: `2^h − 2 ≥ 25` for the LANs.
3. **List all subnets of 192.168.100.0** with that prefix:
   - For each subnet: **Subnet address**, **first host**, **last host**, **broadcast**.
4. **Assign subnets**
   - Subnet 0 → R1 G0/0 LAN  
   - Subnet 1 → R1 G0/1 LAN  
   - Subnet 2 → R2 G0/0 LAN  
   - Subnet 3 → R2 G0/1 LAN  
   - Subnet 4 → R1–R2 link
5. **Fill the addressing table**
   - First usable IP on each LAN → router interface.
   - Second usable IP → switch VLAN1.
   - Last usable IP → PC.
   - WAN link: first usable → R1 S0/0/0, last usable → R2 S0/0/0.

> Again, I won’t type the full answer key for that Packet Tracer lab, but if you tell me **what prefix you chose**, I can help you verify your subnet list and one or two sample device addresses.

---

## 11.8 VLSM (Variable Length Subnet Mask)

### 11.8.1 VLSM Basics (Video Transcript)

**Big idea:**  
With VLSM, **subnets do NOT all have to be the same size**, as long as their **address ranges don’t overlap**.

Key points:

1. Start with a base network, e.g. **192.168.1.0/24**.
2. First, subnet it into **equal blocks** (e.g. four /26s: networks 0, 64, 128, 192).
3. Then **take one of those /26 subnets** and *subdivide it further*:
   - Example: split **192.168.1.192/26** into two **/27** subnets.
   - Address range 192–255 is now:
     - 192.168.1.192/27 → 192–223 (32 addresses, 30 usable)
     - 192.168.1.224/27 → 224–255 (32 addresses, 30 usable)
4. You now have:
   - Three /26 subnets (0, 64, 128),
   - Two /27 subnets (192 and 224).
   - Total = **5 subnets of different sizes**.

Rules:

- **No overlap**: smaller subnets must stay completely inside the block they came from.
- **Work from largest → smallest**:
  - Design big-host networks first with larger prefixes (/24, /25…).
  - Then carve smaller blocks (/27, /28…) out of remaining address space.
- VLSM lets you escape the “all subnets must be power-of-two equal size” limitation and match subnet sizes to **real host requirements**.

---

### Quick VLSM Design Recipe

1. List all required subnets with their **host counts**.
2. Sort them **from largest to smallest**.
3. For each requirement:
   - Choose the **smallest prefix** whose host capacity `2^h − 2` meets the host count.
   - Allocate the next free block of addresses with that prefix.
4. Make sure each new block starts at the **next network boundary** for its prefix.

Example:

- Needs:
  - A: 60 hosts → /26 (62 usable)
  - B: 30 hosts → /27 (30 usable)
  - C: 10 hosts → /28 (14 usable)
- Start with `192.168.10.0/24`:
  - A: `192.168.10.0/26`
  - B: `192.168.10.64/27`
  - C: `192.168.10.96/28`
  - Remaining space can be further subnetted as needed.

---

## 11.8.2 VLSM Example – 172.16.0.0/23

### Problem statement

Given the **base network** `172.16.0.0/23`, design subnets to satisfy:

- 1 × subnet for **200 hosts**
- 1 × subnet for **100 hosts**
- 1 × subnet for **50 hosts**
- 1 × subnet for **25 hosts**
- 1 × subnet for **10 hosts**
- 4 × point-to-point networks for **2 hosts** each

We must:

- Verify the base network has enough addresses.
- Use **VLSM** (variable length subnet masks) – i.e. create **unequal-size** subnets.
- Ensure **no subnet ranges overlap**.

---

### Step 1 – Check total address space

Base: `172.16.0.0/23`

- Prefix `/23` → mask `255.255.254.0`
- Host bits: `32 – 23 = 9`
- Total addresses: `2^9 = 512`

The `/23` covers:

- First address: `172.16.0.0`
- Last address:  `172.16.1.255`

So our design must fit **512 total addresses**.

---

### Step 2 – Convert host requirements to block sizes

For each required subnet, convert host requirement → **block size** = nearest power of 2 ≥ (hosts + 2).

Formula:

- Hosts per subnet = `2^h – 2` (where `h` = host bits).
- So block size = `2^h`.

| Required usable hosts | Smallest block (addresses) | Prefix | Comments                               |
|-----------------------|----------------------------|--------|----------------------------------------|
| 200                   | 256                        | /24    | 2^8 = 256 → 254 usable                 |
| 100                   | 128                        | /25    | 2^7 = 128 → 126 usable                 |
| 50                    | 64                         | /26    | 2^6 = 64 → 62 usable                   |
| 25                    | 32                         | /27    | 2^5 = 32 → 30 usable                   |
| 10                    | 16                         | /28    | 2^4 = 16 → 14 usable                   |
| 4 × p2p links         | 4 each                     | /30    | 2^2 = 4 → 2 usable per link            |

Total addresses needed:

`256 + 128 + 64 + 32 + 16 + (4 × 4) = 512`

> ✅ Exactly matches the 512 addresses in `172.16.0.0/23`. The design is feasible.

---

### Step 3 – VLSM subdivision (largest → smallest)

We always work from **largest block → smallest block**, cutting up whatever space remains.

#### 3.1 Start from the base network

```text
172.16.0.0/23  (512 addresses, 0.0 – 1.255)
```

#### 3.2 Split `/23` into two `/24` (256-address) subnets

Borrow one more network bit → `/24`.

- `172.16.0.0/24`  → **256-address block** (0.0 – 0.255)  
- `172.16.1.0/24`  → 256-address block (1.0 – 1.255)

Use them as:

- `172.16.0.0/24` → **200-host subnet**
- `172.16.1.0/24` will be subdivided.

#### 3.3 Split `172.16.1.0/24` into two `/25` (128-address) subnets

Borrow one host bit in 4th octet → `/25` (magic number = 128).

- `172.16.1.0/25`     (1.0 – 1.127)  
- `172.16.1.128/25`   (1.128 – 1.255)

Use them as:

- `172.16.1.0/25` → **100-host subnet**
- `172.16.1.128/25` will be subdivided.

#### 3.4 Split `172.16.1.128/25` into two `/26` (64-address) subnets

- `172.16.1.128/26`   (1.128 – 1.191)  
- `172.16.1.192/26`   (1.192 – 1.255)

Use them as:

- `172.16.1.128/26` → **50-host subnet**
- `172.16.1.192/26` will be subdivided.

#### 3.5 Split `172.16.1.192/26` into two `/27` (32-address) subnets

- `172.16.1.192/27`   (1.192 – 1.223)  
- `172.16.1.224/27`   (1.224 – 1.255)

Use them as:

- `172.16.1.192/27` → **25-host subnet**
- `172.16.1.224/27` will be subdivided.

#### 3.6 Split `172.16.1.224/27` into two `/28` (16-address) subnets

- `172.16.1.224/28`   (1.224 – 1.239)  
- `172.16.1.240/28`   (1.240 – 1.255)

Use them as:

- `172.16.1.224/28` → **10-host subnet**
- `172.16.1.240/28` will be subdivided.

#### 3.7 Split `172.16.1.240/28` into four `/30` (4-address) subnets

- `172.16.1.240/30`   (1.240 – 1.243) → p2p #1  
- `172.16.1.244/30`   (1.244 – 1.247) → p2p #2  
- `172.16.1.248/30`   (1.248 – 1.251) → p2p #3  
- `172.16.1.252/30`   (1.252 – 1.255) → p2p #4  

Each `/30` has 2 usable host addresses.

> ✔ At every step, the **subnet boundaries align**, and each new subnet starts immediately after the previous one. No overlapping ranges.

---

### Step 4 – Final VLSM plan

> Reminder: “Size” below = total addresses; **usable hosts = size – 2**.

| Purpose                    | Network                | Prefix | Address range (network → broadcast)       | Size | Usable hosts |
|---------------------------|------------------------|--------|-------------------------------------------|------|--------------|
| 200-host LAN              | `172.16.0.0/24`        | /24    | 172.16.0.0 – 172.16.0.255                 | 256  | 254          |
| 100-host LAN              | `172.16.1.0/25`        | /25    | 172.16.1.0 – 172.16.1.127                 | 128  | 126          |
| 50-host LAN               | `172.16.1.128/26`      | /26    | 172.16.1.128 – 172.16.1.191               | 64   | 62           |
| 25-host LAN               | `172.16.1.192/27`      | /27    | 172.16.1.192 – 172.16.1.223               | 32   | 30           |
| 10-host LAN               | `172.16.1.224/28`      | /28    | 172.16.1.224 – 172.16.1.239               | 16   | 14           |
| p2p link #1               | `172.16.1.240/30`      | /30    | 172.16.1.240 – 172.16.1.243               | 4    | 2            |
| p2p link #2               | `172.16.1.244/30`      | /30    | 172.16.1.244 – 172.16.1.247               | 4    | 2            |
| p2p link #3               | `172.16.1.248/30`      | /30    | 172.16.1.248 – 172.16.1.251               | 4    | 2            |
| p2p link #4               | `172.16.1.252/30`      | /30    | 172.16.1.252 – 172.16.1.255               | 4    | 2            |

**Key idea:** VLSM lets us tailor subnet sizes exactly to what each part of the network needs, while still staying inside the original `/23` address space.

---

## 11.8.3 IPv4 Address Conservation (Traditional Subnetting)

### Topology & requirements

Scenario: a simple 4-building campus, plus WAN links:

- **Buildings / LANs**
  - Building A – 25 hosts
  - Building B – 20 hosts
  - Building C – 15 hosts
  - Building D – 28 hosts
- **Router-to-router links**
  - R1–R2 – 2 hosts
  - R2–R3 – 2 hosts
  - R3–R4 – 2 hosts

Base network: `192.168.20.0/24`.

We need **7 subnets** in total: 4 LANs + 3 WAN links.

---

### Basic /27 subnet scheme

Using **traditional subnetting** (single prefix for all subnets):

1. Need at least 7 subnets → borrow 3 bits: `2^3 = 8` subnets.
2. Remaining host bits: `h = 5` → hosts per subnet:

   ```text
   Hosts = 2^5 – 2 = 32 – 2 = 30 usable hosts/subnet
   ```

So we use a `/27` mask:

- Mask: `255.255.255.224`
- Block size: `32` addresses per subnet (30 usable).

**Subnets created from 192.168.20.0/24 with /27:**

| Subnet index | Network address    | Host range                           | Broadcast         | Intended use              |
|--------------|--------------------|--------------------------------------|-------------------|---------------------------|
| 0            | 192.168.20.0/27    | 192.168.20.1 – 192.168.20.30         | 192.168.20.31     | Building A (25 hosts)     |
| 1            | 192.168.20.32/27   | 192.168.20.33 – 192.168.20.62        | 192.168.20.63     | Building B (20 hosts)     |
| 2            | 192.168.20.64/27   | 192.168.20.65 – 192.168.20.94        | 192.168.20.95     | Building C (15 hosts)     |
| 3            | 192.168.20.96/27   | 192.168.20.97 – 192.168.20.126       | 192.168.20.127    | Building D (28 hosts)     |
| 4            | 192.168.20.128/27  | 192.168.20.129 – 192.168.20.158      | 192.168.20.159    | WAN #1 (R1–R2)            |
| 5            | 192.168.20.160/27  | 192.168.20.161 – 192.168.20.190      | 192.168.20.191    | WAN #2 (R2–R3)            |
| 6            | 192.168.20.192/27  | 192.168.20.193 – 192.168.20.222      | 192.168.20.223    | WAN #3 (R3–R4)            |
| 7            | 192.168.20.224/27  | 192.168.20.225 – 192.168.20.254      | 192.168.20.255    | Unused / Available        |

> This meets the host needs of all LANs and WANs, but is **very wasteful** on the WAN links.

---

### Wasted addresses on WAN links

For each WAN link:

- Needed: **2 usable hosts**.
- Provided by `/27`: **30 usable hosts**.
- Waste per WAN subnet: `30 – 2 = 28` unused host addresses.

There are 3 WAN subnets:

```text
28 wasted addresses/subnet × 3 WAN subnets = 84 unused addresses
```

This is exactly what VLSM is designed to fix – we’ll re-use one of the /27 subnets and split it into /30s.

---

## 11.8.4 VLSM – Subnetting a Subnet

### Step 1 – Equal /27 subnets

We start with the same base network: `192.168.20.0/24`.

Create 8 × `/27` subnets as before (0–7). The LANs keep their `/27` masks:

- Buildings A–D: `192.168.20.0/27`, `.32/27`, `.64/27`, `.96/27`.

Subnets 4–7 are available. We choose **Subnet 7** (`192.168.20.224/27`) to be further subnetted for WAN links.

> This is the “subnet a subnet” idea: VLSM applies *again* inside subnet 7.

---

### Step 2 – Subnetting subnet 7 into /30 WAN links

Subnet 7 details:

- `192.168.20.224/27`
- Host bits before VLSM: 5
- We need subnets for point-to-point links → each 2 hosts → `/30` (2 host bits).

So we **borrow 3 more bits** inside subnet 7:

- Original inside-subnet host bits: 5  
- Borrow 3 → subnet bits = 3  
- Remaining host bits: 2 (`2^2 – 2 = 2 usable hosts/subnet`).

Subnet 7 (`192.168.20.224–255`) is split into **8 × /30** WAN subnets:

| Index | Network /30          | Host range                   | Broadcast         |
|-------|----------------------|------------------------------|-------------------|
| 7:0   | 192.168.20.224/30    | 192.168.20.225 – .226        | 192.168.20.227    |
| 7:1   | 192.168.20.228/30    | 192.168.20.229 – .230        | 192.168.20.231    |
| 7:2   | 192.168.20.232/30    | 192.168.20.233 – .234        | 192.168.20.235    |
| 7:3   | 192.168.20.236/30    | 192.168.20.237 – .238        | 192.168.20.239    |
| 7:4   | 192.168.20.240/30    | 192.168.20.241 – .242        | 192.168.20.243    |
| 7:5   | 192.168.20.244/30    | 192.168.20.245 – .246        | 192.168.20.247    |
| 7:6   | 192.168.20.248/30    | 192.168.20.249 – .250        | 192.168.20.251    |
| 7:7   | 192.168.20.252/30    | 192.168.20.253 – .254        | 192.168.20.255    |

Assign three of these to WAN links (as the figure shows):

- **R1–R2:** `192.168.20.224/30`  
- **R2–R3:** `192.168.20.228/30`  
- **R3–R4:** `192.168.20.232/30`  

The remaining `/30` subnets (7:3–7:7) are reserved for future WAN links.

---

### Resulting VLSM topology

- LANs:

  - Building A → `192.168.20.0/27`
  - Building B → `192.168.20.32/27`
  - Building C → `192.168.20.64/27`
  - Building D → `192.168.20.96/27`

- WANs (point-to-point):

  - R1–R2 → `192.168.20.224/30`  
  - R2–R3 → `192.168.20.228/30`  
  - R3–R4 → `192.168.20.232/30`

**Advantages vs. basic /27 scheme:**
- Almost no wasted host addresses on WAN links.
- Still uses the single `192.168.20.0/24` address block.
- Leaves several spare `/30` subnets for growth.

---

## 11.8.5 VLSM Topology Address Assignment

Using the scheme above, Cisco shows a table assigning specific **default gateway addresses** on each router and the range of host addresses for each subnet.

### LAN subnet details

| LAN / Building | Network address     | Host range (usable)                      | Default gateway (router LAN interface) |
|----------------|---------------------|------------------------------------------|----------------------------------------|
| Building A     | 192.168.20.0/27     | 192.168.20.1 – 192.168.20.30             | 192.168.20.1/27                        |
| Building B     | 192.168.20.32/27    | 192.168.20.33 – 192.168.20.62            | 192.168.20.33/27                       |
| Building C     | 192.168.20.64/27    | 192.168.20.65 – 192.168.20.94            | 192.168.20.65/27                       |
| Building D     | 192.168.20.96/27    | 192.168.20.97 – 192.168.20.126           | 192.168.20.97/27                       |

> Pattern: **first usable IP** in each LAN subnet is used as the default gateway.

### WAN subnet details

| WAN link | Network /30           | Usable hosts                      |
|----------|-----------------------|-----------------------------------|
| R1–R2    | 192.168.20.224/30     | 192.168.20.225 – 192.168.20.226  |
| R2–R3    | 192.168.20.228/30     | 192.168.20.229 – 192.168.20.230  |
| R3–R4    | 192.168.20.232/30     | 192.168.20.233 – 192.168.20.234  |

(Exactly which IP is assigned to which interface is design-specific, but typically one end takes the first usable, the other takes the second.)

---

## 11.8.6 VLSM Practice – 192.168.5.0/24

There are two tables in the interactive activity.

### Table 1 – Regular /26 subnetting (50 users)

Base: `192.168.5.0/24`  
Requirement: 50 users per subnet.

1. Find block size: we need ≥ 52 addresses (50 hosts + network + broadcast).  
   - `2^5 = 32` → not enough  
   - `2^6 = 64` → ✅ enough → **/26**

2. /26 details:
   - Prefix: `/26`  
   - Mask: `255.255.255.192`  
   - Block size: 64 addresses, 62 usable.

**First table answers (what the activity expects you to click):**

| Row description                     | Correct value                           |
|------------------------------------|-----------------------------------------|
| New subnet mask (decimal)          | `255.255.255.192`                       |
| First prefix notation              | `/26`                                   |
| First full subnet range            | `192.168.5.0 – 192.168.5.63`            |
| Second full subnet range           | `192.168.5.64 – 192.168.5.127`          |
| Last full subnet range (4th /26)   | `192.168.5.192 – 192.168.5.255`         |

> The activity then tells you: **Use the second full subnet range (`192.168.5.64–127`) and apply VLSM to make 20-user subnets.**

---

### Table 2 – VLSM /27 subnetting inside one /26

Now we take the **second /26** from Table 1:

- Address space: `192.168.5.64 – 192.168.5.127`  
- Network: `192.168.5.64/26`

Requirement: **20 users per subnet** inside this range.

1. Needed block size:
   - Hosts required: 20 → 20 + 2 = 22  
   - Next power of 2: `2^5 = 32` → `/27`

2. /27 details:
   - Prefix: `/27`  
   - Mask: `255.255.255.224`  
   - Block size: 32 addresses (30 usable).

`192.168.5.64/26` can be split into **two /27 subnets**:

- First /27: `192.168.5.64 – 192.168.5.95`  
- Second /27: `192.168.5.96 – 192.168.5.127`

**Second table answers:**

| Row description                              | Correct value                           |
|---------------------------------------------|-----------------------------------------|
| Second full subnet range (/26 from Table 1) | `192.168.5.64 – 192.168.5.127`          |
| New VLSM subnet mask (decimal)              | `255.255.255.224`                       |
| VLSM prefix notation                        | `/27`                                   |
| First full VLSM subnet range                | `192.168.5.64 – 192.168.5.95`           |
| Last full VLSM subnet range                 | `192.168.5.96 – 192.168.5.127`          |

---

## Quick VLSM Checklist

When solving exam or lab problems:

1. **List requirements**  
   - Number of subnets and required hosts per subnet.

2. **Convert hosts → block sizes**  
   - For each requirement, find smallest `2^h` that satisfies `2^h – 2 ≥ hosts`.  
   - Sort from **largest block → smallest block**.

3. **Check base network capacity**  
   - Compute total addresses in base network.  
   - Sum all required block sizes → must be ≤ total addresses.

4. **Start from the base network**  
   - Place the **largest block** at the start of the address range.  
   - Move to the next free address and place the next-largest block, and so on.

5. **Track everything in a table**  
   - For each subnet write: `Network / Prefix`, `Mask`, `Range`, `Usable hosts`, `Purpose`.

6. **Verify no overlap**  
   - Each subnet’s range must end exactly one address before the next subnet’s network address.

7. **For WAN links**  
   - Prefer `/30` (2 usable hosts). `/31` is used only in more advanced designs.

---

### Recruiter-facing summary

This note shows that I can:

- Design **VLSM-based IPv4 addressing schemes** for complex requirements.
- Calculate **host requirements, block sizes, and prefix lengths** quickly.
- Apply both **traditional subnetting** and **variable-length subnet masks** to conserve address space.
- Document subnet designs in a clear, structured way that can be used for implementation or review.

---

## 11.9.1 IPv4 Network Address Planning

### Why plan before you subnet?

Before touching a calculator, a network admin should know:

- **How many sites / segments** exist (HQ, branches, DMZ, WAN links…)
- **How many hosts per segment** (and how much growth to keep in reserve)
- **Which parts use private IPv4** (intranet) and which need **public IPv4** (DMZ, Internet‑facing stuff)
- **Which devices live in each segment** (endpoints, servers, infrastructure, management, etc.)

A good IPv4 plan:

- Avoids re‑addressing later.
- Makes routing & documentation easy.
- Supports growth (extra hosts + extra subnets).

> Recruiter angle: “I don’t just calculate /27s, I start from business requirements and design an address plan that can grow.”

---

### Intranet vs DMZ

Think in **two major zones**:

- **Intranet (internal)**  
  - Uses **private IPv4** (e.g. 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16).  
  - Main focus: enough addresses for internal users + servers.  
  - Address conservation is usually *less* critical because private space is large.

- **DMZ (perimeter / public‑facing)**  
  - Hosts resources visible from the Internet (web, mail, VPN, APIs…).  
  - Uses **public IPv4** allocated by the ISP or provider.  
  - Public space is **scarce**, so this is where **address conservation really matters**.  
  - Often uses **VLSM** to cut the public block into right‑sized pieces.

---

### Typical planning workflow

1. **Network requirements study**
   - List sites: HQ, branches, data‑centre, DMZ, WAN links, management network, etc.
   - For each: estimate **current hosts** and **future growth** (e.g. 40 now, 60 later).
   - Decide which segments need **public** vs **private** addresses.

2. **Choose base networks**
   - For the intranet, pick a private block that is big enough  
     – e.g. `10.0.0.0/16` for a small campus, `10.0.0.0/8` for an ISP‑style provider.
   - For the DMZ, note the public block from the ISP (example: `172.16.0.0/22` in the module).

3. **Decide subnet sizes**
   - For each segment, choose a prefix where  
     `2^(host_bits) − 2 ≥ required_hosts`.
   - Reserve a bit of growth (for example, design for 50 hosts if you currently need 40).

4. **Apply VLSM**
   - Start with **largest subnets** first (biggest host requirement).  
   - Carve the original block into subnets of unequal size.  
   - Make sure **ranges don’t overlap** and leave some spare subnets for future use.

5. **Document everything**
   - For each subnet record:
     - Network address & prefix
     - Usable host range
     - Broadcast address
     - Purpose / location (e.g. *“Branch2 WLAN”, “DMZ Web Servers”*)
   - Keep this in a design doc / Git repo (perfect for recruiters).

---

## 11.9.2 Device Address Assignment

Inside each subnet, not every device is treated the same. The module divides devices into roles:

### End‑user clients

- Use **dynamic addressing (DHCP)** almost everywhere.
- DHCP:
  - Reduces manual work for IT.
  - Avoids typos and IP conflicts.
  - Makes it easy to move clients between subnets.
- When you change your addressing scheme, you often:
  - Update the **DHCP scope** (network, mask, default gateway, DNS).
  - Let clients renew leases (reboot, `ipconfig /renew`, etc).

**Design habit:** Reserve a **DHCP pool range** for clients (e.g. `.50–.200`) and keep the low / high addresses for infrastructure.

---

### Servers and peripherals (internal)

Examples: file servers, printers, VoIP phones, security cameras, Wi‑Fi controllers.

- Typically use **static IPv4** addresses.
- Use a **consistent numbering convention**, e.g.:
  - `x.x.x.10–19`  — routers / firewalls  
  - `x.x.x.20–29`  — switches / APs  
  - `x.x.x.30–49`  — servers / storage  
  - `x.x.x.50–200` — DHCP clients  
- Document these ranges so other admins can immediately spot what a given address means.

---

### Publicly accessible servers (Internet‑facing)

Examples: public web server, mail server, VPN gateway.

- Need **public IPv4 addresses** reachable from the Internet.
- Commonly:
  - Server has a **private address** inside the DMZ.
  - Firewall / edge router uses **NAT** to map public ↔ private.
- Some organizations expose internal services to remote workers through:
  - **VPN** into the intranet.
  - Or reverse‑proxy / load‑balancer in the DMZ.

> Design rule: minimize the number of hosts that hold public addresses; put them in a **DMZ subnet** with tight firewall rules.

---

### Intermediary & management devices

**Intermediary devices** – routers, L3 switches, firewalls, IPS, management boxes.

- Use **static addresses** for:
  - Routing stability.
  - Monitoring, logging, SNMP, SSH, out‑of‑band access.
- Often follow a pattern like:
  - “lowest usable IP = default gateway”
  - “highest usable IP = default gateway”
  - or a dedicated range like `/30` WAN links for point‑to‑point router connections.

**Gateway interfaces**

- Each subnet needs a **default gateway** (usually the router or L3 switch).
- That interface IP is part of the subnet and is used by hosts as their route out of the local network.

---

### Design pattern for an addressing scheme (per subnet)

For each subnet in your plan, decide:

1. **Default gateway IP**  
   - e.g. first usable (`.1`) or last usable (`.254`).
2. **Infrastructure range**  
   - routers, firewalls, L3 switches, AP controllers, etc.
3. **Server / static device range**  
   - servers, printers, key appliances.
4. **DHCP pool**  
   - clients and transient devices.
5. **Reserved / future use**  
   - a small chunk at the end to avoid re‑addressing when growth happens.

You can present this as a simple table in your portfolio – recruiters love seeing clear patterns.

---

## 11.9.3 Packet Tracer – VLSM Design & Implementation Practice

**Goal:** given a **/24 network** and a topology with multiple LANs + router links, you:

1. Design a **VLSM addressing scheme** that meets host requirements.
2. Fill in an **addressing table** for each subnet and interface.
3. Configure all devices in Packet Tracer.
4. Verify connectivity with `ping` and basic show commands.

> I’m deliberately not reproducing Cisco’s official answer table here (it’s part of an assessed activity). Instead this section focuses on the **method**, so you can solve any similar lab yourself.

### High‑level lab workflow

1. **Read the topology & host requirements**
   - For each LAN and WAN link, write down `required_hosts`.
   - Include: user VLANs, server VLANs, point‑to‑point router links (2 hosts each), management networks, etc.

2. **Sort by size (largest to smallest)**
   - Example: `60, 30, 25, 10, 2, 2, 2…`
   - This is crucial for VLSM: you carve the address space starting with the biggest chunks.

3. **For each requirement, pick a prefix length**

Use the rule `2^(host_bits) − 2 ≥ required_hosts`.

Shortcut table (IPv4):

| Needed hosts | Host bits (h) | Prefix | Usable hosts |
|--------------|---------------|--------|--------------|
| 2            | 2             | /30    | 2            |
| 6            | 3             | /29    | 6            |
| 14           | 4             | /28    | 14           |
| 30           | 5             | /27    | 30           |
| 62           | 6             | /26    | 62           |
| 126          | 7             | /25    | 126          |
| 254          | 8             | /24    | 254          |

4. **Carve ranges from the base /24**

Example (generic, not the lab’s exact numbers):

- Base network: `192.168.50.0/24`
- Largest subnet: 60 hosts → /26 → 62 usable  
  → assign `192.168.50.0/26` (hosts `.1–.62`, broadcast `.63`).
- Next: 30 hosts → /27 → `192.168.50.64/27` (hosts `.65–.94`, broadcast `.95`).
- Next: 25 hosts → /27 again → `192.168.50.96/27`.
- Four /30 WAN links → from remaining space, e.g. `192.168.50.224/30`, `192.168.50.228/30`, etc.

5. **Fill the addressing table**

For every subnet:

- Network address  
- First host / last host  
- Broadcast  
- Default gateway IP (pick first or last host).

6. **Configure devices**

On routers / L3 switches (IOS):

```text
interface g0/0
 ip address 192.168.50.1 255.255.255.192
 no shutdown

interface g0/1
 ip address 192.168.50.65 255.255.255.224
 no shutdown
```

On PCs:

- Set IP address, mask, default gateway manually **or**
- Point them to a DHCP server that uses the designed pool.

7. **Verify**

Key commands:

```text
show ip interface brief
show ip route
ping <remote-host>
traceroute <remote-host>
```

---

## 11.10.1 / 11.10.2 – VLSM Addressing Scheme Labs

There are two very similar activities:

- **11.10.1 Packet Tracer – Design and Implement a VLSM Addressing Scheme**  
- **11.10.2 Lab – Design and Implement a VLSM Addressing Scheme**  
  - Includes a “physical mode” Packet Tracer file where you also cable devices.

In both, you’re given a base network (for example `192.168.33.128/25`) and a topology with:

- A **branch router** with one or more LANs.
- At least one **router‑to‑router link**.
- Host requirements like “40‑host LAN” and “25‑host LAN”.

### Core objectives (for your CV / recruiter)

By completing these labs you can honestly say you:

- **Designed a full VLSM address plan** from a single starting network.
- **Documented subnets** in an addressing table (network, mask, range, gateway).
- **Configured routers, switches, and PCs** with static IPv4 addressing.
- **Verified end‑to‑end connectivity** and troubleshot addressing issues.

### Generic VLSM design algorithm (what the labs expect)

Use this as your mental checklist when doing *any* VLSM design:

1. **List all networks with required host counts.**
2. **Sort them from biggest to smallest.**
3. For each requirement:
   - Choose the **smallest prefix** that can hold that many hosts.
   - Allocate the **next free block** from the base network.
   - Record network / prefix / first host / last host / broadcast.
4. Reserve **/30 subnets** for point‑to‑point router links.
5. Assign **default gateways** on router interfaces.
6. Configure **DHCP scopes** if required (for user LANs).
7. Test with `ping` and `show ip route`.

### Sample practice scenario (original, not from NetAcad)

Base network: `192.168.40.0/24`  
Requirements:

- LAN‑A: 40 hosts  
- LAN‑B: 25 hosts  
- LAN‑C: 10 hosts  
- 3 × router links (2 hosts each)

Design (solution outline):

1. LAN‑A → /26 (62 usable) → `192.168.40.0/26`
2. LAN‑B → /27 (30 usable) → `192.168.40.64/27`
3. LAN‑C → /28 (14 usable) → `192.168.40.96/28`
4. Three /30s from the remaining space, e.g. `192.168.40.200/30`, `192.168.40.204/30`, `192.168.40.208/30`.

You can mirror this pattern when solving the official labs, just with **their** base network and host counts.

---

## Address Planning & VLSM – Quick Reference Tables

### Common prefix lengths

| Prefix | Mask              | Hosts / subnet (usable) |
|--------|-------------------|-------------------------|
| /24    | 255.255.255.0     | 254                     |
| /25    | 255.255.255.128   | 126                     |
| /26    | 255.255.255.192   | 62                      |
| /27    | 255.255.255.224   | 30                      |
| /28    | 255.255.255.240   | 14                      |
| /29    | 255.255.255.248   | 6                       |
| /30    | 255.255.255.252   | 2                       |

### Device roles vs addressing

| Device type                 | Typical address strategy              |
|-----------------------------|---------------------------------------|
| User PCs / laptops          | DHCP from local scope                 |
| IP phones / thin clients    | DHCP (sometimes with option fields)   |
| Servers (file, web, DB)     | Static IP, documented, monitored      |
| Printers / cameras          | Static IP or DHCP reservation         |
| Routers / L3 switches       | Static IP on each interface           |
| Firewalls / VPN gateways    | Static IP, often with public address  |
| WAN point‑to‑point links    | /30 subnets, static on both ends      |
| Management interfaces (OOB) | Dedicated management subnet, static   |

---

## Talking points for interviews / recruiters

When showcasing this module in a portfolio or interview, you can say:

- “I designed IPv4 addressing schemes using **structured design** and **VLSM** rather than just default /24s.”
- “I can read a **business topology diagram**, estimate host requirements, and propose a **scalable subnetting plan**.”
- “I understand the difference between **intranet** and **DMZ** subnets, and when to use **public vs private** IPv4.”
- “I know how to assign IP ranges by **device role** (gateways, servers, clients, WAN links) and document them clearly.”
- “I implemented my designs in **Cisco Packet Tracer**, configured routers & switches, and validated connectivity with core IOS commands.”

This cheat sheet plus your Packet Tracer files and GitHub repo give a complete story:  
you can **design**, **implement**, and **explain** IPv4 subnetting at a professional level.

---

## 11.10.3 What Did I Learn in This Module?

### 11.10.3.1 IPv4 Addressing Structure

- An IPv4 address is **32 bits**, split into:
  - **Network portion** – identifies the network.
  - **Host portion** – identifies a specific device on that network.
- A **subnet mask** (or prefix length, e.g. `/24`) marks which bits are network (1s) and which are host (0s).
- Every IPv4 network has:
  - **Network address** (all host bits = 0)
  - **Broadcast address** (all host bits = 1)
  - **Usable host range** (everything in between).
- Logical **AND** between IP address and subnet mask gives the **network address**.  
  > Exam note: If you can AND in binary, you can always find “which network does this IP belong to?” – very attractive to recruiters.

---

### 11.10.3.2 IPv4 Unicast, Broadcast, and Multicast

- **Unicast** – one-to-one. Packet addressed to a single host IP.
- **Broadcast** – one-to-all in the **same network**. Destination IP is the broadcast address for that subnet (host bits all 1s).
- **Multicast** – one-to-many. Sender transmits once to a **multicast group**; only hosts that joined that group receive it.  
- IPv4 multicast addresses live in the **224.0.0.0 – 239.255.255.255** range.

> Study note: be able to say, in one sentence each, how traffic is delivered for unicast vs broadcast vs multicast and when you’d use them.

---

### 11.10.3.3 Types of IPv4 Addresses

- **Public addresses**
  - Globally routed on the Internet.
  - Must be unique worldwide.
- **Private addresses** (RFC1918)
  - Used **inside organizations**, not routed on the public Internet.
  - Ranges: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Loopback** (typically `127.0.0.1/8`)
  - Used for local testing on the host itself.
- **Link-local / APIPA** (`169.254.0.0/16`)
  - Auto-assigned when no DHCP server is reachable.
- Address space allocation and global uniqueness are coordinated by IANA and the Regional Internet Registries (RIRs).

> Recruiter-friendly angle: showing that you distinguish *public vs private vs link-local vs loopback* proves you understand real networks, not just theory.

---

### 11.10.3.4 Network Segmentation

- In a flat Ethernet, **switches flood broadcasts** within the **same broadcast domain**.
- A very large broadcast domain:
  - Increases broadcast traffic.
  - Can hurt performance and stability.
- **Subnetting** creates **smaller broadcast domains (subnets)** which:
  - Limit broadcast scope.
  - Improve performance.
  - Allow logical segmentation by location, department, function, etc.

> Exam note: “Why subnet?” – to *control broadcast domains* and *organize addressing*.

---

### 11.10.3.5 Subnet an IPv4 Network

- Subnets are created by **borrowing bits from the host portion** and turning them into network bits.
- Key formulas:
  - Number of **subnets** = `2^s` where `s` = number of borrowed bits.
  - Number of **addresses per subnet** = `2^h` where `h` = remaining host bits.
  - Number of **usable hosts per subnet** = `2^h − 2` (network + broadcast not usable).
- More borrowed bits ⇒ **more subnets, fewer hosts per subnet**.  
  Fewer borrowed bits ⇒ **fewer subnets, more hosts per subnet**.

---

### 11.10.3.6 Subnet a /16 and a /8 Prefix

- Starting from **larger networks** like `/16` (Class B style) or `/8` (Class A style) gives **lots of host bits** to borrow.
- Example: `172.16.0.0/16`
  - 16 host bits initially.
  - Borrow 7 bits → `/23` mask → 9 host bits left → `2^9 = 512` addresses per subnet (510 usable).
- Example: `10.0.0.0/8`
  - 24 host bits initially.
  - Borrow 10 bits → `/18` mask → 14 host bits left → `2^14 = 16,384` addresses per subnet (16,382 usable).

> Study note: same rules, just borrowing in the **second** or **third octet** instead of only the fourth.

---

### 11.10.3.7 Subnet to Meet Requirements

- When designing, you balance:
  - **Number of subnets needed**.
  - **Hosts required** in the largest subnet.
- For **DMZ / public-facing** segments, public IPv4 addresses are scarce, so you must:
  - Minimize wasted addresses.
  - Often use smarter subnet schemes (like VLSM).
- Inside the **intranet** (private addressing), conservation is less critical but still important for tidy design.

---

### 11.10.3.8 Variable Length Subnet Masking (VLSM)

- Traditional subnetting: all subnets created from a network are **the same size**.
- **VLSM**:
  - Lets you create **subnets of different sizes** from the same address block.
  - You “subnet a subnet” multiple times, as long as address ranges don’t overlap.
- Design rule:
  1. Start with the **largest required subnet** (most hosts).
  2. Give it an appropriately sized block.
  3. Then subnet the remaining space for smaller and smaller subnets.

> Recruiter note: being comfortable describing VLSM and “largest-to-smallest” design shows you can actually design address plans, not just calculate exam problems.

---

### 11.10.3.9 Structured Design

- Good IPv4 design starts with a **plan**, not just random addressing.
- Consider:
  - **Where** you’ll use private vs public addresses (intranet vs DMZ).
  - How many **subnets** and **hosts** are required in each area.
  - Which devices get **static** IPs (routers, switches, servers, printers) vs **dynamic** via DHCP (end hosts).
  - Consistent **numbering patterns** for device types, locations, and gateway addresses.
- A structured plan makes:
  - Troubleshooting easier.
  - Documentation clearer.
  - Moves/adds/changes less painful.

---

## 11.10.4 Module Quiz – IPv4 Addressing (Answers + Explanations)

> These are written for both **study** and to show **recruiters** that you understand the *why*, not just the final number.

---

### Q1 – Prefix length for 255.255.255.224

**Question (paraphrased)**  
Which prefix length (`/x`) corresponds to the subnet mask `255.255.255.224`?

**Correct answer:** `/27`

**Why this is correct**

- Convert the last octet (224) to binary:  
  - 224 = `11100000`
- Full mask in binary:  
  `11111111.11111111.11111111.11100000`
- Count the number of leading 1s:
  - 8 (first octet)  
  - +8 (second)  
  - +8 (third)  
  - +3 (in `11100000`)  
  = **27 ones** → prefix `/27`.

> Quick trick: 224 in the last octet always means `/27`.

---

### Q2 – Usable hosts on a /26 subnet

**Question (paraphrased)**  
How many **valid host addresses** are available on an IPv4 subnet with a `/26` mask?

**Correct answer:** `62`

**Why this is correct**

1. IPv4 addresses are **32 bits** total.
2. `/26` means **26 bits** are network bits.  
   Remaining host bits: `32 − 26 = 6`.
3. Total addresses per subnet: `2^6 = 64`.
4. Subtract 2 reserved addresses:
   - 1 for the network address (all host bits 0)
   - 1 for the broadcast address (all host bits 1)  
   `64 − 2 = 62` **usable hosts**.

> Formula to remember: `Usable hosts = 2^(32 − prefix) − 2`.

---

### Q3 – Subnet mask when 5 host bits are available

**Question (paraphrased)**  
If a subnet is designed with **5 host bits**, which subnet mask should you use?

**Correct answer:** `255.255.255.224`

**Why this is correct**

1. Total bits = 32. Host bits = 5.  
   Network bits = `32 − 5 = 27` → `/27`.
2. For `/27`, first three octets are full 255 (24 bits).  
   We need 3 more network bits in the last octet:
   - `11100000` = 128 + 64 + 32 = **224**.
3. So the dotted-decimal mask is:
   - `255.255.255.224`.

> Invert the question: *host bits* ⇒ *network bits* ⇒ prefix ⇒ last-octet value.

---

### Q4 – Number of /26 subnets from a /24 network

**Question (paraphrased)**  
`192.168.10.0/24` is subnetted into `/26` networks.  
How many **equal-sized subnets** are created?

**Correct answer:** `4`

**Why this is correct**

1. Original prefix: `/24`  
   New prefix: `/26`
2. **Borrowed bits** = `26 − 24 = 2` bits from the host portion.
3. Number of subnets created when you borrow `s` bits = `2^s`:
   - `2^2 = 4` subnets.

> Another way: /24 has 256 addresses; /26 has 64 each; `256 ÷ 64 = 4` subnets – same result.

---

### Q5 – Dotted-decimal mask for /20

**Question (paraphrased)**  
Which subnet mask (dotted decimal) corresponds to prefix `/20`?

**Correct answer:** `255.255.240.0`

**Why this is correct**

1. `/20` = 20 network bits:
   - First 8 bits → `255`
   - Second 8 bits → `255`
   - Remaining 4 bits go into the **third octet**.
2. Third octet:
   - 4 leading 1s: `11110000`
   - Value = 128 + 64 + 32 + 16 = **240**.
3. Fourth octet is all host bits (0): `00000000` → `0`.

So the mask is **255.255.240.0**.

> Memory hook: `/20` is often “/16 plus 4 bits” → `255.255.240.0`.

---

### Q6 – Property of VLSM

**Question (paraphrased)**  
Which statement about **Variable Length Subnet Masking (VLSM)** is true?

**Correct answer:**  
> **The size of each subnet may be different, depending on requirements.**

**Why this is correct**

- VLSM allows you to:
  - Start with a given address block.
  - Create **different-sized subnets** from it (e.g. /24, /26, /30) by subnetting some subnets further.
- Subnets do **not** all have to be the same size, as long as their address ranges don’t overlap.
- Other options (“each subnet is the same size”, “subnets may only be subnetted once”, “bits are returned”) contradict the definition of VLSM.

> Study line to remember: *VLSM = variable sizes, largest-to-smallest, no overlapping ranges.*

---
# CCNA: Introduction to Networks – Module 11  
## IPv4 Addressing – Module Quiz (Questions 7–15) – Study Notes (2025)

Author: EchoLynx (Steffany Berretta)  
Path: *CCNA – Module 11: IPv4 Addressing*  
Scope: Official module quiz **questions 7–15** with correct answers and compact explanations for revision and recruiters.

---

## Q7 – Why does a Layer 3 device AND the destination IP with the subnet mask?

> **Question 7** – *Why does a Layer 3 device perform the ANDing process on a destination IP address and subnet mask?*  

**Correct answer:** ✅ **To identify the network address of the destination network**  

**Why this is correct**  
- A router (Layer 3 device) needs to know **which network** a packet is destined for.  
- It performs a bitwise **AND** between the destination IP and the subnet mask.  
- The result is the **network address** (e.g. `192.168.1.130 AND 255.255.255.0 = 192.168.1.0`).  
- The router then compares that network address to entries in its routing table to pick the correct outgoing interface.  

**Why the other options are wrong**  
- *Broadcast address*: calculated from network + all host bits set to 1, not from the AND itself.  
- *Faulty frames*: detected by Layer 2 FCS/CRC, not by IP ANDing.  
- *Host address*: the host portion is what is left **after** network bits; ANDing gives the network, not a specific host.

---

## Q8 – Usable hosts in 192.168.1.0/27

> **Question 8** – *How many usable IP addresses are available on the 192.168.1.0/27 network?*  

**Correct answer:** ✅ **30 usable IP addresses**  

**How to calculate**  
- Prefix `/27` ⇒ 32 − 27 = **5 host bits**.  
- Number of addresses in the subnet: `2^5 = 32`.  
- Subnets always reserve:  
  - 1 for **network address** (all host bits 0)  
  - 1 for **broadcast address** (all host bits 1)  
- Usable host IPs: `32 − 2 = 30`.  

**Exam tip** – For any prefix `/n`, usable hosts = `2^(32−n) − 2`.

---

## Q9 – Mask when exactly 4 host bits are available

> **Question 9** – *Which subnet mask would be used if exactly 4 host bits are available?*  

**Correct answer:** ✅ **255.255.255.240** (/28)  

**Why this is correct**  
- 4 host bits ⇒ 32 − 4 = **28 network bits** ⇒ prefix `/28`.  
- A `/28` mask in dotted decimal is:  
  - 8 bits (255) in first octet  
  - 8 bits (255) in second octet  
  - 8 bits (255) in third octet  
  - 4 bits 1 + 4 bits 0 in last octet → `11110000₂` = **240**  
- Therefore, subnet mask is **255.255.255.240**.  

**Usable hosts check** – `2^4 − 2 = 14` hosts per `/28` subnet.

---

## Q10 – Components of an IPv4 address (Choose two)

> **Question 10** – *Which two parts are components of an IPv4 address? (Choose two.)*  

**Correct answers:**  
- ✅ **Network portion**  
- ✅ **Host portion**  

**Why this is correct**  
- An IPv4 address is always split into:  
  - **Network portion** – identifies the *network or subnet*.  
  - **Host portion** – identifies the *specific device* (host) on that network.  
- The subnet mask decides where the split between network bits and host bits occurs.  

**Why the other options are wrong**  
- *Broadcast portion* – broadcast is a special address in a subnet, not a component of every IP.  
- *Physical portion* – relates to MAC address, not IP.  
- *Logical portion* – “logical address” is another name for IP itself, but it still consists of **network + host**.  
- *Subnet portion* – is logically part of the **network portion** after subnetting; it isn’t a separate top-level component in the exam wording.

---

## Q11 – Hosts available with a /26 mask

> **Question 11** – *If a network device has a mask of /26, how many IP addresses are available for hosts on this network?*  

**Correct answer:** ✅ **62 usable host addresses**  

**How to calculate**  
- `/26` ⇒ 32 − 26 = **6 host bits**.  
- Total addresses per subnet: `2^6 = 64`.  
- Subtract 2 (network + broadcast) ⇒ `64 − 2 = 62` usable host IPs.  

**Sanity check** – /26 is often memorised as *“64 addresses, 62 usable”*.

---

## Q12 – What does 172.17.4.250/24 represent?

> **Question 12** – *What does the IP address 172.17.4.250/24 represent?*  

**Correct answer:** ✅ **Host address**  

**Why this is correct**  
- `/24` ⇒ network address has last octet 0: **172.17.4.0/24**.  
- Broadcast address has last octet 255: **172.17.4.255/24**.  
- 172.17.4.250 is between 1 and 254 ⇒ it is a **usable host address** inside that subnet.  

**Other options**  
- Network address – would be 172.17.4.0.  
- Broadcast address – would be 172.17.4.255.  
- Multicast – would fall in 224.0.0.0–239.255.255.255, not 172.x.x.x.

---

## Q13 – Hosts available with a /28 mask

> **Question 13** – *If a network device has a mask of /28, how many IP addresses are available for hosts on this network?*  

**Correct answer:** ✅ **14 usable host addresses**  

**How to calculate**  
- `/28` ⇒ 32 − 28 = **4 host bits**.  
- Total addresses per subnet: `2^4 = 16`.  
- Usable hosts: `16 − 2 = 14`.  

**Quick mapping to remember**  
- /24 → 254 hosts  
- /25 → 126 hosts  
- /26 → 62 hosts  
- /27 → 30 hosts  
- /28 → 14 hosts  

---

## Q14 – Purpose of the subnet mask

> **Question 14** – *What is the purpose of the subnet mask in conjunction with an IP address?*  

**Correct answer:** ✅ **To determine the subnet to which the host belongs**  

**Why this is correct**  
- The subnet mask indicates **how many bits** in the address are **network bits** vs **host bits**.  
- When a device ANDs its own IP with the subnet mask, it determines its **network/subnet address**.  
- By doing the same with a destination IP, it can tell whether the destination is **local** (same subnet) or must be sent to a **default gateway**.  

**Why the others are wrong**  
- *Uniquely identify a host* – requires both IP and correct network design, but the mask’s role is specifically the **network/host split**.  
- *Public or private* – determined by the **address range**, not the mask.  
- *Mask the IP to outsiders* – not true; security/obfuscation is not the function of the subnet mask.

---

## Q15 – Usable hosts with mask 255.255.255.224

> **Question 15** – *A network administrator is variably subnetting a network. The smallest subnet has a mask of 255.255.255.224. How many usable host addresses will this subnet provide?*  

**Correct answer:** ✅ **30 usable host addresses**  

**How to calculate**  
- 255.255.255.224 corresponds to prefix **/27** (`255 = 8 ones` per first three octets, `224 = 11100000₂` = 3 ones → 8+8+8+3 = 27).  
- Host bits = 32 − 27 = **5 host bits**.  
- Total addresses: `2^5 = 32`.  
- Usable hosts: `32 − 2 = 30`.  

**Context with VLSM**  
- In VLSM designs you often mix subnets like `/27` (30 hosts), `/30` (2 hosts), etc., to avoid wasting addresses while still meeting different host-count requirements.

---

## Mini-Summary – Key Formulas for This Quiz Block

- **Hosts per subnet** = `2^(host bits) − 2` = `2^(32−prefix) − 2`  
- **Finding prefix from mask** – count the number of `1` bits in the subnet mask (e.g. 255.255.255.224 → `11111111.11111111.11111111.11100000` → `/27`).  
- **Router ANDing** – `IP address AND subnet mask = network address` (used for routing decisions).  
- **Address types within a subnet**:  
  - First address → **network**  
  - Last address → **broadcast**  
  - Anything in between → **host**

