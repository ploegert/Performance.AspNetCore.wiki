
## Scale Limitations
* [Overall VMSS Limits](https://docs.microsoft.com/en-us/azure/azure-subscription-service-limits#virtual-machine-scale-sets-limits)
* Scale sets created from Azure Marketplace images can scale up to 1,000 VMs.  [[1]]
* Scale sets created from custom images (VM images you create and upload yourself) can currently scale up to 300 VMs.

## Managed Disks/Storage Accounts
* Large scale sets require Azure Managed Disks. Scale sets that are not created with Managed Disks require multiple storage accounts (one for every 20 VMs). Large scale sets are designed to work exclusively with Managed Disks to reduce your storage management overhead, and to avoid the risk of running into subscription limits for storage accounts. If you do not use Managed Disks, your scale set is limited to 100 VMs.  [[1]]
* You do not have to pre-create Azure storage accounts to use scale sets. Scale sets support Azure managed disks, which negate performance concerns about the number of disks per storage account. For more information, see Azure virtual machine scale sets and managed disks. [[2]]
* Consider using Azure Premium Storage instead of Azure Storage for faster, more predictable VM provisioning times, and improved I/O performance. [[2]]
* A scale set built on a custom image (one built by you) can have a capacity of up to 300 VMs when configured with Azure Managed disks. If the scale set is configured with user-managed storage accounts, it must create all OS disk VHDs within one storage account. As a result, the maximum recommended number of VMs in a scale set built on a custom image and user-managed storage is 20. If you turn off overprovisioning, you can go up to 40. [[3]]

## Load Balancing
* Layer-4 load balancing with scale sets composed of multiple placement groups requires Azure Load Balancer Standard SKU. The Load Balancer Standard SKU provides additional benefits, such as the ability to load balance between multiple scale sets. Standard SKU also requires that the scale set has a Network Security Group associated with it, otherwise NAT pools don't work correctly. If you need to use the Azure Load Balancer Basic SKU, make sure the scale set is configured to use a single placement group, which is the default setting.  [[1]]
* Layer-7 load balancing with the Azure Application Gateway is supported for all scale sets.  [[1]]

## Networking
* A scale set is defined with a single subnet - make sure your subnet has an address space large enough for all the VMs you need. By default a scale set overprovisions (creates extra VMs at deployment time or when scaling out, which you are not charged for) to improve deployment reliability and performance. Allow for an address space 20% greater than the number of VMs you plan to scale to.  [[1]]

## Compute
* If you are planning to deploy many VMs, your Compute vCPU quota limits may need to be increased.
Fault domains and upgrade domains are only consistent within a placement group. This architecture does not change the overall availability of a scale set, as VMs are evenly distributed across distinct physical hardware, but it does means that if you need to guarantee two VMs are on different hardware, make sure they are in different fault domains in the same placement group. Fault domain and placement group ID are shown in the instance view of a scale set VM. You can view the instance view of a scale set VM in the Azure Resource Explorer.  [[1]]


## ARM Templates
* [ARM VMSS Reference](https://docs.microsoft.com/en-us/azure/templates/microsoft.compute/virtualmachinescalesets)
* [Custom images at scale](https://github.com/Azure/azure-quickstart-templates/tree/master/301-custom-images-at-scale)
* [minimum viable scale set template to deploy the scale set into an existing virtual network.](https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-existing-vnet)
* [minimum viable scale set template to deploy the scale set with a custom image.](https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-custom-image)
* [minimum viable scale set template to deploy a Linux scale set with guest-based autoscale.](https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-mvss-guest-based-autoscale-linux)
* [General Docs for Deploying a ARM Template](https://docs.microsoft.com/en-us/azure/azure-resource-manager/resource-group-template-deploy)
* [Expiremental templates from around summer 2017](https://github.com/gbowerman/azure-myriad) 

## Resources:
* [VMSS Powershell Reference](https://docs.microsoft.com/en-us/powershell/module/azurerm.compute/?view=azurermps-5.1.1#vm_scale_sets)
* [Virtual Machine Scale Sets Documentation](https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/)
* [Virtual Machine Scale Sets - Overview](https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-overview)
* [VMSS FAQ](https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-overview#frequently-asked-questions-for-scale-sets)

[1]: https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-placement-groups#placement-groups
[2]: https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-overview#scale-set-performance-and-scale-guidance
[3]: https://docs.microsoft.com/en-us/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-design-overview#limits