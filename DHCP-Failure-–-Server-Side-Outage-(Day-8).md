# DHCP Failure – Server-Side Outage (Day 8)

## Scenario
Clients on the SECURITY_LAN were unable to obtain an IP address and
continuously retried DHCP discovery.

The goal of this lab was to simulate a real DHCP outage and validate
the failure using packet capture rather than assumptions.

---

## Lab Environment
- Firewall: pfSense 2.8.1
- Client: Kali Linux
- Client Network: SECURITY_LAN (192.168.3.0/24)
- DHCP Server: pfSense (local service)
- Tools: pfSense Packet Capture, dhclient

---

## Objective
- Simulate a DHCP server-side failure
- Observe DHCP behavior at packet level
- Differentiate client-side issues from server-side outages

---

## Method
Packet capture was started on the SECURITY_LAN interface using a UDP
67/68 filter.

The client was forced to renew its DHCP lease using:

dhclient -r
dhclient -v


---

## Evidence
Packet capture showed repeated DHCP DISCOVER packets with the following
characteristics:

- Source IP: 0.0.0.0
- Destination IP: 255.255.255.255
- UDP Ports: 68 → 67

No DHCPOFFER or DHCPACK packets were observed.

This confirms that the client was operational and broadcasting requests,
but the DHCP server was not responding.

---

## Root Cause
The DHCP service was unavailable, this was achieved by disabling DHCP service on SECURITY_LAN_NET interface.

When pfSense acts as both the firewall and the DHCP server, DHCP replies
are generated locally and may bypass firewall filtering. As a result,
firewall rules alone are not a reliable method for simulating DHCP
outages in this architecture.

---

## Resolution
The DHCP service on pfSense was re-enabled.

After restoring the service, packet capture confirmed a full DHCP DORA
exchange and the client successfully obtained an IP address.

---

## Lessons Learned
- DHCP DISCOVER without OFFER indicates a server-side failure
- Packet capture is critical for accurate DHCP troubleshooting
- Firewall rules control transit traffic, not locally generated services
- Service-level failures should be tested by disabling or isolating the service




