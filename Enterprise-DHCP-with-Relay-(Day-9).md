# Enterprise DHCP with Relay (Day 9)

## Overview
This lab demonstrates enterprise-style DHCP design by separating
routing/firewall functions from DHCP services.

pfSense is used strictly as a router and DHCP relay, while a dedicated
Linux server provides DHCP services to multiple VLANs.

The objective is to validate correct DHCP relay behavior using packet
capture and to understand how subnet selection occurs in routed networks.

---

## Network Architecture
- Firewall / Router: pfSense
- DHCP Server: Linux (isc-dhcp-server) on SERVER_LAN
- Client VLANs:
  - MGMT_LAN (192.168.1.0/24)
  - SECURITY_LAN (192.168.3.0/24)

DHCP is disabled on all pfSense interfaces. Clients rely entirely on
DHCP relay to obtain addresses.

---

## DHCP Relay Design

### pfSense Role
- Acts as the default gateway for all VLANs
- Forwards DHCP broadcasts using DHCP Relay
- Inserts the gateway IP (GIADDR) based on the receiving interface

### DHCP Server Role
- Centralized DHCP service on SERVER_LAN
- Maintains address pools for multiple VLANs
- Uses GIADDR to select the correct subnet scope

Subnets are grouped using `shared-network` to support relayed requests
originating from a single relay interface.

---

## Validation Method
Packet capture was used on:
- Client VLAN interfaces
- SERVER_LAN interface

This confirmed:
- DHCP DISCOVER broadcasts from clients
- Relayed DHCP traffic via pfSense
- DHCP OFFER, REQUEST, and ACK exchanges from the server

---

## Observed Behavior
- Clients on MGMT_LAN received addresses from 192.168.1.0/24
- Clients on SECURITY_LAN received addresses from 192.168.3.0/24
- Address selection was based on the relay interface, not server location

This behavior confirms correct enterprise DHCP relay operation.

---

## Key Concepts Demonstrated
- Centralized DHCP service design
- DHCP relay across multiple VLANs
- GIADDR-based subnet selection
- Separation of firewall and service roles
- Packet capture–driven validation

---

## Lessons Learned
- Firewalls should not act as long-term DHCP servers in enterprise networks
- DHCP relay enables scalable, multi-VLAN address management
- Packet capture is essential for understanding DHCP behavior
- Correct subnet selection depends on relay configuration, not assumptions
