# Introduction

The Horizon Europe [AMRIT](https://www.amritproject.eu/) project has enabled the development of **a multidirectional notification centre, centralising and relaying metadata, data and technical alerts to network operators.** 
It works on the principle of **“publish/subscribe” protocols for users**. Available alerts/notifications are made searchable through a catalogue (with filters). A dashboard is used to consult alerts history and manage subscriptions. 

The system comprises:
* A subscription Management (customizing alert subscriptions)
* Alert Actions (users can perform actions on alerts, e.g., ack)
* Alert History (access to past alerts)
* Real-time Notifications (emails)
* Alert Processing (processing and de-duplicating alerts)
* Alert Sources (diverse sources providing alerts)

## Alert Types 
The notification centre has been designed to manage several alert types:
* **Operations Alerts** from platforms (e.g., beaching warnings, EEZ warnings, battery levels, floats technical alerts, etc.)
* **Data Management notifications** (e.g., quality control feedback, metadata verification, etc.)
* **Support Requests** (e.g., data processing requests, ship and recovery operations, etc.)
* **Information** (e.g., new platform deployments, cruise plans and data flow modifications, etc.)

## Feedback reporting - Testing phase goals
The goal of this beta testing phase is to allow partners to consult existing operational alerts, act on alerts and manage emails notifications using the AMRIT Dashboard. 

We would need feedback on all parts of the system, including: alert format, the alerts dashboard user experience, managing subscriptions, etc.

Please report your feedback on the notification center here : https://github.com/amrit-eu/notifications-center/issues 

Or you can send email to _Romain_.

Note that only a set of pre-defined alerts (and alerts severity) from Argo floats are published on this system for the moment. Please contact us should you envisage other alerts could be provided by your institute. This could concern other platforms, data quality, etc.


# Connection to AMRIT dashboard
Start the experience by going with your browser to [AMRIT Boards](https://www.ocean-ops.org/amrit-dashboard/).

On the Dashboard click the "Login" button at the top-right of the screen and login with your **OceanOPS account**.

<img width="528" height="678" alt="image" src="https://github.com/user-attachments/assets/7df859cd-aa59-465b-953e-11327f81b4e0" />

From this menu you can also create an OceanOPS account or change your password. 

Then go on the **Alerts** Board on the left panel, which opens two tabs (INBOX for the notification dashboard and SUBSCRIPTIONS).

## Review notifications
All alerts history can be viewed and filtered from the INBOX table menu:

[//]: # (Image of Alerts Board)
<img width="1906" height="942" alt="image" src="https://github.com/user-attachments/assets/9e6ff734-148f-4c15-a42e-8ff6a6a7eb5d" />


<img width="40" height="43" alt="image" src="https://github.com/user-attachments/assets/21da3cae-89f5-479c-9f95-b7f02e84dbd4" /> : Several filters are available. For the Resource (e.g., Argo WMO number) and Event filter, you can write a partial identifier and all resources and events containing your input will be retrieved: 

<img width="254" height="471" alt="image" src="https://github.com/user-attachments/assets/8c8cf84a-2fdd-4bf7-a191-3b99aba93239" />

<img width="40" height="38" alt="image" src="https://github.com/user-attachments/assets/1dd7ccc8-3538-4e34-aa24-05f9367f7bd1" />

You can expand an alert to have more information on it.

You can also click on an alert row to access to a page describing the alert's details: 

[//]: # (Image of Alerts details)
<img width="1797" height="1027" alt="image" src="https://github.com/user-attachments/assets/8548f467-61c9-4655-9004-d39651e8fda8" />


## Actions on alerts
To be able to act on alerts you must be connected with your OceanOPS account. Please ask Thomas Latter [tlatter@wmo.int](mailto:tlatter@wmo.int) if you have any issue with your OceanOPS account.

You have to select one or multiple alerts to be able to act on them:
<img width="1050" height="260" alt="image" src="https://github.com/user-attachments/assets/eb4c395c-088a-4c01-b950-c9a88a68052a" />

> 
You can : 
- <img width="27" height="23" alt="image" src="https://github.com/user-attachments/assets/b69dde7f-0df9-459b-8b4a-4789d444bc16" /> **Acknowledge an alert** : it means « I saw this alert ». If the same alert (same resource/WMO and same event) is received again, it will be considered as a duplicate, even if the alert is acknowledged, hence no email will be sent.
- <img width="27" height="27" alt="image" src="https://github.com/user-attachments/assets/1996e654-386f-4fc1-8d1f-eb6a00c33765" /> **Unacknowledge an alert**.
- <img width="30" height="30" alt="image" src="https://github.com/user-attachments/assets/9e2b3c57-6686-4ddd-a6d9-3a8a28d4d149" /> **Add a note** : leave one or several short comments about the alert, its status, or your actions (e.g. float with low battery added to the recovery webpage).
- <img width="34" height="34" alt="image" src="https://github.com/user-attachments/assets/ec6b4a4e-04b5-4fd1-85fc-f92040d2e952" /> **Close** : It is not considered an alert anymore (has been treated or not relevant anymore). If the same alert (resource/WMO – event) is received again, **it will be considered as a new alert**. hence a new email will be sent.
- <img width="28" height="27" alt="image" src="https://github.com/user-attachments/assets/05ff2ec0-0a26-4bbd-b625-d76668710b67" /> **Delete** : The alert is archived and will no longer be accessible.

> [!NOTE]
> We consider **Close** is the appropriated action in most cases


## Manage subscriptions for email notifications
On the SUBSCRIPTIONS tab, users can manage their subscriptions and choose whether they want to receive an email when a new alert is received.

**Users will not receive an email if the alert is considered to be a duplicate by the alert management system (based on the resource–event pair)**. This prevents users from receiving multiple emails for the same alert if transmitted to the system multiples times.

To create a subscription, you must be logged in.

Click the “**Add subscription**” button and choose an alert category. You can then add several filters, such as the minimum severity of the alert. Don’t forget to activate « Receive Emails ». 

<img width="949" height="100" alt="image" src="https://github.com/user-attachments/assets/4f80d742-1851-4d72-86f1-bcf06f52a4f5" />

For the moment, **only Argo platform alerts are available and are in the Operations alerts / Technical issue category**. So, to be sure to received it, you need to create a subscription with **Topic = Operation alerts** or **Topic = Technical issue**.

The Argo floats’s alerts and associated severity currently send to the system are : 
Severity | Event | Category
-- | -- | --
minor | FLAG_MissingCycle_LOGICAL | Operation alerts / Technical issue
major | FLAG_MissingVerticalProfile_LOGICAL | Operation alerts / Technical issue
critical | FLAG_VoltageDrop_LOGICAL | Operation alerts > Technical   issue > Battery issue
warning | FLAG_SUPRAHydraulicAlert_LOGICAL | Operation alerts / Technical issue
critical | FLAG_FloatDriftAtSurface_LOGICAL | Operation alerts / Technical issue
critical | FLAG_FloatInEOL_LOGICAL | Operation alerts / Technical issue
trace | FLAG_GpsValidFix_LOGICAL | Operation alerts / Technical issue
major | FLAG_EmergencyAscent_LOGICAL | Operation alerts / Technical issue
informational | FLAG_FalseGrounding_LOGICAL | Operation alerts / Technical issue
  |   |  
critical | TECH_FLAG_EndOfLifeAlarm_LOGICAL | Operation alerts / Technical issue
minor | TECH_FLAG_FileFailureAlarm_LOGICAL | Operation alerts / Technical issue
trace | TECH_FLAG_GPSFailureAlarm_LOGICAL | Operation alerts / Technical issue
informational | TECH_FLAG_PowerOnAlarm_LOGICAL | Operation alerts / Technical issue
major | TECH_FLAG_PressureSwitchFailureAlarm_LOGICAL | Operation alerts / Technical issue
critical | TECH_CLOCK_EndOfLifeAlarm_YYYYMMDDHHMMSS | Operation alerts / Technical issue



# Quick Start for Argo operators
The fleetmonitoring web interface displays some technical alerts on Argo floats, computed at Coriolis data centre. Our aim with this notification centre is to inform Argo operators in near-real time about most critical alerts triggered on their floats, so appropriate actions or technical investigations could happen, if applicable. It also offers the possibility to be informed by email, acknowledge alerts or a leave a note on a float.

Romain’s recommendation for testing would be for you to subscribe only to alerts from “Technical issue”, Country = “Your country”, and minimum Severity = major or critical. You can also subscribe to all alerts from a specific WMO if you wish.

It is expected you would receive less than 5-10 alerts a month.

THANK YOU FOR YOUR HELP in designing this notification centre that will be used to manage Argo floats alerts, QC feedback, FileChecker rejections, EEZ warnings and more.


> [!IMPORTANT] 
> AMRIT is funded by the European Union’s Horizon Europe INFRA 2023-DEV-01 Programme under Grant Agreement No. 101132013. The information and views of this website lie entirely with the authors. The European Commission is not responsible for any use that may be made of the information it contains. 
