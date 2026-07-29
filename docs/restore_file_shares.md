---
title: "Restoring File Shares"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/restore_file_shares.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Restoring File Shares


You can restore backups created by file backup jobs directly from Veeam Service Provider Console.

Before You Begin

Before you restore a file share, check the prerequisites specified in the following sections of the Veeam Backup & Replication User Guide:

* [Entire file shares](https://helpcenter.veeam.com/docs/vbr/userguide/restore_entire_file_share_before_you_begin_web.html)
* [Files or folders](https://helpcenter.veeam.com/docs/vbr/userguide/restore_files_folders_before_you_begin_web.html)

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| Restoring file shares is available for Veeam Backup & Replication version 13.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Restoring File Shares

To restore file shares:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Data Backup tab and navigate to Virtual Infrastructure.
3. Select the necessary backup job in the list.
4. At the top of the list, click the necessary option:

* Restore Entire Share — select this option to restore all files.
* Restore Files and Folders — select this option to restore specific files and folders.

Alternatively, you can right-click the necessary backup job and select the necessary option.

Veeam Service Provider Console will open a restore wizard from the Veeam Backup & Replication web UI. Follow the procedure as described in the Veeam Backup & Replication User Guide, starting from the following sections:

* To restore an entire file share: [Step 2. Select File Share to Restore](https://helpcenter.veeam.com/docs/vbr/userguide/restore_entire_file_share_backup_web.html)

* To restore specific files or folders: [Step 2. Select File Share to Restore](https://helpcenter.veeam.com/docs/vbr/userguide/restore_files_folders_backup_browser_web.html)

You can monitor the restore status in the Veeam Backup & Replication web UI. For details, see section [Viewing Logs and Events](https://helpcenter.veeam.com/docs/vbr/userguide/history_statistics_web.html) in the Veeam Backup & Replication User Guide.

Page updated 2026-07-27

