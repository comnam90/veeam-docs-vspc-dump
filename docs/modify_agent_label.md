---
title: "Modifying Management Agent Label"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/modify_agent_label.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Modifying Management Agent Label


You can assign provider labels to Veeam Service Provider Console management agents deployed in the client or hosted infrastructure. These labels are not visible to reseller and company users.

Required Privileges

To perform this task, a user must have one of the following roles assigned: Portal Administrator, Site Administrator, Portal Operator.

Assigning Labels to Discovered Computers

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Discovery.
2. Open the Discovered Computers tab and navigate to Computers.
3. Select the necessary computer in the list.
4. At the top of the list, click Management Agent and select Assign Label.

Alternatively, you can click a link in the Label column. If the column is hidden, click the ellipsis on the right of the list header and select Label in the list of properties that must be displayed.

1. In the Assign Label window, select a label that must be assigned to the computer and click Assign.

For details on creating a new label, see [Creating Labels](#create_tag).

Assigning Labels to Veeam Backup Agents

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Discovery.

1. Open the Backup Agents tab.

1. Select the necessary Veeam backup agent in the list.

1. At the top of the list, click Backup Agent and select Assign Label.

Alternatively, you can click a link in the Label column. If the column is hidden, click the ellipsis on the right of the list header and select Label in the list of properties that must be displayed.

1. In the Assign Label window, select a label that must be assigned to the Veeam backup agent and click Assign.

For details on creating a new label, see [Creating Labels](#create_tag).

Assigning Labels to Veeam Backup & Replication Servers

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Discovery.

1. Open the Backup Servers tab.

1. Select the necessary Veeam Backup & Replication server in the list.

1. At the top of the list, click Assign Label.

Alternatively, you can click a link in the Label column. If the column is hidden, click the ellipsis on the right of the list header and select Label in the list of properties that must be displayed.

1. In the Assign Label window, select a label that must be assigned to the backup server and click Assign.

For details on creating a new label, see [Creating Labels](#create_tag).

Assigning Labels to Veeam ONE Servers

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Discovery.

1. Open the ONE Servers tab.
2. Select the necessary Veeam ONE server in the list.

1. At the top of the list, click Assign Label.

Alternatively, you can click a link in the Label column. If the column is hidden, click the ellipsis on the right of the list header and select Label in the list of properties that must be displayed.

1. In the Assign Label window, select a label that must be assigned to the Veeam ONE server and click Assign.

For details on creating a new label, see [Creating Labels](#create_tag).

Assigning Labels to Veeam Backup for Microsoft 365 Servers

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Discovery.

1. Open the Microsoft 365 Servers tab.

1. Select the necessary Veeam Backup for Microsoft 365 server in the list.

1. At the top of the list, click Assign Label.

Alternatively, you can click a link in the Label column. If the column is hidden, click the ellipsis on the right of the list header and select Label in the list of properties that must be displayed.

1. In the Assign Label window, select a label that must be assigned to the backup server and click Assign.

For details on creating a new label, see [Creating Labels](#create_tag).

Creating Labels

To create a provider label:

1. In the Assign Label window, click Create Label.

Veeam Service Provider Console will open the Create Label window.

![Modifying Management Agent Label](images/create_agent_label.webp)

1. In the Label field, specify a name for the label.
2. In the Description field, add a description for the label.
3. Click Add.

Unassigning Labels

To unassign a label from management agent:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. In the menu on the left, click Discovery.
2. Open the Discovered Computers tab and navigate to Computers.
3. Select the necessary management agent in the list.
4. At the top of the list, click Management Agent and choose and select Assign Label.

Alternatively, you can click a link in the Label column. If the column is hidden, click the ellipsis on the right of the list header and select Label in the list of properties that must be displayed.

1. In the Assign Label window, click Unassign.
2. In the confirmation window, click Yes.

Page updated 2026-08-03

