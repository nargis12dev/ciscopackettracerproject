Enterprise Banking Network – Cisco Packet Tracer Project

Overview

This project simulates an enterprise-level banking network using Cisco Packet Tracer. It consists of two interconnected sites — a Head Office (HO) and a Branch Office — designed to reflect real-world banking infrastructure with secure routing, segmented departments, and centralized services.

Topology Summary

Head Office (HO)


HO-Router (ISR 4331) – Core router connecting all internal switches and the WAN link to the Branch Office
HO_Switch-Users (2960-24TT) – Connects staff and manager workstations
HO_Switch-Server (2960-24TT) – Connects internal servers
Staff-PC and Manager-PC – End-user devices for daily banking operations
Web-Server – Hosts internal/external web services
DHCP-Server – Provides automatic IP addressing to devices on the network
Branch Office


Branch-Router (ISR 4331) – Connects the branch network to the Head Office via WAN
Branch-switch (2960-24TT) – Connects branch-level devices
Branch-PC and Branch-PC2 – End-user devices at the branch location


WAN Link


A serial connection links HO-Router and Branch-Router, enabling communication between the two sites.


Key Configurations Implemented


VLANs – Logical segmentation of departments (e.g., staff, management, servers) for security and traffic isolation
OSPF (Open Shortest Path First) – Dynamic routing protocol configured between HO and Branch routers for efficient inter-site communication
DHCP – Centralized IP address assignment for end devices, reducing manual configuration
NAT/PAT (Network Address Translation / Port Address Translation) – Allows internal private IP addresses to communicate with external networks using a shared public IP

ACLs (Access Control Lists) – Restrict and control traffic flow between departments/sites for added security
Port Security – Limits and secures access on switch ports to prevent unauthorized device connections


Purpose

This project demonstrates a practical understanding of enterprise network design principles commonly used in the banking sector, including segmentation, secure inter-site connectivity, centralized address management, and access control — all essential for protecting sensitive financial data and ensuring reliable operations.

Tools Used


Cisco Packet Tracer


Files


ciscopackettracerproject.pkt – Main Packet Tracer project file
