---
title: "Creating Backup Copy Jobs"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/create_copy_job.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Creating Backup Copy Jobs


You can configure backup copy jobs to create several instances of the same backup in different locations. Backup copies have the same format as those created by backup jobs.

Before You Begin

Before you configure a backup copy job, check prerequisites specified in the [Before You Begin](https://helpcenter.veeam.com/docs/vbr/userguide/backup_copy_before_you_begin_web.html) section of the Veeam Backup & Replication User Guide.

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| This functionality is available for Veeam Backup & Replication version 13.0.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Creating Backup Copy Jobs

To create a backup copy job:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Backup Jobs.
2. Open the Virtual Machines tab and navigate to Virtual Infrastructure.
3. At the top of the jobs list, click New > Backup Copy Job.

Alternatively, you can right-click on the jobs list and select New > Backup Copy Job.

Veeam Service Provider Console will open the Create Job window.

1. Select the server on which you want to create the job and click Create.

Veeam Service Provider Console will open the New Backup Copy Job wizard from the Veeam Backup & Replication Web UI. Follow the the procedure as described in the Veeam Backup & Replication User Guide, starting from [Step 2. Specify Job Name and Copy Mode](https://helpcenter.veeam.com/docs/vbr/userguide/backup_copy_name_web.html).

Page updated 2026-07-23

