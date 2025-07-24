# Azure Virtual Network (VNet)
- similar but simpler than AWS VPC
- is a private IP address space
- divide the IP space into subsets
- To link Az resources to VNet, use **service endpoints** to connect to other Azure resource types(e.g. Azure SQL DB, storage accounts)

Connect to on-prem
- Point-to-site VNet: from a computer outside your org into your corp network. The computer init an VPN connection to VNet
- Site-to-Site VNet: link your on-prem VPN device or gateway to **Azure VPN gateway** in VNet. Devices in Azure can appear as being on the on-prem network.
  - encrypted but internet connection (like https)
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

## Azure Virtual subnet
- aka. subset
 
# Peering
allows 2 VNet to connect directly
- private: network trafic travels on Microsoft backbone network instead of internet
- geographic: Peered VNets can be in different regions. Allows you to create a global interconnected network

# Azure DNS, VPN Gateway.
# Azure ExpressRoute.
a dedicated private connectivity to Azure 
- no travel over internet
- provides greater bandwidth

## Network Security Group (NSG)
Q: Can I skip associating any NSG?
- Traffic is allowed to [VM4](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works#inbound-traffic), because a network security group isn't associated to Subnet3, or the network interface in the virtual machine. All network traffic is allowed through a subnet and network interface if they don't have a network security group associated to them.
- [Exception case](https://learn.microsoft.com/en-us/answers/questions/1010091/cannot-connect-to-vm-without-nsg.html): If you are using Standard IP(Microsoft recommend for production) and it is blocked by default, if you use Basic Public IP you wouldn't need NSG.

Q: Where should I associate NSG to
- Unless you have a specific reason to, we recommend that you associate a network security group to a subnet, or a network interface, but not both. Since rules in a network security group associated to a subnet can conflict with rules in a network security group associated to a network interface, you can have unexpected communication problems that require troubleshooting.[source](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)

## Public IP
### SKU: Basic
- On provision, take care of its availability zone settings, it has to be specified the same as the vNic. You cannot assign a regional Basic public IP to a single AZ vNic.
