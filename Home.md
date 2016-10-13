# SPDK Release Planning

## Next Release: 16.12 (December, 2016)

### PCIe Hot plug Support for NVMe devices
The user will be able to poll spdk_nvme_probe(...) to get called back for newly discovered devices as well as removed devices as opposed to today where most applications just call spdk_nvme_probe(...) a single time at startup. This will require two separate implementations - one for uio and one for vfio. For uio, a special uio placeholder kernel driver will be loaded instead of uio_pci_generic. This nvme_uio placeholder will be listening for hotplugs using interrupts and will provide an ioctl for the userspace driver to query. The vfio implementation is still being researched.

### Ceph RBD bdev module
Our bdev layer allows for generic block device modules, of which there are currently three (malloc, aio, nvme). We'll be adding a fourth that forwards requests to RADOS block devices. The immediate use is that the SPDK iSCSI/NVMe-oF targets can be used as an iSCSI/NVMe-oF to Ceph RBD bridge, but we expect more uses to become clear over time.

### Multi-process support in NVMe driver
The NVMe driver is being changed to allocate critical structures from shared memory, such that another process can map that memory and create its own queue pairs or share the admin queue. This is intended to be used by management tools such as nvme-cli to get information about SSDs that are owned by an SPDK process.


### NVMe-oF Initiator
A userspace, polled mode NVMe-oF initiator. We are currently abstracting out the PCI portions of the SPDK NVMe driver so that they could be replaced by RDMA operations. This will allow us to create a single nvme library in SPDK that can talk to both local and remote devices.
