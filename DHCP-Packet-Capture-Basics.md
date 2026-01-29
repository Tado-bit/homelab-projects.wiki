# DHCP Packet Capture Basics

## Purpose
This page explains how DHCP operates at packet level and how to identify
each stage of the DHCP process using packet capture.

Understanding these patterns is essential for diagnosing DHCP failures.

---

## DHCP Ports and Traffic Type
- UDP port 67: DHCP server
- UDP port 68: DHCP client
- Initial DHCP traffic uses broadcast communication

---

## The DHCP DORA Process

### 1. DHCP DISCOVER
- Client has no IP address
- Source IP: 0.0.0.0
- Destination IP: 255.255.255.255
- UDP: 68 → 67

This indicates the client is actively searching for a DHCP server.

---

### 2. DHCP OFFER
- Sent by the DHCP server
- Offers an IP address and network configuration
- May be broadcast or unicast

If OFFER packets are not observed, the problem is server-side or network-side.

---

### 3. DHCP REQUEST
- Client requests the offered IP
- Confirms acceptance of the lease

---

### 4. DHCP ACK
- Server confirms and finalizes the lease
- Client applies the configuration

---

## Common Packet Capture Patterns

### DISCOVER Only
- Client is functioning
- DHCP server is unreachable or unavailable
- Indicates server-side failure

---

### DISCOVER + OFFER, No ACK
- Possible firewall or relay issue
- Request or acknowledgment is blocked

---

### No DHCP Traffic
- Client interface down
- VLAN or switch misconfiguration
- Packet capture on wrong interface

---

## Key Takeaways
- Packet capture removes guesswork from DHCP troubleshooting
- DHCP failures can be accurately classified by packet patterns
- Always verify behavior before changing configuration
