# Lab 0.3 — Ethernet Cabling and Physical Media Selection

**Date:** 29 December 2026  
**Status:** In Progress  
**Category:** CCNA / Networking Fundamentals

## 1. Overview

This lab explores Ethernet cabling, physical network media and the relationship between the Physical and Data Link layers of the OSI model.

Using a network topology containing routers, switches, computers and a server, the objective is to understand why different physical media are selected depending on the devices being connected, the interface types and the distance between network devices.

The lab focuses on four main areas:

- Straight-through UTP Ethernet cables.
- Crossover UTP Ethernet cables.
- Fibre-optic connections: multimode and single-mode.
- Console cables for local device management.

It also introduces the relationship between physical connectivity and Ethernet frame transmission.

## 2. Learning Objectives

By completing this lab, I aim to:

- Identify common Ethernet cable types.
- Understand the traditional differences between straight-through and crossover cables.
- Explain the role of MDI and MDI-X interfaces.
- Understand the differences between multimode and single-mode fibre.
- Select appropriate physical media based on link distance.
- Understand the purpose of console connections.
- Distinguish between the Physical and Data Link layers of the OSI model.

## 3. Network Topology

The following topology provides the basis for analysing physical connectivity and cable selection.

![Network topology for Lab 0.3](images/03-network-topology.png)

The topology includes:

- Four routers: R1, R2, R3 and R4.
- Eight switches: SW1 to SW8.
- Three PCs: PC1, PC2 and PC3.
- One server: SRV1.

Three router-to-router connections have explicitly labelled distances:

| Connection | Distance |
|---|---:|
| R1 – R2 | 50 metres |
| R1 – R3 | 3 kilometres |
| R3 – R4 | 250 metres |

These distances help illustrate how physical media selection depends on the distance between network devices.

**Important:** The topology illustrates network connections and distances. The cable types discussed below are recommended selections based on networking principles; they should not be interpreted as confirmed cable configurations unless verified in Packet Tracer.

## 4. Ethernet Copper Cabling

Ethernet copper cabling commonly uses twisted-pair cables with RJ45 connectors.

Two traditional cable arrangements are straight-through and crossover.

### 4.1 Straight-Through UTP Cable

A straight-through cable maintains the same pin arrangement at both ends.

Traditionally, it is used to connect devices with different Ethernet interface types:

- PC to switch.
- Server to switch.
- Router to switch.

For example, in the topology:

| Connection | Recommended cable |
|---|---|
| R2 – SW1 | Straight-through |
| R2 – SW2 | Straight-through |
| SW3 – PC1 | Straight-through |
| SW4 – PC2 | Straight-through |
| SW7 – PC3 | Straight-through |
| SW8 – SRV1 | Straight-through |

**Why?**

Traditionally, PCs and routers use MDI interfaces, while switches use MDI-X interfaces.

The transmit and receive pairs are arranged differently between these interface types. A straight-through cable provides the appropriate connection between them.

### 4.2 Crossover UTP Cable

A crossover cable swaps the relevant transmit and receive pairs between its ends.

Traditionally, it is used to connect devices with the same Ethernet interface type:

- Switch to switch.
- PC to PC.
- Router to router.

Examples from the topology include:

| Connection | Recommended cable |
|---|---|
| SW1 – SW2 | Crossover |
| SW1 – SW3 | Crossover |
| SW2 – SW4 | Crossover |
| SW5 – SW6 | Crossover |
| SW5 – SW7 | Crossover |
| SW6 – SW8 | Crossover |
| R1 – R2 | Crossover, traditionally |

**Why?**

When two devices use the same interface arrangement, their transmit and receive pairs may not align correctly when connected with a straight-through cable.

The crossover cable swaps the relevant pairs to allow communication.

### 4.3 Auto-MDI/MDIX

Modern Ethernet devices frequently support Auto-MDI/MDIX.

This technology automatically detects the transmit and receive pair configuration and adjusts accordingly.

As a result, many modern devices can establish a connection using either a straight-through or crossover cable.

However, understanding the traditional cabling rules remains important for CCNA studies and for working with older networking equipment.

## 5. Fibre-Optic Cabling

Fibre-optic cables transmit information using light rather than electrical signals.

They are particularly useful for longer distances, higher bandwidth requirements and connections where electrical interference is a concern.

There are two main types of fibre:

### 5.1 Multimode Fibre (MMF)

Multimode fibre has a larger core and allows multiple light paths to travel through the fibre.

Typical characteristics:

- Generally used for shorter distances.
- Commonly used within buildings and data centres.
- Often uses LED or VCSEL-based optical transmitters, depending on the system.
- Usually less expensive than single-mode equipment for comparable applications.

Examples of multimode fibre standards include OM3 and OM4.

The maximum supported distance depends on the fibre grade, Ethernet speed and optical transceivers.

For example, 10 Gigabit Ethernet over OM3 can support distances of up to 300 metres under the appropriate specifications.

**Application to the topology:**

The R3–R4 connection has a labelled distance of 250 metres.

Multimode fibre could be suitable for this connection, provided the selected fibre grade, Ethernet speed and optical transceivers support the required distance.

### 5.2 Single-Mode Fibre (SMF)

Single-mode fibre has a much smaller core and allows light to travel along a single propagation mode.

Typical characteristics:

- Designed for long-distance transmission.
- Commonly used between buildings and across geographical areas.
- Supports high bandwidth over long distances.
- Requires compatible single-mode optical transceivers.

**Application to the topology:**

The R1–R3 connection has a labelled distance of 3 kilometres.

Single-mode fibre would be an appropriate choice for this connection.

The optical transceivers must be compatible with the fibre and support the required transmission distance.

### 5.3 Comparing Multimode and Single-Mode Fibre

| Characteristic | Multimode Fibre | Single-Mode Fibre |
|---|---|---|
| Core size | Larger | Smaller |
| Light propagation | Multiple modes | Single mode |
| Typical application | Shorter distances | Longer distances |
| Common environments | Buildings and data centres | Campus and metropolitan networks |
| Optical equipment | MMF-compatible transceivers | SMF-compatible transceivers |
| Distance capability | Depends on fibre grade and speed | Can support much longer distances |

### 5.4 Copper or Fibre?

The R1–R2 connection has a labelled distance of 50 metres.

Ethernet copper cabling would be a practical choice for this distance, provided the interfaces and Ethernet standard support it.

For conventional twisted-pair Ethernet, the maximum channel length is generally 100 metres.

However, fibre could also be used where bandwidth, electrical isolation, interference or future expansion requirements justify it.

**The important lesson:** Cable selection should consider distance, bandwidth, equipment compatibility, installation conditions and cost.

## 6. Console Cables

A console cable provides local access to the command-line interface (CLI) of a router or switch.

Unlike Ethernet data connections, a console connection is not used to carry ordinary network traffic between devices.

It allows an administrator to access a device directly for tasks such as:

- Initial configuration.
- Assigning IP addresses.
- Configuring interfaces.
- Troubleshooting connectivity.
- Recovering access to a network device.

In a typical Packet Tracer exercise, a PC can be connected to a router or switch console port using a console cable.

For example:

**PC RS-232 → Switch Console Port**

Once connected, a terminal application can be used to access the device CLI.

Modern equipment may also provide USB console connections.

**Important:** Console connections are management connections. They should not be confused with ordinary Ethernet connections.

The supplied topology does not explicitly show console connections.

## 7. Physical Layer and Data Link Layer

Understanding cabling also requires understanding how the OSI model relates to physical network communication.

### Layer 1 — Physical Layer

The Physical layer deals with the physical transmission of data.

It defines characteristics such as:

- Cables and connectors.
- Electrical and optical signals.
- Transmission media.
- Physical interfaces.
- Signal transmission.

For example, a copper Ethernet cable carries electrical signals, whereas fibre-optic cabling carries light signals.

### Layer 2 — Data Link Layer

The Data Link layer is responsible for communication between directly connected devices over a local network.

Ethernet operates at this layer.

Its responsibilities include:

- Ethernet framing.
- MAC addressing.
- Media access.
- Frame transmission.
- Error detection through the Frame Check Sequence (FCS).

Ethernet switches use destination MAC addresses to make forwarding decisions.

### How They Work Together

When a device sends data over an Ethernet network:

1. The Data Link layer prepares an Ethernet frame.
2. The Physical layer transmits the frame as electrical or optical signals.
3. The receiving device interprets the incoming signals.
4. The Data Link layer processes the received Ethernet frame.

**Key distinction:** The cable provides the physical transmission medium, while Ethernet defines how frames are formatted and transmitted across the local network.

## 8. Key Findings

This lab demonstrates several important networking principles:

1. Straight-through UTP cables are traditionally used between different Ethernet interface types, such as a PC and a switch.
2. Crossover UTP cables are traditionally used between similar Ethernet interface types, such as two switches.
3. Auto-MDI/MDIX reduces the need to select between straight-through and crossover cables on modern equipment.
4. Multimode fibre is generally suitable for shorter fibre connections, depending on the required speed and distance.
5. Single-mode fibre is appropriate for longer-distance connections, such as the 3-kilometre R1–R3 link.
6. Copper Ethernet can be suitable for the 50-metre R1–R2 connection.
7. Console cables provide direct local access to networking equipment for configuration and troubleshooting.
8. The Physical layer carries signals, while the Data Link layer handles Ethernet frames and MAC addressing.

## 9. Skills Developed

Through this lab, I am developing practical knowledge of:

- Ethernet physical connectivity.
- Copper and fibre-optic cabling.
- Network interface types.
- Physical media selection.
- Network device management.
- OSI model fundamentals.
- Ethernet frame transmission.

## 10. Conclusion

Physical connectivity is a fundamental part of networking.

Selecting the correct cable or transmission medium requires an understanding of the connected devices, their interfaces, the required transmission distance and the network's performance requirements.

Although modern technologies such as Auto-MDI/MDIX simplify Ethernet connectivity, understanding traditional cabling principles remains essential for network installation, configuration and troubleshooting.

This lab provides a foundation for further CCNA studies involving Ethernet frames, MAC addressing, switching and network troubleshooting.

---

**Next planned lab:** Ethernet Frames, MAC Addressing and Switch Forwarding.
