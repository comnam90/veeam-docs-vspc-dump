---
title: "Connecting Veeam Cloud Connect Servers"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/connect_cloud_server.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Connecting Veeam Cloud Connect Servers


To allow Veeam Service Provider Console to communicate with the Veeam Cloud Connect server, you must configure a connection to this Veeam Cloud Connect server. When you connect the Veeam Cloud Connect server, Veeam Service Provider Console deploys its management agent on the Veeam Cloud Connect server. You can add multiple Veeam Cloud Connect servers located at different sites.

Alternatively, you can install Veeam Service Provider Console management agents on Veeam Cloud Connect servers manually. For details, see [Installing Management Agents Manually](connect_cloud_server.md#agent).

Connecting Veeam Cloud Connect Servers

To configure a connection to the Veeam Cloud Connect server:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. At the top right corner of the Veeam Service Provider Console window, click Configuration.
2. In the configuration menu on the left, click Catalog.
3. Click the Veeam Cloud Connect plugin tile.
4. In the menu on the left, click Servers.
5. At the top of the server list, click New.

Veeam Service Provider Console will launch the New Cloud Connect Server wizard.

1. At the Name step of the wizard, specify the following settings:

1. In the DNS name or IP address of the server field, type the FQDN or IP address of the Veeam Cloud Connect server.
2. In the Site name field, specify the name of the site at which Veeam Cloud Connect server is located.
3. In the Description field, type server description or comments.

[![Specify Cloud Server Address](images/connect_cloud_server_name.webp)](images/connect_cloud_server_name.webp "Specify Cloud Server Address")

1. At the Connection Account step of the wizard, specify the credentials of a user account with local administrator privileges on the Veeam Cloud Connect server.

This account will be used to install a Veeam Service Provider Console management agent on the Veeam Cloud Connect server.

The user name must be specified in the DOMAIN\USERNAME format for domain accounts, or HOST\USERNAME format for local accounts.

[![Specify Connection Account Credentials](images/connect_cloud_server_credentials.webp)](images/connect_cloud_server_credentials.webp "Specify Connection Account Credentials")

1. At the Service Account step of the wizard, specify the account that will be used to run a management agent on the Veeam Cloud Connect server:

* Select the Local System account option if you want to run management agent under the Local System account of the machine on which Veeam Cloud Connect server is installed.
* To use a different account, select the The following user account option and specify the credentials of a user account with Veeam Backup Administrator privileges in Veeam Backup & Replication on the Veeam Cloud Connect server and Local Administrator privileges on the machine on which Veeam Backup & Replication server is installed.

The user name must be specified in the DOMAIN\USERNAME format for domain accounts, or HOST\USERNAME format for local accounts.

For details on Veeam Backup & Replication users, roles and privileges, see section [Managing Users and Roles](https://helpcenter.veeam.com/docs/vbr/userguide/users_roles.html?ver=13) of the Veeam Backup & Replication User Guide.

[![Specify Service Account Credentials](images/connect_cloud_server_agent_account.webp)](images/connect_cloud_server_agent_account.webp "Specify Service Account Credentials")

1. At the Summary step of the wizard, review connection settings and click Finish.

[![Review Connection Settings](images/connect_cloud_server_review.webp)](images/connect_cloud_server_review.webp "Review Connection Settings")

1. Repeat steps 6–10 for all Veeam Cloud Connect servers that you want to add.

Installing Management Agents Manually

To install a Veeam Service Provider Console management agent on a Veeam Cloud Connect server manually:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. At the top right corner of the Veeam Service Provider Console window, click Configuration.
2. In the configuration menu on the left, click Catalog.
3. Click the Veeam Cloud Connect plugin tile.
4. In the menu on the left, click Servers.
5. At the top of the servers list, click Download Management Agent.
6. In the confirmation window, click OK.

The setup file will be saved to the default download location on your computer.

1. Copy the setup file to a location accessible from the machine running Veeam Cloud Connect server.
2. Log in to the machine as an Administrator.
3. Double-click the agent setup file to launch the Veeam Service Provider Console Management Agent wizard.
4. Follow the steps of the wizard.
5. At the last step of the wizard, click Install.
6. When installation completes, click Finish to close the wizard.

The agent will be installed at the following path: %ProgramFiles%\Veeam\Availability Console\CommunicationAgent.

|  |
| --- |
| Tip: |
| You can install Veeam Service Provider Console management agent using the command line interface. For details on installation command-line syntax, see section [Veeam Service Provider Console Management Agent for Microsoft Windows](https://helpcenter.veeam.com/docs/vac/deployment/silent_install_agent.html) of the Deployment Guide. |

Page updated 2026-07-23

