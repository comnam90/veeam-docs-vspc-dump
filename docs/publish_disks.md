---
title: "Publishing Disks"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/publish_disks.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Publishing Disks


You can publish disks from Veeam agent backups directly from Veeam Service Provider Console.

Before You Begin

Before you publish a disk, check prerequisites specified in the [Before You Begin](https://helpcenter.veeam.com/docs/vbr/userguide/integration_publish_before.html) section of the Veeam Backup & Replication User Guide.

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| Publishing disks is available for Veeam Backup & Replication version 13.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Publishing Disks

To publish disks:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Computers tab and navigate to Managed by Backup Server.
3. Click a link in the Backups column.

Veeam Service Provider Console will open the Backups window.

1. Select the necessary backup job in the list.
2. At the top of the list, click Publish Disks.

Alternatively, you can right-click the necessary backup job and select Publish Disks.

Veeam Service Provider Console will open the Publish Disks wizard from the Veeam Backup & Replication web UI. To publish disks, follow the procedure as described in the Veeam Backup & Replication User Guide, starting from [Step 2. Select Virtual Machine](https://helpcenter.veeam.com/docs/vbr/userguide/integration_publish_computer_web.html).

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Page updated 2026-08-04

