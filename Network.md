# Azure Virtual Network (VNet)
- similar but simpler than AWS VPC
- is a private IP address space
- divide the IP space into subsets
- To link Az resources to VNet, use **service endpoints** to connect to other Azure resource types(e.g. Azure SQL DB, storage accounts)

Connect to on-prem
- Point-to-site VNet: from a computer outside your org into your corp network. The computer init an VPN connection to VNet
- Site-to-Site VNet: link your on-prem VPN device or gateway to **Azure VPN gateway** in VNet. Devices in Azure can appear as being on the on-prem network.
  - encrypted but internet connection (like https)



# Azure Virtual subnet
- aka. subset
- 
# peering, 
# Azure DNS, VPN Gateway, and ExpressRoute.

## Network Security Group (NSG)
Q: Can I skip associating any NSG?
- Traffic is allowed to [VM4](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works#inbound-traffic), because a network security group isn't associated to Subnet3, or the network interface in the virtual machine. All network traffic is allowed through a subnet and network interface if they don't have a network security group associated to them.
- [Exception case](https://learn.microsoft.com/en-us/answers/questions/1010091/cannot-connect-to-vm-without-nsg.html): If you are using Standard IP(Microsoft recommend for production) and it is blocked by default, if you use Basic Public IP you wouldn't need NSG.

Q: Where should I associate NSG to
- Unless you have a specific reason to, we recommend that you associate a network security group to a subnet, or a network interface, but not both. Since rules in a network security group associated to a subnet can conflict with rules in a network security group associated to a network interface, you can have unexpected communication problems that require troubleshooting.[source](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)

## Public IP
### SKU: Basic
- On provision, take care of its availability zone settings, it has to be specified the same as the vNic. You cannot assign a regional Basic public IP to a single AZ vNic.
