---
title: "Performing Instant Recovery"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/instant_recovery.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Performing Instant Recovery


You can immediately restore VMware vSphere, Microsoft Hyper-V, and Nutanix AHV VMs directly from Veeam Service Provider Console.

|  |
| --- |
| Note: |
| * Performing instant recovery is available for Veeam Backup & Replication version 13.1 or later.  * Make sure you have enabled the following settings:  * Veeam Backup & Replication REST API access * Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console   For details, see [Configuring Remote Access](configure_access.md). |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Performing Instant Recovery for VMs

Before You Begin

Before you perform instant recovery, check the prerequisites specified in the following sections of the Veeam Backup & Replication User Guide:

* [VMware vSphere](https://helpcenter.veeam.com/docs/vbr/userguide/instant_recovery_before_you_begin_vm.html)
* [Microsoft Hyper-V](https://helpcenter.veeam.com/docs/vbr/userguide/byb_instant_recovery_hv.html)
* [Nutanix AHV](https://helpcenter.veeam.com/docs/vbr/userguide/ahv_byb_instant_recovery_ahv_web.html)

Performing Instant Recovery

To perform instant recovery:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Virtual Machines tab and navigate to Virtual Infrastructure.
3. Click a link in the Backups column.

Veeam Service Provider Console will open the Backups window.

1. Select the necessary backup job in the list.
2. At the top of the list, click Instant Recovery.

Alternatively, you can right-click the necessary backup job and select Instant Recovery.

1. Select the necessary platform.

Veeam Service Provider Console will open a restore wizard from the Veeam Backup & Replication web UI. To perform instant recovery, follow the procedure as described in the Veeam Backup & Replication User Guide, starting from the following steps:

* VMware vSphere: [Step 2. Select Workloads and Restore Points](https://helpcenter.veeam.com/docs/vbr/userguide/instant_recovery_vms_vm_web.html)
* Microsoft Hyper-V: [Step 2. Select Workloads and Restore Points](https://helpcenter.veeam.com/docs/vbr/userguide/ir_workloads_hv_web.html)
* Nutanix AHV: [Step 2. Select Restore Point](https://helpcenter.veeam.com/docs/vbr/userguide/ahv_ir_workloads_ahv_web.html)

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Page updated 2026-07-27

