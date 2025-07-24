# Azure Virtual Network (VNet)
- similar but simpler than AWS VPC
- is a private IP address space
- divide the IP space into subsets
- To link Az resources to VNet, use **service endpoints** to connect to other Azure resource types(e.g. Azure SQL DB, storage accounts)

Connect to on-prem
- Point-to-site VNet: from a computer outside your org into your corp network. The computer init an VPN connection to VNet
  - by Azure Virtual WAN or Azure VPN gateway
- Site-to-Site VNet: link your on-prem VPN device or gateway to **Azure VPN gateway**.
  - Devices in Azure can appear as being on the on-prem network.
- Azure ExpressRoute

Route network traffic
- blacklist model: by default, Azure routes traffic between subnets on any connected virtual networks, on-premises networks, and the internet.
  - You need to override settings to control routing
- Route tables: control routing between subnets
- Border Gateway Protocol (BGP) configured on Azure VPN gateways, Azure Route Server, or Azure ExpressRoute to propagate on-premises BGP routes to VNet

Filter network traffic by using
- NSG
- Network virtual appliance
  - specialized VMs working like a hardened network appliance
  - function like firewall, WAN optimization
## Azure VPN Gateway
a type of VNet gateway deployed in a dedicated subnet of VNet
- you can have only 1 VPN gateway in each VNet
- Encrypted tunnels on public internet (like https)
- yet another way to connect VNet than peering
  - Higher latency, limited bandwidth
  - long provision time: ~30 minutes
  - support transitive routing with BGP
- suitable for non-prod: Temporary connectivity during testing or migration
  - easiser and cheaper to setup
  - support 


VPN Gateway types
- Policy-based: define secured IP addresses statically 
- Route-based:
  - IPSec tunnels are modeled as a network interface or virtual tunnel interface
  - IP routing decides which one of these tunnel interfaces to use when sending each packet.
  - **preferred connection** method for on-premises devices
  - can coexist with ExpressRoute gateway
    - as failover path when ExpressRoute fail (configured by BGP failover)
    - 


## Azure ExpressRoute
A type of gateway in VNet
- no travel over internet: a dedicated private connectivity to Azure 
- provides greater bandwidth
- doesn’t support transitive routing across VNets.

## Azure Virtual subnet
- aka. subset

User-defined routes (UDR)
- control the routing tables between subnets
- subnets can be within same VNet or across peered VNets

 
# Peering
allows 2 VNet to connect directly
- private: network trafic travels on Microsoft backbone network instead of internet
- geographic: Peered VNets can be in different regions. Allows you to create a global interconnected network
- Not Encrypted


# Azure DNS

# Azure Virtual WAN







## Network Security Group (NSG)
- [inbound traffic samples](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works#inbound-traffic)
- Every VM is associated with at least one NSG
  - Since Basic Public IP SKU become deprecated from 30 September 2025. NSG is mandatory

Q: Where should I associate NSG to
- Unless you have a specific reason to, we recommend that you associate a network security group to a subnet, or a network interface, but not both. Since rules in a network security group associated to a subnet can conflict with rules in a network security group associated to a network interface, you can have unexpected communication problems that require troubleshooting.[source](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)

# Public IP
