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

