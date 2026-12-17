# Azure vMX Site-to-Site VPN Configuration

## 1. Overview

**Objective:** Establish connectivity between our on-premises network and Microsoft Azure using a Cisco Meraki vMX appliance.

The **Meraki vMX** acts as a virtual VPN appliance, allowing our on-premises Meraki network to communicate with resources hosted in Azure.

### Main Components

| Component | Purpose |
|---|---|
| Azure Virtual Network (VNet) | Hosts our Azure resources |
| Meraki vMX | Provides VPN connectivity between Azure and our on-premises network |
| Azure Route Table | Directs traffic destined for on-premises networks through the vMX |
| NAT Gateway | Provides outbound internet access for associated Azure subnets |

---

## 2. Azure Virtual Network Setup

We created an Azure VNet with a **/16 address space** to accommodate current and future Azure resources.

Within the VNet, we configured:
- A dedicated subnet for the Meraki vMX.
- Additional subnets for other Azure resources.

### VNet Configuration
![VNet Configuration](https://github.com/user-attachments/assets/20d5653b-9734-4edb-9184-f06c4ac4d6b5)

### Address Space
![VNet Address Space](https://github.com/user-attachments/assets/42466efe-e88f-4212-b417-e5dd44d5a4c3)

### Subnet Configuration
![Subnet Configuration](https://github.com/user-attachments/assets/a77ed8bf-acbc-4dcd-b99b-ef61f8d28c12)

---

## 3. Additional Azure Resources

We provisioned two additional networking resources:

- **Route Table:** Controls how traffic is routed between Azure and our on-premises networks.
- **NAT Gateway:** Provides outbound internet connectivity for associated Azure subnets.

### Azure Networking Resources
![Azure Resources](https://github.com/user-attachments/assets/4431b981-4f14-4cb6-a5c9-8e1cdc8d3b05)

---

## 4. Route Table Configuration

We configured an Azure Route Table to direct traffic destined for our on-premises networks through the Meraki vMX.

### Configured Routes

| Destination Network | Next Hop | Purpose |
|---|---|---|
| `10.0.0.0/8` | Meraki vMX | On-premises network connectivity |
| `172.16.0.0/24` | Meraki vMX | Remote-access VPN client connectivity |

**How it works:**

1. An Azure resource sends traffic destined for an on-premises network.
2. The Azure Route Table directs the traffic to the vMX.
3. The vMX forwards the traffic through the Meraki VPN connection.
4. Return traffic follows the appropriate route back to Azure.

### Route Table
![Route Table Configuration](https://github.com/user-attachments/assets/4709f390-79c4-4a34-93b9-8313316ca196)

---

## 5. VPN Connectivity Issue and Resolution

### Issue

During testing, we discovered that remote-access VPN clients could not reach resources within our Azure VNet.

Our remote-access VPN uses the `172.16.0.0/24` address range, which was not included in our original Azure routing configuration.

### Resolution

We added an additional route:

- **Destination:** `172.16.0.0/24`
- **Next Hop:** Meraki vMX (Virtual Appliance)

This allowed Azure resources to route return traffic destined for remote-access VPN clients through the vMX.

### Verification

After adding the route, we successfully verified connectivity from a remote-access VPN client to resources within the Azure VNet.

**Status: Resolved**

---

## 6. Final Summary

The Meraki vMX deployment successfully established connectivity between our on-premises network and Azure resources.

### Completed Configuration

- Created Azure VNet with a `/16` address space.
- Configured dedicated vMX and resource subnets.
- Provisioned Azure Route Table and NAT Gateway.
- Configured routing for `10.0.0.0/8` on-premises networks.
- Added `172.16.0.0/24` routing for remote-access VPN clients.
- Verified connectivity between Azure, on-premises devices, and remote VPN clients.

### Key Takeaway

**Azure must have appropriate routes for all networks communicating through the vMX, including remote-access VPN subnets.**

In our case, adding the missing `172.16.0.0/24` route resolved the connectivity issue by providing a return path for remote VPN traffic.# vMX to Azure Virtual Network Setup

## Create vMX and Resource Group

We'll need to create the V-Net to put the vMX and vMX virtual machine in:

<img width="1686" height="685" alt="image" src="https://github.com/user-attachments/assets/20d5653b-9734-4edb-9184-f06c4ac4d6b5" />

We created a VNet with a /16 address space for all our Azure resources:

<img width="1689" height="387" alt="image" src="https://github.com/user-attachments/assets/42466efe-e88f-4212-b417-e5dd44d5a4c3" />


We created a Gateway subnet specifically for the vMX:

<img width="1690" height="454" alt="image" src="https://github.com/user-attachments/assets/a77ed8bf-acbc-4dcd-b99b-ef61f8d28c12" />

*We created the rest our subnets that we need for later here as well*




## Extra Resources

<img width="1105" height="682" alt="image" src="https://github.com/user-attachments/assets/4431b981-4f14-4cb6-a5c9-8e1cdc8d3b05" />

We created a route table and a NAT gateway:

### Routing Table

<img width="1684" height="740" alt="image" src="https://github.com/user-attachments/assets/4709f390-79c4-4a34-93b9-8313316ca196" />


We set up a route table to drive all of our on premise traffic to the vMX. We set up the 10.0.0.0/8 address space to point to the vMX for this. We were able to then confirm and connect to resources from our on premise devices to our Azure resources and vice versa.

We originally ran into issues with our VPN traffic not being able to reach our Azure V-net because our VPN address space uses a 172.16.0.0/24. I set up a route table to point that 172.16.0.0/24 traffice to the vMX and confirmed from a device using the VPN that we could hit the vMX and Azure VNET.


