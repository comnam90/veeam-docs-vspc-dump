---
title: "Step 2. Specify Reseller Details"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/specify_reseller_details.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Step 2. Specify Reseller Details


At the Reseller Info step of the wizard, specify general details:

1. In the Reseller name field, type a reseller name.
2. In the Company details section, provide the reseller legal name, full address and website.
3. In the Contact section, provide full name, email address and phone number of the reseller contact person.

Veeam Service Provider Console uses this email address to send client email notifications, such as a welcome email and alarm notifications.

1. In the Advanced settings section, provide additional reseller details:

* In the Tax ID field, type the reseller tax identification number.
* In the Company ID field, type a reseller ID that will be used to integrate Veeam Service Provider Console with 3rd party systems.

You can specify an ID that is assigned to the reseller in a 3rd party system, and use this ID to synchronize company data between this 3rd party system and Veeam Service Provider Console through data export and import.

* In the Veeam ProPartner ID field, type reseller ProPartner ID.

You can obtain ProPartner ID from a reseller, who is registered in the [Veeam ProPartner Program](https://www.veeam.com/propartner.html).

If you have configured VCSP Pulse integration, this field will be inactive. Veeam Service Provider Console will obtain the ProPartner ID automatically after the reseller configures VCSP Pulse integration.

* In the Veeam tenant ID field, type a tenant ID that will be used to integrate Veeam Service Provider Console with VCSP Pulse.

If you have configured VCSP Pulse integration, this field will be inactive. Veeam Service Provider Console will obtain the tenant ID automatically after you configure VCSP Pulse reseller mapping.

* In the Additional notes field, type any additional details or comments.

The following information is displayed in invoices:

* Specified reseller name
* First and last name of the contact person
* ZIP code
* Country and state
* Phone number
* Tax ID
* Company ID

The specified country and region will be used to display the reseller on the Organizations Health map on the Overview dashboard. For details, see [Overview](overview.md).

[![Specify Reseller Info](images/create_reseller_info.webp)](images/create_reseller_info.webp "Specify Reseller Info")

Page updated 2026-06-18

