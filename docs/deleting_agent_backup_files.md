---
title: "Deleting Veeam Backup Agent Backup Files"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/deleting_agent_backup_files.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Deleting Veeam Backup Agent Backup Files


To clean up data remaining after you remove a backup job or a cloud tenant, you can permanently delete backups from Veeam Service Provider Console without accessing the Veeam Backup & Replication console.

|  |
| --- |
| Note |
| From Veeam Service Provider Console, you can delete only backups stored on Veeam Backup & Replication and Veeam Cloud Connect repositories. You cannot delete backups stored locally on the remote machine. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Deleting Veeam Backup Agent Backup Files

To delete backup files:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Protected Data.
2. Open the Computers tab and navigate to Managed by Console.
3. Select the necessary computer in the list.
4. Click a link in the Backups column.
5. Select one or more backups from the list.
6. At the top of the list, click Delete.
7. In the confirmation window, click Yes.

Note that deleting backup files may take considerable time. The backup will remain visible with the Removing status until the deletion completes.

Page updated 2026-07-16

