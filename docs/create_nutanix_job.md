---
title: "Creating Nutanix AHV Jobs"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/create_nutanix_job.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Creating Nutanix AHV Jobs


A Nutanix AHV backup job defines a list of VMs to back up, a repository in which to store backups, guest OS processing settings and a schedule according to which new backups must be created.

Before You Begin

Before you configure a Nutanix AHV backup job, check prerequisites specified in the [Before You Begin](https://helpcenter.veeam.com/docs/vbr/userguide/ahv_backup_job_prerequisites_web.html) section of the Veeam Backup & Replication User Guide.

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| Creating Nutanix AHV backup jobs is available for Veeam Backup & Replication version 13.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Creating Nutanix AHV Jobs

To create a backup job:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Backup Jobs.
2. Open the Virtual Machines tab and navigate to Virtual Infrastructure.
3. At the top of the jobs list, click New > Nutanix AHV Backup Job.

Alternatively, you can right-click on the jobs list and select New > Nutanix AHV Backup Job.

Veeam Service Provider Console will open the Create Job window.

1. Select the server on which you want to create the job and click Create.

Veeam Service Provider Console will open the New Backup Job wizard from the Veeam Backup & Replication web UI. Follow the procedure as described in the Veeam Backup & Replication User Guide, starting from [Step 2. Specify Job Name and Description](https://helpcenter.veeam.com/docs/vbr/userguide/ahv_backup_job_vbr_general_settings_web.html).

Page updated 2026-07-27

