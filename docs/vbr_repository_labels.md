---
title: "Managing Backup Repository Labels"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/vbr_repository_labels.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Managing Backup Repository Labels


To configure individual charge rates for Veeam Backup & Replication repositories, you must assign backup repository labels. A repository label groups repositories for which you want to set a separate charge rate. You can assign one label to multiple backup repositories.

|  |
| --- |
| Note |
| * You cannot assign labels to cloud repositories. * If you assign a subscription plan with label-based billing to a company, repositories with no label assigned will not be charged. To include these repositories in the invoices, you must assign a repository label. |

For details on setting charge rates for backup repository labels, see [Step 5. Specify Rates for Managed Backup Services](specify_backup_rates.md#storage).

Assigning Backup Repository Labels

To assign a label to a Veeam Backup & Replication repository:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. At the top right corner of the Veeam Service Provider Console window, click Configuration.
2. In the configuration menu on the left, click Catalog.
3. Click the Veeam Backup & Replication plugin tile.
4. In the menu on the left, click Storage Billing.
5. Open the necessary tab:

* Hosted Backup Servers — select this tab to manage labels for hosted Veeam Backup & Replication repositories.
* Remote Backup Servers — select this tab to manage labels for remote Veeam Backup & Replication repositories.

1. Select one or more Veeam Backup & Replication repositories in the list.
2. At the top of the list, click Assign Label.
3. In the Assign Label window, select the necessary option:

* To assign a new label to the repository, choose New label and specify the label name and description.
* To assign a previously created label to the repository, choose Existing label and select the necessary label from the list.

1. Click OK.

![Managing Backup Repository Labels](images/vbr_repository_label.webp)

Removing Backup Repository Labels

To remove a label from a backup repository:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. At the top right corner of the Veeam Service Provider Console window, click Configuration.
2. In the configuration menu on the left, click Catalog.
3. Click the Veeam Backup & Replication plugin tile.
4. In the menu on the left, click Storage Billing.
5. Open the necessary tab:

* Hosted Backup Servers — select this tab to manage labels for hosted Veeam Backup & Replication repositories.
* Remote Backup Servers — select this tab to manage labels for remote Veeam Backup & Replication repositories.

1. Select one or more Veeam Backup & Replication repositories in the list.
2. At the top of the list, click Remove Label.
3. In the confirmation window, click Yes.

After you remove a label from a repository, this repository will not be charged until you assign a new repository label.

Page updated 2026-08-06

