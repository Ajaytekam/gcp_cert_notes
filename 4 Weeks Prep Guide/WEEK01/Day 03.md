```toc
```
## **VPC Basics** 

Topics: VPC basics (subnets, firewall rules, routes, private access). 

##  **VPC (Virtual Private Cloud)**  

- A **global**, **software-defined**, **isolated network** for resources in Google Cloud.
- Unlike AWS, **VPCs are global**, and **subnets are regional**.    
- CIDR is not required for VPC. 
- Provides **IP allocation, routing, firewalls, VPN, interconnects**, and service connectivity.

**Key Properties:** 

- **Global VPC:** One VPC spans multiple regions.
- **Regional Subnets:** You create subnets per region.
- **Automatic / Custom Mode:**
    - _Auto mode:_ Pre-created subnets in all regions (/20 each). Good for beginners, **not recommended for production**.
    - _Custom mode:_ Architect has full control over **IP ranges**, routing, subnet creation—most common in real deployments.

## **VPC Subnets**
 
- **Region-scoped** logical partitions within a VPC.
- A subnet’s IP range **cannot be changed**, but **you can add secondary ranges** (for GKE, Serverless VPC Access).   
- Resources can communicate **across subnets/regions** privately because the VPC is global.
### Secondary IP Ranges

Used mainly for:

- **GKE Pods (pod CIDR)**
- **GKE Services (service CIDR)**

## **Firewall Rules**

- **Stateful**, allow + deny rules.
- Always evaluated at **VM NIC level**, not subnet level.
- Default VPC rules:
    - Allow **intra-VPC traffic**.
    - Allow **SSH, RDP, ICMP** from _default_ tag.
    - Deny everything else.
### Key Exam Points

- Firewall rules are **directional** (ingress/egress).
- Priority = 0–65535 (lower = higher priority).
- Can target:
    - **Tags**
    - **Service accounts** (recommended for least privilege)

## **Routes in VPC**

- Decide where packets go.
- **Types of routes:**
    1. **System-generated routes**
        - Default route to internet via default internet gateway.
        - Subnet local route (for internal communication in VPC).
    2. **Static routes**
        - Custom next-hop (e.g., VPN tunnel, instance as next hop).
    3. **Dynamic routes (Cloud Router)**
        - BGP routes for Hybrid connectivity (VPN + Interconnect).
### Dynamic Routing Modes

- **Regional dynamic routing:** BGP routes stay within the region.    
- **Global dynamic routing:** Routes propagate across all Google Cloud regions.
    - Recommended for multi-region deployments.
    - Required for HA VPN with multiple tunnels across regions.

## **VPC Peering**

- Connects **two VPCs privately** using Google’s network.
- Peering is **non-transitive**.
- No overlapping CIDRs allowed.
- Low-latency, private communication between VPCs in the same or different projects.

## **Shared VPC**

- Allows **centralized network administration**.
- One project = **Host project**.
- Others = **Service projects**.
- VM instances from service projects use **subnets of host project**.

Best for:
- Large organizations    
- Hub-and-spoke network design
- Separation of billing/security/engineering teams

## **VPC Network Connectivity Options**

### **A. Cloud VPN**

- IPSec-based tunnel over public internet.
- Two types:
    - **Classic VPN** – static routing only, legacy.
    - **HA VPN** – recommended; uses dynamic routing (BGP), high availability SLA.
### **B. Cloud Interconnect**

- Direct physical connection to Google.
- **Dedicated Interconnect** (10/100 Gbps) – on-prem ↔ Google POP.
- **Partner Interconnect** – through service providers.
### **C. Cloud Router**

- Enables **dynamic routing (BGP)**.
- Required for:
    - HA VPN
    - Interconnect (both Dedicated and Partner)
    - Multi-region hybrid routing

## **Private Access & Service Connectivity**

### **Private Google Access (PGA)**

- Allows VMs **without external IP** to reach Google APIs/services privately.
- Works at subnet level.
- For Cloud Storage, BigQuery, etc.
### **Serverless VPC Access**

- Connects serverless services to VPC:
    - Cloud Run   
    - Cloud Functions
    - App Engine Standard

## **Private Service Connect (PSC)**

Two main use cases:
1. **Private access to Google managed services**
    - Replaces older VPC Service Controls patterns.
2. **Private access between producer ↔ consumer VPCs**
    - Publish private services to other organizations/projects.
    
Exam note:  
**PSC = private endpoints + no need for VPC peering; allows overlapping IP ranges.**

## **VPC Flow Logs**

- Network traffic logs for VM network interfaces.
- Collected by **Cloud Logging**.
- Use cases:
    - Security analysis
    - Cost optimization (tracking egress)
    - Debugging traffic flow

Sampling rate: 1% to 100%.

## **GCP VPC Best Practices & Exam Tips**

### Architecture Best Practices

- Use **custom mode VPCs**.
- Use **Shared VPC** for multi-team enterprises.
- Prefer **service accounts** over tags for firewall rules.
- Use **Global Dynamic Routing** for multi-region hybrid connectivity.
- Use **HA VPN** for 99.99% SLA.
- Avoid overlapping IP ranges for future expansion.
- Use **Private Service Connect** instead of VPC Peering for service consumption.
### Security Best Practices

- Deny-all then allow-necessary firewall model.
- Use VPC Flow Logs for monitoring.
- Remove external IPs; use Cloud NAT + PGA.
- Use IAM for network admin separation:
    - `compute.networkAdmin`
    - `compute.securityAdmin`
    - `compute.xpnAdmin` (Shared VPC admin)