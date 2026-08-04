---
title: "Restoring Object Storage"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/restore_object_storage.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Restoring Object Storage


You can restore entire object storage or individual objects from an object storage directly from Veeam Service Provider Console.

Before You Begin

Before you restore an object storage, check the prerequisites specified in the following sections of the Veeam Backup & Replication User Guide:

* [Entire object storage](https://helpcenter.veeam.com/docs/vbr/userguide/restore_entire_bucket_byb_web.html)
* [Objects or versions](https://helpcenter.veeam.com/docs/vbr/userguide/restore_individual_objects_byb_web.html)

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| Restoring object storage is available for Veeam Backup & Replication version 13.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Restoring Object Storage

To restore object storage:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Data Backup tab and navigate to Object Storage.
3. Select the necessary backup job in the list.
4. At the top of the list, click the necessary option:

* Restore Entire Bucket — select this option to restore all files.
* Restore Objects or Versions — select this option to restore specific objects or versions.

Alternatively, you can right-click the necessary backup job and select the necessary option.

Veeam Service Provider Console will open a restore wizard from the Veeam Backup & Replication web UI. Follow the procedure as described in the Veeam Backup & Replication User Guide, starting from the following sections:

* To restore an object storage: [Step 2. Select Buckets to Restore](https://helpcenter.veeam.com/docs/vbr/userguide/restore_entire_bucket_buckets_web.html)

* To restore specific objects: [Step 2. Select Object to Restore](https://helpcenter.veeam.com/docs/vbr/userguide/restore_individual_objects_browser_web.html)

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Page updated 2026-07-27

