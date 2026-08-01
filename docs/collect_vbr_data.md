---
title: "Collecting Data from Hosted Veeam Backup & Replication Servers"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/collect_vbr_data.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Collecting Data from Hosted Veeam Backup & Replication Servers


By default, Veeam Service Provider Console management agents send data to Veeam Service Provider Console every hour or at specific events, such as backup job failure. If required, you can initiate unscheduled data collection from machines that run management agents.

To initiate data collection from hosted Veeam Backup & Replication and Veeam Backup Enterprise Manager servers:

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. At the top right corner of the Veeam Service Provider Console window, click Configuration.
2. In the configuration menu on the left, click Catalog.
3. Click the Veeam Backup & Replication plugin tile.
4. In the menu on the left, click Backup Servers and navigate to Hosted.
5. Select one or more backup servers in the list.
6. Click Collect Data.

Alternatively, you can right-click the necessary backup server and choose Collect Data.

Page updated 2026-06-22

