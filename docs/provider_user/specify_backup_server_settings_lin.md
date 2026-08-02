---
title: "Step 10. Specify Backup Server Settings"
product: "vspc"
doc_type: "provider_user"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_user/specify_backup_server_settings_lin.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Step 10. Specify Backup Server Settings


The Backup Server step of the wizard is available if at the [Destination](choose_backup_destination_lin.md) step you have chosen to store backup files on a Veeam backup repository.

Specify settings for the Veeam backup server that manages the target backup repository:

1. In the Veeam backup server field, specify a DNS name or IP address of the Veeam backup server.

If the target backup repository is managed by a High Availability cluster, specify DNS name or IP address of the cluster. Alternatively, you can specify DNS name or IP address of the primary cluster node. If you specify DNS name or IP address of the secondary node, the policy will fail to apply.

1. In the Port field, specify a number of the port over which Veeam backup agent must communicate with the backup repository.

By default, Veeam Agent for Linux uses port 10006.

|  |
| --- |
| Important! |
| If you specify a DNS name of the Veeam backup server, make sure that the Veeam backup server name is resolved into IPv4 address on the machine where Veeam backup agent is installed. The Veeam Backup Service in Veeam Backup & Replication listens on IPv4 addresses only. If the Veeam backup server name is resolved into IPv6 address, Veeam backup agent will fail to connect to the Veeam backup server.  If you specify a DNS name or IP address of the primary cluster node, after switchover or failover of the cluster the policy sessions will finish with error. In this case, you must manually change the server address to the address of the new primary node of the address of the cluster |

[![Specify Backup Server Settings](images/job_template_backup_server_lin.webp)](images/job_template_backup_server_lin.webp "Specify Backup Server Settings")

Page updated 2026-07-31

