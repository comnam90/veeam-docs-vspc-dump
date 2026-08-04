---
title: "Creating vSphere Backup Jobs"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/create_vsphere_job.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Creating vSphere Backup Jobs


A VMware vSphere backup job defines a list of VMs to back up, a repository in which to store backups, guest OS processing settings and a schedule according to which new backups must be created.

Before you create a backup job, check prerequisites described in [Before You Begin](vbr_job_configuration_prerequisites.md).

|  |
| --- |
| Note: |
| * Creating VMware vSphere jobs is available for Veeam Backup & Replication version 12.1 or later.  * Make sure you have enabled Veeam Backup & Replication REST API access. |

Required Privileges

To perform this task, a user must have one of the following roles assigned: Portal Administrator, Site Administrator, Portal Operator.

Only Portal Administrator can create and edit jobs on client Veeam Backup & Replication servers.

Creating vSphere Backup Jobs

To create a backup job, complete the following steps:

1. [Launch the New vSphere Backup Job wizard](vbr_job_launch_wizard.md).
2. [Specify the backup job name and description](vbr_job_name_description.md).
3. [Select objects to back up](vbr_job_scope.md).
4. [Specify backup repository settings](vbr_job_repository.md).
5. [Specify guest OS processing options](vbr_job_guest_os.md).
6. [Configure backup job schedule](vbr_job_schedule.md).
7. [Review backup job settings](vbr_job_review.md).

Page updated 2026-07-21

