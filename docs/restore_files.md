---
title: "Restoring Guest OS Files"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/restore_files.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Restoring Guest OS Files


You can restore individual guest OS files or folders from image-level backups of VMware vSphere, Microsoft Hyper-V and Nutanix AHV VMs as well as computers managed by Veeam Backup & Replication directly from Veeam Service Provider Console.

Before You Begin

Before you restore guest OS files, check prerequisites specified in the [Considerations and Limitations](https://helpcenter.veeam.com/docs/vbr/userguide/vbr_flr_considerations_common.html) section of the Veeam Backup & Replication User Guide. For prerequisites specific to operating systems, check the following sections:

* [Veeam Agent for Microsoft Windows](https://helpcenter.veeam.com/docs/vbr/userguide/guest_restore_before_you_begin.html)
* [Veeam Agent for Linux](https://helpcenter.veeam.com/docs/vbr/userguide/multios_restore_before_you_begin.html)

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| Restoring guest OS files is available for Veeam Backup & Replication version 13.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Restoring Guest OS Files from VMs

To restore guest OS files:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Virtual Machines tab and navigate to Virtual Infrastructure.
3. Click a link in the Backups column.

Veeam Service Provider Console will open the Backups window.

1. Select the necessary backup job in the list.
2. At the top of the list, click Restore Guest Files.

Alternatively, you can right-click the necessary backup job and select Restore Guest Files.

Veeam Service Provider Console will open a restore wizard from the Veeam Backup & Replication web UI. To restore guest files, follow the procedure as described in the Veeam Backup & Replication User Guide, starting from [Step 2. Select Restore Point](https://helpcenter.veeam.com/docs/vbr/userguide/guest_restore_point_vm_web.html).

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Restoring Guest Files from Computers Managed by Veeam Backup & Replication

To restore guest OS files:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Computers tab and navigate to Managed by Backup Server.
3. Click a link in the Backups column.

Veeam Service Provider Console will open the Backups window.

1. Select the necessary backup job in the list.
2. At the top of the list, click Restore Guest Files.

Alternatively, you can right-click the necessary backup job and select Restore Guest Files.

Veeam Service Provider Console will open a restore wizard from the Veeam Backup & Replication web UI. To restore guest files, follow the procedure as described in the Veeam Backup & Replication User Guide, starting from [Step 2. Select Restore Point](https://helpcenter.veeam.com/docs/vbr/userguide/guest_restore_point_vm_web.html).

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Page updated 2026-07-24

