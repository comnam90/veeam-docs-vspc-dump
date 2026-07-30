---
title: "Restoring Application Items"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/restore_application.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Restoring Application Items


You can restore application items from image-level backups of VMware vSphere, Microsoft Hyper-V and Nutanix AHV VMs as well as computers managed by Veeam Backup & Replication servers to a Microsoft SQL server or Microsoft Active Directory directly from Veeam Service Provider Console.

Before You Begin

Before you restore application items, check prerequisites specified in the [Before You Begin](https://helpcenter.veeam.com/docs/vbr/userguide/restoring_veeam_explorers_byb.html) section of the Veeam Backup & Replication User Guide.

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| Restoring application items is available for Veeam Backup & Replication version 13.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Restoring Application Items from VMs

To restore application items:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Virtual Machines tab and navigate to Virtual Infrastructure.
3. Click a link in the Backups column.

Veeam Service Provider Console will open the Backups window.

1. Select the necessary backup job in the list.
2. At the top of the list, click Restore Application Items.

Alternatively, you can right-click the necessary backup job and select Restore Application Items.

Veeam Service Provider Console will open a restore wizard from the Veeam Backup & Replication web UI. To restore application items, follow the procedure as described in the Veeam Backup & Replication User Guide, starting from [Step 2. Select Restore Point](https://helpcenter.veeam.com/docs/vbr/userguide/restoring_veeam_explorers_point_web_ui.html).

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Restoring Application Items from Computers Managed by Veeam Backup & Replication

To restore application items:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Computers tab and navigate to Managed by Backup Server.
3. Click a link in the Backups column.

Veeam Service Provider Console will open the Backups window.

1. Select the necessary backup job in the list.
2. At the top of the list, click Restore Application Items.

Alternatively, you can right-click the necessary backup job and select Restore Application Items.

1. Select the necessary platform.

Veeam Service Provider Console will open a restore wizard from the Veeam Backup & Replication web UI. To restore application items, follow the procedure as described in the Veeam Backup & Replication User Guide, starting from [Step 2. Select Restore Point](https://helpcenter.veeam.com/docs/vbr/userguide/restoring_veeam_explorers_point_web_ui.html).

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Page updated 2026-07-24

