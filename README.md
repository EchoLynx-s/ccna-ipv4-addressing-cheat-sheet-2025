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



### 11.3.7 Activity – Public or Private IPv4 Addre
