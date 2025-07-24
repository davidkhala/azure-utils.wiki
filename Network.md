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
- HA
  - **Active/standby**: default configuration. it is transparent to user
    - failover restore: 90 seconds 
    - switchover restore: some seconds
  - **Active/active**: powered by BGP routing protocol
    - assign unique public IP to each instance
    - might need additional on-prem VPN device
  - **Zone-redundant** deployment
    - is a different SKU


VPN Gateway types
- Policy-based: define secured IP addresses statically 
- Route-based:
  - IPSec tunnels are modeled as a network interface or virtual tunnel interface
  - IP routing decides which one of these tunnel interfaces to use when sending each packet.
  - **preferred connection** method for on-premises devices
  - can coexist with ExpressRoute gateway
    - as failover path when ExpressRoute fail (configured by BGP failover)



## Azure ExpressRoute
- enable direct accesss to M365, D365 and Azure
- exceptions: with ExpressRoute connection, DNS queries, certificate revocation list checking, and Azure Content Delivery Network requests are still sent over the public internet.



connectivity models
- **colocation**: your facility being physically colocated at a cloud exchange(e.g. ISP)
  - you can request a virtual cross-connect to the Microsoft cloud.
- Point-to-point Ethernet connection: a point-to-point connection from your facility to the Microsoft cloud.
- Any-to-any networks
  - integrate WAN with Azure by providing connections to your offices and datacenters.
- Directly from ExpressRoute sites (ExpressRoute Direct)

### ExpressRoute Direct
connect directly into the Microsoft's global network at a peering location strategically distributed across the world.
- provides dual 100 Gbps or 10-Gbps connectivity, which supports Active/Active connectivity at scale.
### ExpressRoute Circuit: the direct connection between on-prem site and Microsoft network

### ExpressRoute Global Reach: connect ExpressRoute circuits
- e.g. you had an office in Asia and a datacenter in Europe, both with ExpressRoute circuits connecting them to the Microsoft network. You could use ExpressRoute Global Reach to connect those two facilities, allowing them to communicate without transferring data over the public internet.


### ExpressRoute gateway in VNet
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
- based on Azure Resource Mangaer
- **Not a domain name registrar**: You can't use Azure DNS to buy a domain name. 
  - Solution: you can buy a domain name by using App Service domains. 
# Azure Virtual WAN







## Network Security Group (NSG)
- [inbound traffic samples](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works#inbound-traffic)
- Every VM is associated with at least one NSG
  - Since Basic Public IP SKU become deprecated from 30 September 2025. NSG is mandatory

Q: Where should I associate NSG to
- Unless you have a specific reason to, we recommend that you associate a network security group to a subnet, or a network interface, but not both. Since rules in a network security group associated to a subnet can conflict with rules in a network security group associated to a network interface, you can have unexpected communication problems that require troubleshooting.[source](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works)

# Public IP
