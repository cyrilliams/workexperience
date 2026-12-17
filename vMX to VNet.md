# vMX to Azure Virtual Network Setup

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


