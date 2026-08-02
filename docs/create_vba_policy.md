---
title: "Creating Veeam Backup Agent Policies"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/create_vba_policy.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Creating Veeam Backup Agent Policies


A Veeam backup agent policy is a template that describes the configuration of a Veeam backup agent job. The policy can be assigned to computers protected with Veeam Agent for Microsoft Windows or Veeam Agent for Linux.

Before You Begin

Before you configure a Veeam backup agent policy, check prerequisites specified in the following sections of the Veeam Backup & Replication User Guide:

* [Veeam Agent for Microsoft Windows](https://helpcenter.veeam.com/docs/vbr/userguide/agent_policy_win_before_web.html)
* [Veeam Agent for Linux](https://helpcenter.veeam.com/docs/vbr/userguide/agent_policy_before_linux_web.html)

Additionally, make sure you have enabled the following options:

* Veeam Backup & Replication REST API access
* Redirecting to the Veeam Backup & Replication web UI wizards from Veeam Service Provider Console

For details, see [Configuring Remote Access](configure_access.md).

|  |
| --- |
| Note: |
| Creating Veeam backup agent policies is available for Veeam Backup & Replication version 13.1 or later. |

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Creating Veeam Backup Agent Policies

To create a backup policy:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Backup Jobs.
2. Open the Computers tab and navigate to Managed by Backup Server.
3. At the top of the jobs list, click New.
4. Select the necessary operating system and policy mode:

* Windows > Server Backup Policy
* Windows > Workstation Backup Policy

* Linux > Server Backup Policy
* Linux > Workstation Backup Policy

For details on Veeam backup agent policy modes, see the following sections of the Veeam Backup & Replication User Guide:

* [Veeam Agent for Microsoft Windows](https://helpcenter.veeam.com/docs/vbr/userguide/agent_policy_win_protection_mode_web.html)
* [Veeam Agent for Linux](https://helpcenter.veeam.com/docs/vbr/userguide/agent_policy_protection_linux.html)

Veeam Service Provider Console will open the New Agent Backup Job wizard from the Veeam Backup & Replication web UI. Follow the procedure as described in the Veeam Backup & Replication User Guide, starting from the following sections:

* For Veeam Agent for Microsoft Windows policies: [Step 3. Specify Job Name and Description](https://helpcenter.veeam.com/docs/vbr/userguide/agent_policy_win_name_web.html)

* For Veeam Agent for Linux policies: [Step 3. Specify Job Name and Description](https://helpcenter.veeam.com/docs/vbr/userguide/agent_policy_name_linux_web.html)

Page updated 2026-07-27

