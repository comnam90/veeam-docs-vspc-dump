---
title: "Modifying Alarm Settings"
product: "vspc"
doc_type: "provider_admin"
source_url: "https://helpcenter.veeam.com/docs/vac/provider_admin/modify_alarm_settings.html"
last_updated: "2026"
product_version: "9.3.0.35057"
---

# Modifying Alarm Settings


You can modify alarm rules and response actions in accordance with your requirements.

Required Privileges

To perform this task, a user must have the following role assigned: Portal Administrator.

Modifying Alarm Settings

To modify alarm settings, perform the following steps.

Step 1. Launch the Edit Alarm Wizard

1. Log in to Veeam Service Provider Console.

For details, see [Accessing Veeam Service Provider Console](access_vac.md).

1. At the top right corner of the Veeam Service Provider Console window, click Configuration.
2. In the configuration menu on the left, click Templates.
3. Open the Predefined Alarms tab.
4. To narrow down the list of alarms, you can apply the following filters:

* Alarm — search alarms by name.
* Alarm type — limit the list of the alarms by type (Predefined, Custom).
* Category — limit the list of the alarms by alarm object category (Management agent, Veeam Agent, Company, Internal, Discovery rule, Reseller, Site, Veeam Backup & Replication (including public cloud backup), Veeam ONE, Veeam Backup for Microsoft 365).

1. Select an alarm you want to modify.
2. At the top of the list, click Edit.

Alternatively, you can right-click the necessary alarm and choose Edit.

Veeam Service Provider Console will launch the Edit Alarm wizard.

Step 2. Specify Alarm Rules

At the Rules step of the wizard, specify conditions according to which the alarm must be triggered.

To reset alarm rules to default settings, click Reset.

|  |
| --- |
| Note: |
| Options available for alarm rules vary for different alarms. Depending on the alarm type, you may need to modify alarm thresholds, alarm tolerance, alarm severity and so on. |

[![Customize Alarm Rules](images/modify_alarm_rules.webp)](images/modify_alarm_rules.webp "Customize Alarm Rules")

To include objects in or exclude objects from the alarm detection, you can configure filters:

* In the Job/Policy name field, specify names and masks for jobs/policies that you want to include in the alarm detection. Separate multiple job/policy names with semicolons and without spaces.

To trigger alarms for specific jobs/policies, specify the names of all jobs/policies. For example, Job\_1;Job 2;Job3. Veeam Service Provider Console will trigger alarms only for specified jobs.

To trigger alarms for jobs/policies with similar names, specify the job/policy name with ‘\*’ (asterisk) which stands for zero or more characters. For example, Job\*. Veeam Service Provider Console will trigger alarms for Job\_1, Job 2, Job3.

To trigger alarms for jobs/policies whose names differ by only 1 character, specify the job/policy name with '?' which stands for one character. For example, Job?. Veeam Service Provider Console will trigger alarms only for Job3.

* In the Job/VM/Database exclusion mask field, specify names and masks for jobs or workloads that you want to exclude from the alarm detection. Separate multiple names with semicolons and without spaces.

To disable alarms for specific jobs or workloads, specify the names of all items. For example, Job\_1;Job2;Job3. Veeam Service Provider Console will disable alarms for specified jobs.

To disable alarms for jobs or workloads with similar names, specify the name with ‘\*’ (asterisk) which stands for zero or more characters. For example, VM\*. Veeam Service Provider Console will disable alarms for VM\_1, VM2, VM3.

To disable alarms for jobs or workloads whose names differ by only 1 character, specify the name with '?' which stands for one character. For example, Job?. Veeam Service Provider Console will disable alarms for Job2 and Job3.

* In the Suppress after field, specify how many times alarm can be triggered. After the specified number of triggered alarms is exceeded, the alarm will not trigger until you manually resolve the already triggered alarms.

To disable the suppressing and receive information on all triggered alarms, set the value to 0.

* In the Trigger after field, specify the number of failed sessions after which the alarm will be triggered. Until the job session fails the specified number of times, the alarm will not trigger.

To trigger the alarm on the first failed session, set the value to 0.

|  |
| --- |
| Note: |
| Before reconfiguring filters for alarms that have already been triggered, you must manually resolve these alarms. Otherwise, new alarms will be triggered according to the old settings. |

Step 3. Specify Alarm Response Actions

At the Actions step of the wizard, specify actions that must be performed when a new alarm is triggered, or when the status of an existing alarm changes.

Veeam Service Provider Console supports three types of response actions:

* You can send notifications as specified in notification settings.

Depending on the notification settings, alarm notifications are sent once a day or each time when a new alarm is triggered, or when the status of an existing alarm changes. This response action is called Use configuration set in Notifications tab. For details on notification settings, see [Configuring Notification Frequency Settings](configure_email_settings.md#global).

* You can send an [email notification](#response_email) to a specified email address.

Note that the email notification will be sent only if you have selected Emails on every event in Veeam Service Provider Console notification frequency settings. For details, see [Configuring Notification Frequency Settings](configure_email_settings.md#global).

* You can run a [custom script](#response_script).
* You can send notifications through a [webhook](#response_webhook).

You can modify the default alarm response action, or add new actions.

Sending Alarm Notifications by Email

You can add an alarm action that will send an email notification when a new alarm is triggered, or when the alarm status changes:

1. At the top left corner of the wizard, click Add.
2. In the Action field, choose Send email notification.
3. In the Value field, type an email address to which a notification must be sent.

You can specify multiple email addresses separated by commas (,) or semicolons (;).

|  |
| --- |
| Tip: |
| To send a notification to multiple users, you can use the following variables:   * %Portal Admins% — to send a notification to users with the Portal Administrator role. * %Operators% — to send a notification to users with the Portal Operator role. * %Readonly Users% — to send a notification to users with the Read-only User role. * %Company Owner% — to send a notification to company users with the Company Owner role. * %Company Admins% — to send a notification to company users with the Company Administrator and Company Owner roles. * %Location Admins% — to send a notification to company users with the Location Administrator role. * %Subtenants% — to send a notification to company users with the Subtenant role. * %Company Email% — to send a notification to the company email address. * %Reseller Owner% — to send a notification to reseller users with the Service Provider Global Administrator role. * %Reseller Admins% — to send a notification to reseller users with the Service Provider Administrator and Service Provider Global Administrator roles. * %Reseller Operators% — to send a notification to reseller users with the Service Provider Operator role. * %Reseller Email% — to send a notification to the reseller email address.   Veeam Service Provider Console sends an alarm notification only to owners of an object for which an alarm is triggered.  To receive a notification, the user must configure an email address in the user profile. For details, see [Filling User Profile](fill_user_profile.md). |

1. In the Condition field, choose an alarm state that must trigger the response action:

* Any state — select this option if a notification must be sent every time when the alarm status changes to Error, Warning or Info, or when a new alarm with one of these statuses is triggered.
* Errors and warnings — select this option if a notification must be sent every time when the alarm status changes to Error or Warning, or when a new alarm with one of these statuses is triggered.
* Errors only — select this option if a notification must be sent every time when the alarm status changes to Error, or when a new alarm with this status is triggered.

[![Customize Alarm Response Actions](images/modify_alarm_actions_email.webp)](images/modify_alarm_actions_email.webp "Customize Alarm Response Actions")

Running Custom Script

You can add an alarm action that will run a custom script when a new alarm is triggered, or when the alarm status changes. This can be a BAT, CMD or PS1 script.

By running a script, you can automate routine tasks that are normally performed when specific alarms fire. For example, if a critical system is affected, you may need to immediately open a ticket with the in-house support or perform actions that will eliminate the problem.

1. At the top left corner of the wizard, click Add.
2. In the Action field, choose Execute script.
3. In the Value field, type a path to the script file.

The script must reside on the machine where Veeam Service Provider Console is installed. If you used a distributed deployment scenario, place the script on the machine where the Veeam Service Provider Console Server component runs. If you want to execute the script remotely, place the script on the machine that runs Veeam Service Provider Console management agent.

You can also provide the following variables separated by spaces: %AlarmName%, %NewState%, %Time%, %ObjectName%.

1. In the Condition field, choose an alarm state that must trigger the response action:

* Any state — select this option if the script must run every time when the alarm status changes to Error, Warning or Info, or when a new alarm with one of these statuses is triggered.
* Errors and warnings — select this option if the script must run every time when the alarm status changes to Error or Warning, or when a new alarm with one of these statuses is triggered.
* Errors only — select this option if the script must run every time when the alarm status changes to Error, or when a new alarm with this status is triggered.

[![Customize Alarm Response Actions](images/modify_alarm_actions.webp)](images/modify_alarm_actions.webp "Customize Alarm Response Actions")

Sending Alarm Notifications Through a Webhook

You can add an alarm action that will send a notification, for example, a Microsoft Teams message through a webhook when a new alarm is triggered, or when the alarm status changes.

To add a webhook:

1. At the top left corner of the wizard, click Add.
2. In the Action field, choose Send webhook notification.
3. In the Condition field, choose an alarm state that must trigger the response action:

* Any state — select this option if a notification must be sent every time when the alarm status changes to Error, Warning or Info, or when a new alarm with one of these statuses is triggered.
* Errors and warnings — select this option if a notification must be sent every time when the alarm status changes to Error or Warning, or when a new alarm with one of these statuses is triggered.
* Errors only — select this option if a notification must be sent every time when the alarm status changes to Error, or when a new alarm with this status is triggered.

1. In the Webhooks field, click Configure.

Veeam Service Provider Console will open the Webhooks window.

1. Select one or more webhooks from the list.

For details on creating a new webhook, see [Configuring Webhooks](#configure_webhook).

1. Click Apply.

[![Customize Alarm Response Actions](images/modify_alarm_actions_webhook.webp)](images/modify_alarm_actions_webhook.webp "Customize Alarm Response Actions")

Configuring Webhooks

To configure a webhook:

1. In the Webhooks window, click Add.

Veeam Service Provider Console will open the Add Webhook window.

1. In the Add Webhook window, specify details for the webhook:

* In the Name field, specify a friendly webhook name.
* In the URL field, specify the URL for the webhook endpoint.
* From the Authentication type drop-down list, select the method of authentication (None, Basic authentication, Bearer token).

Note that you will not be able to edit this field if you configured the webhook using REST API and set the method of authentication to Custom Header.

* If you have selected basic or bearer token authentication, specify the authentication secret in the Authentication secret field.

* In the Timeout field, specify the request timeout in seconds.
* In the Description field, add a description for the webhook.
* [Optional] To always accept the TLS certificate of the Veeam Service Provider Console server without validation, enable the Skip certificate validation option.

[![Configure Webhook](images/configure_webhook.webp)](images/configure_webhook.webp "Configure Webhook")

1. Click Add.

Step 4. Specify Alarm Schedule

At the Schedule step of the wizard, configure the alarm schedule:

* From the Days drop-down list, select the days on which the alarm will be enabled (Every day, On weekdays, On these days).
* From the Time zone drop-down list, select the time zone for the schedule.

[![Customize Alarm Schedule](images/modify_alarm_schedule.webp)](images/modify_alarm_schedule.webp "Customize Alarm Schedule")

Step 5. Save Alarm Settings

At the Knowledge Base step of the wizard, in the Notes field, you can add notes specific to the alarm.

Click Finish to save alarm settings.

[![Save Alarm Settings](images/modify_alarm_ks.webp)](images/modify_alarm_ks.webp "Save Alarm Settings")

In This Section

[Modifying Multiple Alarms](modify_multiple_alarms.md)

Page updated 2026-07-03

